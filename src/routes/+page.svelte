<script lang="ts">
  import { onMount, tick } from 'svelte';
  import ArrowUpRight from '@lucide/svelte/icons/arrow-up-right';
  import Database from '@lucide/svelte/icons/database';
  import FileDown from '@lucide/svelte/icons/file-down';
  import FileUp from '@lucide/svelte/icons/file-up';
  import List from '@lucide/svelte/icons/list';
  import Plus from '@lucide/svelte/icons/plus';
  import RotateCcw from '@lucide/svelte/icons/rotate-ccw';
  import Search from '@lucide/svelte/icons/search';
  import Trash2 from '@lucide/svelte/icons/trash-2';
  import X from '@lucide/svelte/icons/x';
  import Back4appPanel from '$lib/components/Back4appPanel.svelte';
  import ActionMenu from '$lib/components/ActionMenu.svelte';
  import AppNav from '$lib/components/AppNav.svelte';
  import RecordForm from '$lib/components/RecordForm.svelte';
  import RecordList from '$lib/components/RecordList.svelte';
  import StatsRow from '$lib/components/StatsRow.svelte';
  import ToolPanel from '$lib/components/ToolPanel.svelte';
  import type { ToolTab } from '$lib/components/ToolPanel.svelte';
  import { csvFilename, recordsFromCsv, recordsToCsv } from '$lib/csv';
  import { modules } from '$lib/modules';
  import {
    createBlankRecord,
    normalizeRecord,
    normalizeSeed,
    primaryField,
    primaryValue,
    sortRecords
  } from '$lib/record';
  import {
    defaultBack4appConfig,
    FengbroRepository,
    isBack4appReady,
    loadBack4appConfig,
    saveBack4appConfig
  } from '$lib/storage';
  import type { Back4appConfig, ModuleConfig, RecordItem, RepositoryMode } from '$lib/types';

  const hiddenMenuIds = new Set(['image', 'video', 'music', 'document', 'podcast']);
  const menuModules = modules.filter((module) => !hiddenMenuIds.has(module.id));

  let activeModule = modules[0];
  let records: RecordItem[] = [];
  let form: RecordItem = createBlankRecord(activeModule);
  let editingId = '';
  let query = '';
  let importMessage = '';
  let syncMessage = '';
  let toolTab: ToolTab = 'price';
  let dialog: HTMLDialogElement;
  let panel: 'record' | 'database' = 'record';
  let fileInput: HTMLInputElement;
  let renewalFilter = 'all';
  let saving = false;
  let dialogMessage = '';
  let draftConfig: Back4appConfig = { ...defaultBack4appConfig };
  let requestId = 0;
  let loadingRecords = false;
  let dbConfig: Back4appConfig = { ...defaultBack4appConfig };
  let mode: RepositoryMode = 'localStorage';

  $: mode = isBack4appReady(dbConfig) ? 'back4app' : 'localStorage';
  $: subscription = activeModule.id === 'subscription';
  $: filteredRecords = filterRecords(activeModule, records, query, renewalFilter);

  function filterRecords(module: ModuleConfig, items: RecordItem[], search: string, filter: string) {
    const needle = search.trim().toLowerCase();
    return sortRecords(module, items.filter((item) => {
      const auto = item.continue === true || item.continue === 'true';
      if (module.id === 'subscription' && filter !== 'all' && auto !== (filter === 'auto')) return false;
      return !needle || module.fields.some((field) => String(item[field.key] ?? '').toLowerCase().includes(needle));
    }));
  }

  onMount(() => {
    dbConfig = loadBack4appConfig();
    void selectModule(activeModule);
  });

  function getRepository(module: ModuleConfig) {
    return new FengbroRepository(module, dbConfig);
  }

  async function selectModule(module: ModuleConfig) {
    activeModule = module;
    form = createBlankRecord(module);
    editingId = '';
    query = '';
    renewalFilter = 'all';
    records = [];
    importMessage = '';
    window.scrollTo(0, 0);
    await loadRecords(module);
  }

  async function loadRecords(module = activeModule) {
    if (module.id !== activeModule.id) return;
    const request = ++requestId;
    loadingRecords = true;
    syncMessage = '';
    const activeRepository = getRepository(module);

    try {
      const nextRecords = await activeRepository.list();
      if (request !== requestId) return;
      records = nextRecords;
    } catch (error) {
      if (request === requestId) {
        records = [];
        syncMessage = error instanceof Error ? error.message : '讀取資料失敗';
      }
    } finally {
      if (request === requestId) loadingRecords = false;
    }
  }

  async function showPanel(next: 'record' | 'database') {
    panel = next;
    dialogMessage = '';
    await tick();
    if (!dialog.open) dialog.showModal();
  }

  function openRecord(item?: RecordItem) {
    form = { ...createBlankRecord(activeModule), ...item };
    editingId = item?.id || '';
    void showPanel('record');
  }

  function openDatabase() {
    draftConfig = { ...dbConfig };
    void showPanel('database');
  }

  async function submitRecord() {
    if (saving) return;
    saving = true;
    const module = activeModule;
    const repository = getRepository(module);
    const cleaned = normalizeRecord(module, form);
    try {
      if (editingId) await repository.update(editingId, cleaned);
      else await repository.create(cleaned);
      dialog.close();
      await loadRecords(module);
    } catch (error) {
      dialogMessage = error instanceof Error ? error.message : '儲存失敗';
    } finally {
      saving = false;
    }
  }

  async function duplicateRecord(item: RecordItem) {
    const module = activeModule;
    const copy: RecordItem = { ...item, id: '' };
    const label = primaryValue(module, item);
    if (label) copy[primaryField(module).key] = `${label} (複製)`;

    try {
      await getRepository(module).create(normalizeRecord(module, copy));
      await loadRecords(module);
    } catch (error) {
      syncMessage = error instanceof Error ? error.message : '複製失敗';
    }
  }

  async function deleteRecord(item: RecordItem) {
    const module = activeModule;
    const label = primaryValue(module, item) || '這筆資料';
    if (!confirm(`刪除 ${label}？`)) return;

    try {
      await getRepository(module).delete(item.id);
      await loadRecords(module);
    } catch (error) {
      syncMessage = error instanceof Error ? error.message : '刪除失敗';
    }
  }

  async function adjustAmount(item: RecordItem, delta: number) {
    const module = activeModule;
    const updated = normalizeRecord(module, {
      ...item,
      amount: Math.max(0, Number(item.amount || 0) + delta)
    });

    try {
      await getRepository(module).update(item.id, updated);
      await loadRecords(module);
    } catch (error) {
      syncMessage = error instanceof Error ? error.message : '更新庫存失敗';
    }
  }

  async function importCsv(event: Event) {
    const input = event.currentTarget as HTMLInputElement;
    const file = input.files?.[0];
    if (!file) return;

    const module = activeModule;
    const activeRepository = getRepository(module);
    let success = 0;
    try {
      const imported = recordsFromCsv(module, await file.text());
      for (const item of imported) {
        await activeRepository.create(item);
        success += 1;
      }
      if (activeModule === module) importMessage = `已匯入 ${success} 筆資料（${file.name}）`;
    } catch (error) {
      if (activeModule === module) importMessage = `已匯入 ${success} 筆，${error instanceof Error ? error.message : '匯入失敗'}`;
    } finally {
      input.value = '';
      await loadRecords(module);
    }
  }

  function exportCsv() {
    const csv = recordsToCsv(activeModule, records);
    const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
    const link = document.createElement('a');
    link.href = URL.createObjectURL(blob);
    link.download = csvFilename(activeModule);
    link.click();
    URL.revokeObjectURL(link.href);
  }

  async function resetSeed() {
    const module = activeModule;
    if (!confirm(`重新載入 ${module.title} 範例資料？`)) return;

    const activeRepository = getRepository(module);
    if (activeRepository.mode === 'back4app') {
      for (const item of normalizeSeed(module)) await activeRepository.create(item);
    } else {
      await activeRepository.replaceLocal(normalizeSeed(module));
    }
    await loadRecords(module);
  }

  async function clearModule() {
    const module = activeModule;
    if (!confirm(`清空 ${module.title} 目前資料？`)) return;

    const activeRepository = getRepository(module);
    for (const item of records) await activeRepository.delete(item.id);
    await loadRecords(module);
  }

  function saveDatabaseConfig() {
    dbConfig = { ...draftConfig };
    saveBack4appConfig(dbConfig);
    dialogMessage = isBack4appReady(dbConfig) ? 'Back4app 設定已儲存' : '目前使用本機儲存';
    void loadRecords(activeModule);
  }

  async function testDatabaseConnection() {
    if (!isBack4appReady(draftConfig)) {
      dialogMessage = '請先填入 Endpoint、Application ID 與 Master Key';
      return;
    }
    try {
      await new FengbroRepository(activeModule, draftConfig).testConnection();
      dialogMessage = `Back4app 已連線至 ${activeModule.className}`;
    } catch (error) {
      dialogMessage = error instanceof Error ? error.message : 'Back4app 連線失敗';
    }
  }

  function useLocalStorage() {
    draftConfig = { ...defaultBack4appConfig, appId: '', masterKey: '' };
    saveDatabaseConfig();
  }
</script>

<svelte:head>
  <title>{activeModule.title} · FengBro AI</title>
  <link rel="icon" href="/favicon.svg" />
  <meta name="description" content="鋒兄個人工作台，管理訂閱、庫存、帳號與日常紀錄。" />
</svelte:head>

<div class="app-shell">
  <AppNav modules={menuModules} {activeModule} {mode} onSelect={selectModule} onDatabase={openDatabase} />
  <main class="workspace" id="content" tabindex="-1">
    <header class="page-head">
      <div><h1>{activeModule.title}</h1><p>{activeModule.description}</p></div>
      {#if activeModule.id !== 'tools'}
        <button class="primary add-button" type="button" on:click={() => openRecord()}><Plus size={18} />新增{activeModule.short}</button>
      {/if}
    </header>

    {#if activeModule.id === 'tools'}
      <ToolPanel {toolTab} onTabChange={(tab) => (toolTab = tab)} />
    {:else}
      <StatsRow {activeModule} {records} {mode} />
      {#if syncMessage}<p role="alert" class="notice">{syncMessage}</p>{/if}

      <section class="list-panel" aria-labelledby="list-heading">
        <div class="list-title">
          <h2 id="list-heading"><List size={19} />{activeModule.short}清單</h2>
          <ActionMenu label="清單管理選項" actions={[
            { label: '載入範例', icon: RotateCcw, run: resetSeed },
            { label: '清空資料', icon: Trash2, run: clearModule, destructive: true }
          ]} />
        </div>
        <div class="list-toolbar">
          {#if subscription}
            <div class="filters" role="group" aria-label="篩選續訂狀態">
              {#each [['all', '全部'], ['auto', '自動續訂'], ['off', '未啟用續訂']] as [value, label]}
                <button type="button" aria-pressed={renewalFilter === value} on:click={() => renewalFilter = value}>{label}{#if value === 'all'}<small>{records.length}</small>{/if}</button>
              {/each}
            </div>
          {/if}
          <label class="search-field"><Search size={16} /><input type="search" bind:value={query} placeholder={'搜尋' + activeModule.short + '…'} aria-label={'搜尋' + activeModule.short} /></label>
        </div>
        {#if loadingRecords}
          <div class="empty" role="status">讀取資料中…</div>
        {:else}
          <RecordList {activeModule} records={filteredRecords} filtered={!!query.trim() || renewalFilter !== 'all'} onEdit={openRecord} onDuplicate={duplicateRecord} onDelete={deleteRecord} onAdjustAmount={adjustAmount} />
        {/if}
        <div class="list-footer" role="status"><span class="tiny-dot green"></span>{filteredRecords.length === records.length ? '共 ' + records.length + ' 筆資料' : '顯示 ' + filteredRecords.length + ' 筆，共 ' + records.length + ' 筆'}</div>
      </section>

      <section class="data-tools" aria-labelledby="data-heading">
        <h2 id="data-heading">資料工具</h2>
        <div class="tool-shortcuts">
          <input type="file" accept=".csv,text/csv" bind:this={fileInput} on:change={importCsv} hidden />
          {#each [
            { title: '匯入 CSV', hint: '從檔案加入資料', icon: FileUp, run: () => fileInput.click() },
            { title: '匯出 CSV', hint: '下載目前模組資料', icon: FileDown, run: exportCsv },
            { title: '資料庫設定', hint: mode === 'back4app' ? '已使用 Back4app' : '連接 Back4app', icon: Database, run: openDatabase }
          ] as tool}
            <button type="button" class="shortcut" on:click={tool.run}><span class="shortcut-icon"><svelte:component this={tool.icon} size={20} /></span><span><strong>{tool.title}</strong><small>{tool.hint}</small></span><ArrowUpRight size={15} /></button>
          {/each}
        </div>
        {#if importMessage}<p class="notice" role="status">{importMessage}</p>{/if}
      </section>
    {/if}
  </main>
</div>

<dialog class="editor-dialog" bind:this={dialog} aria-labelledby="dialog-title" on:cancel={(event) => { if (saving) event.preventDefault(); }}>
  <div class="dialog-head">
    <h2 id="dialog-title">{panel === 'database' ? '資料庫設定' : (editingId ? '編輯' : '新增') + activeModule.short}</h2>
    <button class="icon-button" type="button" disabled={saving} aria-label="關閉視窗" on:click={() => dialog.close()}><X size={20} /></button>
  </div>
  {#if dialogMessage}<p class="notice" role="status">{dialogMessage}</p>{/if}
  {#if panel === 'database'}
    <Back4appPanel bind:config={draftConfig} {activeModule} onSave={saveDatabaseConfig} onTest={testDatabaseConnection} onUseLocal={useLocalStorage} />
  {:else}
    <RecordForm bind:form {activeModule} {editingId} {saving} onSubmit={submitRecord} onCancel={() => { if (!saving) dialog.close(); }} />
  {/if}
</dialog>
