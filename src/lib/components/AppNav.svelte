<script lang="ts">
  import { onMount } from 'svelte';
  import type { ToolTab } from '$lib/components/ToolPanel.svelte';
  import type { ModuleConfig } from '$lib/types';
  import { applyTheme, nextTheme, readTheme, themeGlyph, themeLabel, type ThemeMode } from '$lib/theme';

  export let modules: ModuleConfig[];
  export let activeModule: ModuleConfig;
  export let activeLabel = '';
  export let toolTab: ToolTab = 'price';
  export let onSelect: (module: ModuleConfig) => void;
  export let onToolTabChange: (tab: ToolTab) => void = () => undefined;

  const toolChildren: Array<{ id: ToolTab; label: string; icon: string; subtitle: string }> = [
    { id: 'price', label: '鋒兄比價', icon: '⌕', subtitle: 'BigGo 歷史價' },
    { id: 'phone', label: '手機比價', icon: '▯', subtitle: '地標 / 傑昇' },
    { id: 'tube', label: '鋒兄Tube', icon: '▷', subtitle: 'YouTube RSS' },
    { id: 'finance', label: '鋒兄金融', icon: '▥', subtitle: 'Yahoo 報價' }
  ];

  let themeMode: ThemeMode = 'system';
  let sheetOpen = false;

  $: toolsModule = modules.find((module) => module.id === 'tools');
  $: dockModules = modules.slice(0, 4);
  $: isDockActive = dockModules.some((module) => module.id === activeModule.id);
  $: showSubnav = activeModule.id === 'tools';

  onMount(() => {
    themeMode = readTheme();
    applyTheme(themeMode);

    const media = window.matchMedia('(prefers-color-scheme: dark)');
    const onSystemChange = () => {
      if (themeMode === 'system') applyTheme('system');
    };
    media.addEventListener('change', onSystemChange);

    const onKeyDown = (event: KeyboardEvent) => {
      if (event.key === 'Escape') sheetOpen = false;
    };
    window.addEventListener('keydown', onKeyDown);

    return () => {
      media.removeEventListener('change', onSystemChange);
      window.removeEventListener('keydown', onKeyDown);
    };
  });

  function toggleTheme() {
    themeMode = nextTheme(themeMode);
    applyTheme(themeMode);
  }

  function pick(module: ModuleConfig) {
    sheetOpen = false;
    onSelect(module);
  }

  function selectToolChild(tab: ToolTab) {
    if (toolsModule && activeModule.id !== 'tools') onSelect(toolsModule);
    onToolTabChange(tab);
  }
</script>

<!-- 平板圖示側欄 768–1023px -->
<aside class="rail-nav" aria-label="模組導覽">
  <div class="rail-head">
    <span class="brand-mark">⌘</span>
  </div>
  <nav class="rail-items" aria-label="主要導覽">
    {#each modules as module}
      <button
        type="button"
        title={module.title}
        aria-current={module.id === activeModule.id ? 'page' : undefined}
        class:active={module.id === activeModule.id}
        on:click={() => pick(module)}
      >
        <span class="glyph">{module.icon}</span>
        <span class="label">{module.short}</span>
      </button>
    {/each}
  </nav>
  <div class="rail-foot">
    <button type="button" on:click={toggleTheme} title={themeLabel(themeMode)}>
      <span class="glyph">{themeGlyph(themeMode)}</span>
      <span class="label">主題</span>
    </button>
  </div>
</aside>

<header class="chrome">
  <div class="chrome-row">
    <div class="brand">
      <span class="brand-mark">⌘</span>
      <div class="brand-text">
        <p>FengBro</p>
        <h1 class="chrome-title">{activeLabel || activeModule.title}</h1>
      </div>
    </div>

    <nav class="top-tabs" aria-label="主要導覽">
      {#each modules as module}
        <button
          type="button"
          aria-current={module.id === activeModule.id ? 'page' : undefined}
          class:active={module.id === activeModule.id}
          on:click={() => pick(module)}
        >
          <span class="glyph">{module.icon}</span>
          <span>
            <strong>{module.short}</strong>
            <small>{module.className}</small>
          </span>
        </button>
      {/each}
    </nav>

    <div class="chrome-actions">
      <div class="mode-cluster">
        <button
          class="icon-button"
          type="button"
          on:click={toggleTheme}
          aria-label={`切換主題（目前：${themeLabel(themeMode)}）`}
          title={themeLabel(themeMode)}
        >
          {themeGlyph(themeMode)}
        </button>
        <div class="mode-label">
          <p>Design Mode</p>
          <strong>Impeccable 2026</strong>
        </div>
      </div>
      <button
        class="icon-button menu-button"
        type="button"
        aria-expanded={sheetOpen}
        aria-controls="module-sheet"
        aria-label={sheetOpen ? '關閉選單' : '開啟選單'}
        on:click={() => (sheetOpen = !sheetOpen)}
      >
        {sheetOpen ? '✕' : '☰'}
      </button>
    </div>
  </div>

  {#if showSubnav}
    <div class="subnav-row">
      <nav class="subnav" aria-label="鋒兄工具子項目">
        {#each toolChildren as child}
          <button
            type="button"
            aria-current={toolTab === child.id ? 'page' : undefined}
            class:active={toolTab === child.id}
            on:click={() => selectToolChild(child.id)}
          >
            <span class="glyph">{child.icon}</span>
            <span>
              <strong>{child.label}</strong>
              <small>{child.subtitle}</small>
            </span>
          </button>
        {/each}
      </nav>
    </div>
  {/if}
</header>

<!-- 手機底部 dock -->
<nav class="dock" aria-label="手機快捷選單">
  <div class="dock-inner">
    {#each dockModules as module}
      <button
        type="button"
        aria-current={module.id === activeModule.id ? 'page' : undefined}
        class:active={module.id === activeModule.id}
        on:click={() => pick(module)}
      >
        <span class="glyph">{module.icon}</span>
        <span class="label">{module.short}</span>
      </button>
    {/each}
    <button
      type="button"
      class:active={sheetOpen || !isDockActive}
      aria-expanded={sheetOpen}
      aria-controls="module-sheet"
      on:click={() => (sheetOpen = !sheetOpen)}
    >
      <span class="glyph">⊞</span>
      <span class="label">更多</span>
    </button>
  </div>
</nav>

{#if sheetOpen}
  <button class="sheet-backdrop" type="button" aria-label="關閉選單背景" on:click={() => (sheetOpen = false)}></button>
  <div id="module-sheet" class="sheet" role="dialog" aria-modal="true" aria-label="全部模組">
    <span class="sheet-handle" aria-hidden="true"></span>
    <div class="sheet-head">
      <strong>全部模組</strong>
      <button class="icon-button menu-button" type="button" aria-label="關閉選單" on:click={() => (sheetOpen = false)}>✕</button>
    </div>
    <div class="sheet-body">
      <div class="sheet-grid">
        {#each modules as module}
          <button
            type="button"
            aria-current={module.id === activeModule.id ? 'page' : undefined}
            class:active={module.id === activeModule.id}
            on:click={() => pick(module)}
          >
            <span class="glyph">{module.icon}</span>
            <span class="label">{module.short}</span>
          </button>
        {/each}
      </div>
    </div>
  </div>
{/if}
