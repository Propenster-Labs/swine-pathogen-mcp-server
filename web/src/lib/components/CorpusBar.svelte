<script lang="ts">
  import { onMount } from 'svelte';

  let {
    corpus,
    mobileMenuOpen = false,
    onToggleMobileMenu
  }: {
    corpus: {
      version: string;
      last_ingest: string | null;
      degraded?: boolean;
      earliest: string | null;
      latest: string | null;
      strata: { pathogen: string; gene: string; records: number }[];
    };
    mobileMenuOpen?: boolean;
    onToggleMobileMenu?: () => void;
  } = $props();

  const fmt = new Intl.NumberFormat();
  let isDark = $state(false);

  onMount(() => {
    isDark = document.documentElement.dataset.theme === 'dark';
  });

  const stale = $derived.by(() => {
    if (!corpus.last_ingest) return true;
    const age = Date.now() - new Date(corpus.last_ingest).getTime();
    return age > 7 * 864e5;
  });

  function toggleTheme() {
    const r = document.documentElement;
    const next = r.dataset.theme === 'dark' ? 'light' : 'dark';
    r.dataset.theme = next;
    isDark = next === 'dark';
    try { localStorage.setItem('sentinel-theme', next); } catch {}
  }
</script>

<header class="app-bar">
  <div class="app-bar-left">
    {#if onToggleMobileMenu}
      <button
        type="button"
        class="btn btn-icon mobile-menu-btn"
        onclick={onToggleMobileMenu}
        aria-label={mobileMenuOpen ? 'Close sidebar' : 'Open sidebar'}
        aria-expanded={mobileMenuOpen}
      >
        {#if mobileMenuOpen}
          <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M18 6 6 18"></path><path d="m6 6 12 12"></path>
          </svg>
        {:else}
          <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <line x1="4" x2="20" y1="6" y2="6"></line><line x1="4" x2="20" y1="12" y2="12"></line><line x1="4" x2="20" y1="18" y2="18"></line>
          </svg>
        {/if}
      </button>
    {/if}

    <a
      class="brand-mark"
      href="https://propenster.me/"
      target="_blank"
      rel="noopener noreferrer"
      title="Propenster Labs"
    >
      P
    </a>

    <div class="app-brand">
      <span class="brand-title">SPMS</span>
      <span class="brand-divider" aria-hidden="true"></span>
      <span class="brand-sub">Swine Pathogen MCP Server</span>
    </div>

    {#if corpus.strata?.length}
      <div class="corpus-strip">
        {#each corpus.strata as s}
          <div class="corpus-stat">
            <span class="n">{fmt.format(s.records)}</span>
            <span class="what">{s.pathogen} {s.gene}</span>
          </div>
        {/each}
        {#if corpus.earliest && corpus.latest}
          <div class="corpus-span">{corpus.earliest} — {corpus.latest}</div>
        {/if}
      </div>
    {/if}
  </div>

  <div class="topbar-right">
    {#if corpus.degraded}
      <span class="corpus-sync stale">
        <svg width="8" height="8" viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><circle cx="6" cy="6" r="4"></circle></svg>
        <span>API offline</span>
      </span>
    {:else if stale}
      <span class="corpus-sync stale">
        <svg width="8" height="8" viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><circle cx="6" cy="6" r="4"></circle></svg>
        <span>Synced {corpus.last_ingest ?? 'never'}</span>
      </span>
    {:else}
      <span class="corpus-sync">
        <svg width="8" height="8" viewBox="0 0 12 12" aria-hidden="true"><circle cx="6" cy="6" r="3.5" fill="var(--ok)"></circle></svg>
        <span>Synced {corpus.last_ingest}</span>
      </span>
    {/if}

    <button
      type="button"
      class="btn"
      onclick={toggleTheme}
      aria-label={isDark ? 'Switch to light mode' : 'Switch to dark mode'}
      title={isDark ? 'Switch to light mode' : 'Switch to dark mode'}
    >
      {#if isDark}
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <circle cx="12" cy="12" r="4"></circle>
          <path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M6.34 17.66l-1.41 1.41M19.07 4.93l-1.41 1.41"></path>
        </svg>
        <span>Light</span>
      {:else}
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M12 3a6 6 0 0 0 9 9 9 9 0 1 1-9-9Z"></path>
        </svg>
        <span>Dark</span>
      {/if}
    </button>
  </div>
</header>
