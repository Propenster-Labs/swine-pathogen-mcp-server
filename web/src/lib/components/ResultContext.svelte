<script lang="ts">
  import type { ResultContext } from '$lib/types';
  let { ctx }: { ctx: ResultContext } = $props();
</script>

<div class="context-foot">
  <span>corpus <code>{ctx.corpus_version}</code></span>
  <span><code>{ctx.query}</code></span>
  <span class="mono">n = {ctx.n.toLocaleString()}</span>
  {#if ctx.excluded_qc > 0}
    <span>· {ctx.excluded_qc.toLocaleString()} excluded (QC)</span>
  {/if}
  {#if ctx.excluded_imprecise_date > 0}
    <span>· {ctx.excluded_imprecise_date.toLocaleString()} excluded (date precision)</span>
  {/if}
  {#if ctx.collapsed_duplicates > 0}
    <span>· {ctx.collapsed_duplicates.toLocaleString()} duplicates collapsed</span>
  {/if}
</div>

{#each ctx.caveats as caveat}
  <div class="callout warn" style="margin-top:10px">
    <span class="ico">
      <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z"></path><path d="M12 9v4"></path><path d="M12 17h.01"></path>
      </svg>
    </span>
    <span>{caveat}</span>
  </div>
{/each}
