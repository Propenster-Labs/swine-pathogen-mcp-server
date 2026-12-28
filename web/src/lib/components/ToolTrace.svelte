<script lang="ts">
  import type { StreamEvent } from '$lib/types';
  let { events }: { events: StreamEvent[] } = $props();

  type Step = { tool: string; summary: string; ms?: number; ok?: boolean };

  const steps = $derived.by(() => {
    const out: Step[] = [];
    for (const e of events) {
      if (e.type === 'tool_start') out.push({ tool: e.tool, summary: e.summary });
      else if (e.type === 'tool_end') {
        const s = [...out].reverse().find((x) => x.tool === e.tool && x.ms === undefined);
        if (s) { s.ms = e.ms; s.ok = e.ok; }
      }
    }
    return out;
  });

  const jobs = $derived(events.filter((e) => e.type === 'job') as Extract<StreamEvent, { type: 'job' }>[]);
</script>

{#if steps.length > 0 || jobs.length > 0}
  <div class="trace">
    {#each steps as s}
      <div class="trace-step">
        {#if s.ok === true}
          <span class="trace-ok">
            <svg class="icon-sm" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"></path></svg>
          </span>
        {:else if s.ok === false}
          <span class="trace-err">
            <svg class="icon-sm" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M18 6 6 18"></path><path d="m6 6 12 12"></path></svg>
          </span>
        {:else}
          <span class="spinner"></span>
        {/if}
        <code>{s.tool}</code>
        <span>{s.summary}</span>
        {#if s.ms !== undefined}<span class="mono">· {(s.ms / 1000).toFixed(1)} s</span>{/if}
      </div>
    {/each}

    {#each jobs as j}
      <div class="trace-step">
        <span class="spinner"></span>
        <code>{j.job_id.slice(0, 8)}</code>
        <span>{j.state}</span>
        {#if j.progress !== null}<span class="mono">· {Math.round(j.progress * 100)}%</span>{/if}
        {#if j.eta_s !== null}<span>· about {Math.ceil(j.eta_s / 60)} min left</span>{/if}
      </div>
    {/each}
  </div>
{/if}
