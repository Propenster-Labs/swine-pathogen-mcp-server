<script lang="ts">
  import type { AggregateResponse } from '$lib/types';
  import { fmtProportion } from '$lib/types';
  import ResultContext from './ResultContext.svelte';

  let { data, dimensions, title }: {
    data: AggregateResponse;
    dimensions: string[];
    title: string;
  } = $props();

  const maxUpper = $derived(
    Math.max(0.01, ...data.rows.map((r) => r.ci95?.[1] ?? r.proportion ?? 0))
  );
  const pct = (x: number) => `${((x / maxUpper) * 100).toFixed(1)}%`;
</script>

<div class="card">
  <div class="card-head"><h2 class="card-title">{title}</h2></div>

  <div class="table-scroll">
    <table class="data">
      <thead>
        <tr>
          {#each dimensions as d}<th>{d}</th>{/each}
          <th class="num">n</th>
          <th>share (95% CI)</th>
        </tr>
      </thead>
      <tbody>
        {#each data.rows as row}
          <tr>
            {#each row.keys as k}<td class="mono">{k || '—'}</td>{/each}
            <td class="num mono">{row.n.toLocaleString()}</td>
            <td>
              <div class="ci">
                {#if row.ci95}
                  <div
                    class="ci-track"
                    style="--ci-lo:{pct(row.ci95[0])};--ci-hi:{(100 - (row.ci95[1] / maxUpper) * 100).toFixed(1)}%"
                  ></div>
                {/if}
                <span class="ci-text">{fmtProportion(row.proportion, row.ci95)}</span>
              </div>
            </td>
          </tr>
        {/each}
      </tbody>
    </table>
  </div>

  {#if data.rows.length === 0}
    <div class="callout warn" style="margin-top:10px">
      <span class="ico">
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z"></path><path d="M12 9v4"></path><path d="M12 17h.01"></path>
        </svg>
      </span>
      <span>
        No records matched. With this corpus version that means the data was never ingested
        for this stratum, or the filters excluded everything — not that the pathogen is absent.
      </span>
    </div>
  {/if}

  <ResultContext ctx={data.context} />
</div>
