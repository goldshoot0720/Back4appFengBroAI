<script lang="ts">
  import { onMount, tick } from 'svelte';
  import CalendarDays from '@lucide/svelte/icons/calendar-days';
  import ChevronRight from '@lucide/svelte/icons/chevron-right';
  import CircleQuestionMark from '@lucide/svelte/icons/circle-question-mark';
  import CreditCard from '@lucide/svelte/icons/credit-card';
  import Database from '@lucide/svelte/icons/database';
  import KeyRound from '@lucide/svelte/icons/key-round';
  import Landmark from '@lucide/svelte/icons/landmark';
  import Menu from '@lucide/svelte/icons/menu';
  import Monitor from '@lucide/svelte/icons/monitor';
  import Moon from '@lucide/svelte/icons/moon';
  import NotebookPen from '@lucide/svelte/icons/notebook-pen';
  import Package from '@lucide/svelte/icons/package';
  import PanelsTopLeft from '@lucide/svelte/icons/panels-top-left';
  import Repeat2 from '@lucide/svelte/icons/repeat-2';
  import Settings from '@lucide/svelte/icons/settings';
  import Sun from '@lucide/svelte/icons/sun';
  import Wrench from '@lucide/svelte/icons/wrench';
  import X from '@lucide/svelte/icons/x';
  import { applyTheme, nextTheme, readTheme, themeLabel, type ThemeMode } from '$lib/theme';
  import type { ModuleConfig, RepositoryMode } from '$lib/types';

  export let modules: ModuleConfig[];
  export let activeModule: ModuleConfig;
  export let mode: RepositoryMode;
  export let onSelect: (module: ModuleConfig) => void;
  export let onDatabase: () => void;

  const icons = { subscription: CreditCard, food: Package, article: NotebookPen, commonaccount: KeyRound, bank: Landmark, routine: Repeat2, tools: Wrench, settings: Settings, about: CircleQuestionMark };
  const utilityIds = new Set(['tools', 'settings', 'about']);
  const groups = [
    { title: '工作空間', utility: false },
    { title: '工具與系統', utility: true }
  ];
  let theme: ThemeMode = 'system';
  let mobileOpen = false;
  let trigger: HTMLButtonElement;
  let sidebar: HTMLElement;
  let date = '';
  onMount(() => {
    theme = readTheme();
    applyTheme(theme);
    date = new Intl.DateTimeFormat('zh-TW', { year: 'numeric', month: 'long', day: 'numeric', weekday: 'short', timeZone: 'Asia/Taipei' }).format(new Date());
    const media = matchMedia('(prefers-color-scheme: dark)');
    const change = () => { if (theme === 'system') applyTheme(theme); };
    const wide = matchMedia('(min-width: 761px)');
    const resize = () => { if (wide.matches) mobileOpen = false; };
    media.addEventListener('change', change);
    wide.addEventListener('change', resize);
    return () => { media.removeEventListener('change', change); wide.removeEventListener('change', resize); };
  });

  function toggleTheme() {
    theme = nextTheme(theme);
    applyTheme(theme);
  }

  async function toggleNav() {
    if (mobileOpen) {
      closeNav();
      return;
    }
    mobileOpen = true;
    await tick();
    sidebar.querySelector<HTMLElement>('[aria-current="page"]')?.focus();
  }

  function closeNav() {
    if (mobileOpen) {
      mobileOpen = false;
      trigger?.focus();
    }
  }
</script>

<svelte:window on:keydown={(event) => { if (event.key === 'Escape') closeNav(); }} />
<a class="skip-link" href="#content">跳至主要內容</a>
<header class="topbar">
  <div class="breadcrumb">
    <button class="icon-button mobile-trigger" type="button" aria-label={mobileOpen ? '關閉導覽' : '開啟導覽'} aria-expanded={mobileOpen} aria-controls="workspace-nav" bind:this={trigger} on:click={toggleNav}>
      {#if mobileOpen}<X size={20} />{:else}<Menu size={20} />{/if}
    </button>
    <PanelsTopLeft size={17} class="crumb-icon" /><span>工作台</span><ChevronRight size={13} /><strong>{activeModule.title}</strong>
  </div>
  <div class="topbar-end">
    <span class="today"><CalendarDays size={15} />{date}</span>
    <button class="icon-button" type="button" aria-label={'切換主題，' + themeLabel(theme)} title={themeLabel(theme)} on:click={toggleTheme}>
      {#if theme === 'dark'}<Moon size={18} />{:else if theme === 'light'}<Sun size={18} />{:else}<Monitor size={18} />{/if}
    </button>
  </div>
</header>
{#if mobileOpen}<button class="nav-backdrop" type="button" aria-label="收合導覽" on:click={closeNav}></button>{/if}
<aside bind:this={sidebar} class="sidebar" class:expanded={mobileOpen} id="workspace-nav" on:focusout={(event) => { if (mobileOpen && event.relatedTarget instanceof Node && !event.currentTarget.contains(event.relatedTarget) && event.relatedTarget !== trigger) closeNav(); }}>
  <div class="brand">
    <span class="brand-symbol" aria-hidden="true"><i></i><i></i><i></i></span>
    <div><strong>FengBro <b>AI</b></strong><small>個人工作台</small></div>
  </div>
  <nav aria-label="模組導覽">
    {#each groups as group}
      <div class="nav-group">
        <p>{group.title}</p>
        {#each modules.filter((module) => utilityIds.has(module.id) === group.utility) as module}
          <button type="button" title={module.title} aria-current={module.id === activeModule.id ? 'page' : undefined} on:click={() => { closeNav(); onSelect(module); }}>
            <svelte:component this={icons[module.id as keyof typeof icons]} size={18} strokeWidth={1.7} />
            <span>{module.title}</span>{#if module.id === activeModule.id}<i class="active-dot"></i>{/if}
          </button>
        {/each}
      </div>
    {/each}
  </nav>
  <button class="storage-mode" type="button" on:click={() => { closeNav(); onDatabase(); }}>
    <span class="storage-icon"><Database size={17} /></span>
    <span><small>資料儲存</small><strong><i></i>{mode === 'back4app' ? 'Back4app' : '本機模式'}</strong></span>
    <ChevronRight size={15} />
  </button>
</aside>
