<script lang="ts">
  import Aperture from '@lucide/svelte/icons/aperture';
  import CalendarDays from '@lucide/svelte/icons/calendar-days';
  import Copy from '@lucide/svelte/icons/copy';
  import Minus from '@lucide/svelte/icons/minus';
  import Pencil from '@lucide/svelte/icons/pencil';
  import Plus from '@lucide/svelte/icons/plus';
  import SearchX from '@lucide/svelte/icons/search-x';
  import Trash2 from '@lucide/svelte/icons/trash-2';
  import ActionMenu from './ActionMenu.svelte';
  import type { ModuleConfig, RecordItem } from '$lib/types';
  import { primaryValue, recordSummary, statusText } from '$lib/record';

  export let activeModule: ModuleConfig;
  export let records: RecordItem[] = [];
  export let filtered = false;
  export let onEdit: (item: RecordItem) => void;
  export let onDuplicate: (item: RecordItem) => void;
  export let onDelete: (item: RecordItem) => void;
  export let onAdjustAmount: (item: RecordItem, delta: number) => void;

  function host(value: unknown) {
    try { return new URL(String(value)).hostname.replace(/^www\./, ''); }
    catch { return ''; }
  }
  function brand(domain: string) {
    if (domain === 'proton.me' || domain.endsWith('.proton.me')) return 'proton';
    if (['chatgpt.com', 'openai.com', 'chat.openai.com'].includes(domain)) return 'chatgpt';
    return '';
  }
</script>

{#snippet actions(item: RecordItem)}
  <ActionMenu label={'操作 ' + primaryValue(activeModule, item)} actions={[
    { label: '編輯', icon: Pencil, run: () => onEdit(item) },
    { label: '複製', icon: Copy, run: () => onDuplicate(item) },
    { label: '刪除', icon: Trash2, run: () => onDelete(item), destructive: true }
  ]} />
{/snippet}

{#if !records.length}
  <div class="empty"><SearchX size={26} /><strong>{filtered ? '沒有符合條件的資料' : '目前沒有資料'}</strong><span>{filtered ? '試試其他關鍵字或篩選條件。' : '新增第一筆資料，或匯入 CSV 檔案。'}</span></div>
{:else if activeModule.id === 'subscription'}
  <table class="sub-table" aria-label="訂閱清單">
    <thead><tr><th scope="col">服務名稱</th><th scope="col">訂閱費用</th><th scope="col">下次扣款日</th><th scope="col">續訂狀態</th><th scope="col"><span class="sr-only">操作</span></th></tr></thead>
    <tbody>
      {#each records as item (item.id)}
        {@const domain = host(item.site)}
        {@const identity = brand(domain)}
        {@const name = primaryValue(activeModule, item) || '未命名'}
        {@const auto = item.continue === true || item.continue === 'true'}
        <tr>
          <td class="service-cell"><button class="service-name" type="button" on:click={() => onEdit(item)}>
            <span class="service-icon" class:proton={identity === 'proton'} class:openai={identity === 'chatgpt'} aria-hidden="true">
              {#if identity === 'chatgpt'}<Aperture size={23} />{:else if identity === 'proton'}<i></i>{:else}{name.slice(0, 1).toUpperCase()}{/if}
            </span>
            <span><strong>{name}</strong>{#if domain || item.account}<small>{domain || item.account}</small>{/if}</span>
          </button></td>
          <td class="money-cell"><strong>{Number(item.price || 0).toLocaleString('zh-TW', {maximumFractionDigits: 4})}</strong> <small>{item.currency || '未指定'}</small></td>
          <td class="date-cell"><span><CalendarDays size={14} />{item.nextdate ? String(item.nextdate).replaceAll('-', '/') : '未設定'}</span>{#if item.nextdate}<small>{statusText(item)}</small>{/if}</td>
          <td class="status-cell"><span class="renewal" class:auto><i></i>{auto ? '自動續訂' : '未啟用續訂'}</span></td>
          <td class="actions-cell">{@render actions(item)}</td>
        </tr>
      {/each}
    </tbody>
  </table>
{:else}
  <div class="generic-records">
    {#each records as item (item.id)}
      <article class="generic-record">
        <span class="service-icon">{activeModule.icon}</span>
        <div class="record-info">
          <button type="button" class="text-link" on:click={() => onEdit(item)}>{primaryValue(activeModule, item) || '未命名'}</button>
          <p>{recordSummary(activeModule, item)}</p>
          {#if item.note || item.content}<p class="record-content">{item.note || item.content}</p>{/if}
          {#if statusText(item)}<small>{statusText(item)}</small>{/if}
        </div>
        {#if activeModule.id === 'food'}
          <div class="stock">
            <button class="icon-button" aria-label="減少庫存" type="button" on:click={() => onAdjustAmount(item, -1)}><Minus size={14} /></button><strong>{item.amount}</strong>
            <button class="icon-button" aria-label="增加庫存" type="button" on:click={() => onAdjustAmount(item, 1)}><Plus size={14} /></button>
          </div>
        {/if}
        {@render actions(item)}
      </article>
    {/each}
  </div>
{/if}
