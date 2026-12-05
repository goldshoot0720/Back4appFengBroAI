<script lang="ts">
  import Ellipsis from '@lucide/svelte/icons/ellipsis';

  export let label: string;
  export let actions: Array<{ label: string; icon: typeof Ellipsis; run: () => void; destructive?: boolean }>;

  let menu: HTMLDetailsElement;
  let trigger: HTMLElement;

  function close() {
    menu.open = false;
    trigger.focus();
  }

  function onKey(event: KeyboardEvent) {
    if (event.key === 'Escape' && menu.open) close();
  }
</script>

<details class="row-menu" bind:this={menu} on:focusout={(event) => { if (!menu.contains(event.relatedTarget as Node)) menu.open = false; }}>
  <summary class="icon-button" aria-label={label} bind:this={trigger} on:keydown={onKey}><Ellipsis size={19} /></summary>
  <div class="menu-items">
    {#each actions as action}
      <button type="button" class:destructive={action.destructive} on:keydown={onKey} on:click={() => { close(); action.run(); }}>
        <svelte:component this={action.icon} size={15} />{action.label}
      </button>
    {/each}
  </div>
</details>
