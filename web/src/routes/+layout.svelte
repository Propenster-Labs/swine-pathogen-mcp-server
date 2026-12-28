<script lang="ts">
  import '../app.css';
  import CorpusBar from '$lib/components/CorpusBar.svelte';
  let { children, data } = $props();
  let sidebarOpen = $state(true);
  let mobileMenuOpen = $state(false);
</script>

<div class="app">
  <CorpusBar
    corpus={data.corpus}
    mobileMenuOpen={mobileMenuOpen}
    onToggleMobileMenu={() => (mobileMenuOpen = !mobileMenuOpen)}
  />
  <div class="shell">
    <!-- Backdrop for mobile/tablet slide-over sidebar -->
    <div
      class="sidebar-backdrop"
      class:visible={mobileMenuOpen}
      role="presentation"
      onclick={() => (mobileMenuOpen = false)}
    ></div>

    <aside
      class="sidebar"
      class:collapsed={!sidebarOpen}
      class:mobile-open={mobileMenuOpen}
      aria-label="Workspace sidebar"
    >
      <div class="sidebar-top">
        <button
          type="button"
          class="btn sidebar-new"
          onclick={() => {
            mobileMenuOpen = false;
            location.assign('/');
          }}
        >
          <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M5 12h14"></path><path d="M12 5v14"></path>
          </svg>
          <span>New chat</span>
        </button>

        <button
          type="button"
          class="btn btn-icon desktop-collapse-btn"
          onclick={() => (sidebarOpen = !sidebarOpen)}
          aria-label={sidebarOpen ? 'Collapse sidebar' : 'Expand sidebar'}
          title={sidebarOpen ? 'Collapse sidebar' : 'Expand sidebar'}
        >
          {#if sidebarOpen}
            <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="m15 18-6-6 6-6"></path>
            </svg>
          {:else}
            <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="m9 18 6-6-6-6"></path>
            </svg>
          {/if}
        </button>
      </div>

      {#if sidebarOpen || mobileMenuOpen}
        <div class="sidebar-section">
          <div class="sidebar-label">Corpus</div>
          {#if data.corpus?.strata?.length}
            {#each data.corpus.strata as s}
              <div class="sidebar-item">
                <span class="mono">{s.pathogen}</span>
                <span class="muted">{s.gene} · {s.records.toLocaleString()}</span>
              </div>
            {/each}
          {:else}
            <div class="sidebar-empty">
              {data.corpus?.degraded ? 'Corpus API unreachable' : 'No sequences ingested'}
            </div>
          {/if}
        </div>

        <div class="sidebar-section">
          <div class="sidebar-label">Capabilities</div>
          <div class="sidebar-cap"><span class="cap-dot" aria-hidden="true"></span><span>Corpus coverage &amp; search</span></div>
          <div class="sidebar-cap"><span class="cap-dot" aria-hidden="true"></span><span>Counts &amp; 95% Wilson CIs</span></div>
          <div class="sidebar-cap"><span class="cap-dot" aria-hidden="true"></span><span>MAFFT sequence alignment</span></div>
          <div class="sidebar-cap"><span class="cap-dot" aria-hidden="true"></span><span>FastTree / IQ-TREE 2 trees</span></div>
          <div class="sidebar-cap"><span class="cap-dot" aria-hidden="true"></span><span>Nextclade &amp; octoFLU BLAST</span></div>
        </div>
      {/if}

      <div class="sidebar-footer">
        <a
          class="maintainer-link"
          href="https://github.com/propenster-labs/swine-pathogen-mcp-server"
          target="_blank"
          rel="noopener noreferrer"
          title="Propenster Labs on GitHub"
        >
          <svg
            class="icon"
            viewBox="0 0 16 16"
            fill="currentColor"
            aria-hidden="true"
          >
            <path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z" />
          </svg>
          {#if sidebarOpen || mobileMenuOpen}
            <span><strong>Propenster Labs</strong> · GitHub</span>
          {/if}
        </a>
        {#if sidebarOpen || mobileMenuOpen}
          <a
            class="maintainer-link"
            href="https://propenster.me/"
            target="_blank"
            rel="noopener noreferrer"
          >
            <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M15 3h6v6"></path><path d="M10 14 21 3"></path><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path>
            </svg>
            <span>propenster.me</span>
          </a>
        {/if}
      </div>
    </aside>

    <main class="main-pane">
      {@render children()}
    </main>
  </div>
</div>
