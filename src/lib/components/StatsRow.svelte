<script lang="ts">
  import Coins from '@lucide/svelte/icons/coins';
  import CreditCard from '@lucide/svelte/icons/credit-card';
  import Database from '@lucide/svelte/icons/database';
  import Layers from '@lucide/svelte/icons/layers';
  import List from '@lucide/svelte/icons/list';
  import Repeat2 from '@lucide/svelte/icons/repeat-2';
  import SlidersHorizontal from '@lucide/svelte/icons/sliders-horizontal';
  import Wallet from '@lucide/svelte/icons/wallet';
  import Wifi from '@lucide/svelte/icons/wifi';
  import type { ModuleConfig, RecordItem, RepositoryMode } from '$lib/types';

  export let activeModule: ModuleConfig;
  export let records: RecordItem[];
  export let mode: RepositoryMode;

  function sumByCurrency(items: RecordItem[]) {
    const totals = new Map<string, number>();
    for (const item of items) {
      const currency = String(item.currency || '').trim().toUpperCase() || '未指定';
      totals.set(currency, (totals.get(currency) || 0) + (Number(item.price) || 0));
    }
    return [...totals].sort(([a], [b]) => a === 'TWD' ? -1 : b === 'TWD' ? 1 : a.localeCompare(b));
  }
  const format = (n: number) => n.toLocaleString('zh-TW', {maximumFractionDigits: 4});
  $: sub = activeModule.id === 'subscription';
  $: sums = sub ? sumByCurrency(records) : [];
  $: first = sums[0];
  $: renewing = records.filter((item) => item.continue === true || item.continue === 'true').length;
  $: money = ['food', 'bank'].includes(activeModule.id);
  $: total = records.reduce((sum, item) => sum + (activeModule.id === 'bank' ? Number(item.deposit) || 0 : (Number(item.price) || 0) * (Number(item.amount) || 0)), 0);
</script>

<section class="stats-row" aria-label="模組摘要">
  <article class="metric feature-metric">
    <div class="card-art" class:document-art={!sub && !money} aria-hidden="true">
      <div class="payment-card rear-card"></div>
      <div class="payment-card front-card">{#if sub || money}<span class="card-chip"></span><Wifi size={17} />{/if}<i></i><b></b></div>
    </div>
    <div class="feature-content">
      <h2><span class="metric-icon">{#if sub || money}<Wallet size={17} />{:else}<Layers size={17} />{/if}</span>{sub ? '訂閱金額合計' : money ? (activeModule.id === 'bank' ? '帳戶餘額合計' : '庫存總值') : '資料總覽'}</h2>
      <div class="metric-value">{#if sub || money}<small>{sub ? (first?.[0] === 'TWD' ? 'NT$' : (first?.[0] ?? '')) : ''}</small>{format(sub ? first?.[1] || 0 : total)}{:else}{format(records.length)}<em>筆</em>{/if}</div>
      <div class="metric-foot">{#if sub}<Coins size={14} />{sums.length > 1 ? '另計 ' + sums.slice(1).map(([c, n]) => c + ' ' + format(n)).join(' · ') : first ? first[0] : '尚無金額'}{:else}<Layers size={14} />{activeModule.title}{/if}</div>
    </div>
  </article>
  <article class="metric">
    <h2><span class="metric-icon mint">{#if sub}<CreditCard size={18} />{:else}<List size={18} />{/if}</span>{sub ? '訂閱服務' : '資料欄位'}</h2>
    <div class="metric-value">{sub ? records.length : activeModule.fields.length}<em>{sub ? '項' : '個'}</em></div>
    <div class="metric-foot"><span class="tiny-dot green"></span>{sub ? '共 ' + sums.length + ' 種計價幣別' : activeModule.className}</div>
  </article>
  <article class="metric">
    <h2><span class="metric-icon sand">{#if sub}<Repeat2 size={18} />{:else}<Database size={18} />{/if}</span>{sub ? '自動續訂' : '資料來源'}</h2>
    <div class="metric-value" class:text-value={!sub}>{#if sub}{renewing}<em>項</em>{:else}{mode === 'back4app' ? 'Back4app' : '本機'}{/if}</div>
    <div class="metric-foot">{#if sub}<span class="tiny-dot gold"></span>佔全部訂閱 {records.length ? Math.round(renewing / records.length * 100) : 0}%{:else}<SlidersHorizontal size={13} />{mode === 'back4app' ? 'Parse 資料庫' : '瀏覽器儲存空間'}{/if}</div>
  </article>
</section>
