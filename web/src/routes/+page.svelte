<script lang="ts">
  import Thinking from '$lib/components/Thinking.svelte';
  import ToolTrace from '$lib/components/ToolTrace.svelte';
  import AggregateTable from '$lib/components/AggregateTable.svelte';
  import ResultContext from '$lib/components/ResultContext.svelte';
  import Composer, { type Attachment } from '$lib/components/Composer.svelte';
  import type { StreamEvent, AggregateResponse, SearchResponse, TreeResult, ClassifyResponse } from '$lib/types';

  let { data } = $props();

  type Turn = {
    question: string;
    files: Attachment[];
    thinking: string;
    thinkingDone: boolean;
    thinkingSeconds: number | null;
    status: string | null;
    events: StreamEvent[];
    answer: string;
    results: { kind: string; payload: unknown }[];
    error: string | null;
  };

  let turns = $state<Turn[]>([]);
  let busy = $state(false);
  let controller: AbortController | null = null;
  let scroller: HTMLDivElement;
  let sticky = true;

  const SUGGESTIONS = [
    'Which PRRSV-2 sublineages gained ground in Iowa this year?',
    'Build an ML tree of L1C.5 from Iowa, 2026',
    'What changed in Minnesota since last quarter?'
  ];

  function onScroll() {
    sticky = scroller.scrollHeight - scroller.scrollTop - scroller.clientHeight < 120;
  }
  function stick() {
    if (sticky) queueMicrotask(() => (scroller.scrollTop = scroller.scrollHeight));
  }

  function stop() {
    controller?.abort();
  }

  function downloadText(filename: string, text: string) {
    const blob = new Blob([text], { type: 'text/plain;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = filename;
    a.click();
    URL.revokeObjectURL(url);
  }

  async function ask(question: string, files: Attachment[], model = data.models?.default ?? 'qwen3:4b') {
    if (busy) return;
    busy = true;

    const idx = turns.length;
    turns.push({
      question, files,
      thinking: '', thinkingDone: false, thinkingSeconds: null,
      status: null,
      events: [], answer: '', results: [], error: null
    });
    stick();

    const startedAt = performance.now();
    controller = new AbortController();

    try {
      const res = await fetch('/api/ask', {
        method: 'POST',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify({
          question,
          model,
          sequences: files
            .filter((f) => f.detected.kind === 'fasta' || f.detected.kind === 'alignment')
            .map((f) => ({ name: f.name, fasta: f.content }))
        }),
        signal: controller.signal
      });
      if (!res.ok || !res.body) {
        const detail = await res.text().catch(() => '');
        throw new Error(`server returned ${res.status}${detail ? `: ${detail}` : ''}`);
      }

      const reader = res.body.pipeThrough(new TextDecoderStream()).getReader();
      let buf = '';
      for (;;) {
        const { value, done } = await reader.read();
        if (done) break;
        buf += value;
        let i: number;
        while ((i = buf.indexOf('\n\n')) !== -1) {
          const frame = buf.slice(0, i);
          buf = buf.slice(i + 2);
          const line = frame.split('\n').find((l) => l.startsWith('data:'));
          if (!line) continue;
          apply(turns[idx], JSON.parse(line.slice(5).trim()) as StreamEvent, startedAt);
          stick();
        }
      }
    } catch (e) {
      if ((e as Error).name !== 'AbortError') turns[idx].error = (e as Error).message;
    } finally {
      turns[idx].thinkingDone = true;
      busy = false;
      controller = null;
    }
  }

  function apply(turn: Turn, ev: StreamEvent, startedAt: number) {
    turn.events.push(ev);
    switch (ev.type) {
      case 'status':
        turn.status = ev.text;
        break;
      case 'thinking':
        turn.thinking += ev.text;
        break;
      case 'token':
        if (!turn.thinkingDone) {
          turn.thinkingDone = true;
          turn.thinkingSeconds = Math.round((performance.now() - startedAt) / 1000);
        }
        turn.answer += ev.text;
        break;
      case 'result':
        turn.results.push({ kind: ev.kind, payload: ev.payload });
        break;
      case 'error':
        turn.error = ev.message;
        break;
    }
  }
</script>

<div class="transcript" bind:this={scroller} onscroll={onScroll}>
  <div class="thread">
    {#if turns.length === 0}
      <div class="empty">
        <div class="empty-kicker">Model Context Protocol · Genomic Surveillance Workbench</div>
        <h1>Ask about 24+ years of swine pathogen sequence data</h1>
        <p>
          Trends, sublineage counts, and 95% Wilson confidence intervals run against the local
          DuckDB corpus. MAFFT alignments, FastTree / IQ-TREE 2 phylogenies, and Nextclade /
          octoFLU classifications execute on demand. Attach FASTA, Newick, or tabular files below.
        </p>
        <div class="suggestions-label">Example Queries</div>
        <div class="suggestions">
          {#each SUGGESTIONS as s}
            <button type="button" class="suggestion" onclick={() => ask(s, [])}>
              <span>{s}</span>
              <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M5 12h14"></path><path d="m12 5 7 7-7 7"></path>
              </svg>
            </button>
          {/each}
        </div>
      </div>
    {/if}

    {#each turns as turn}
      <div class="turn-q">
        <div class="avatar">You</div>
        <div style="min-width:0">
          <div class="text">{turn.question}</div>
          {#if turn.files.length}
            <div class="attachments" style="margin-top:8px">
              {#each turn.files as f}
                <span class="attachment">
                  <svg class="icon-sm" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z"></path><polyline points="14 2 14 8 20 8"></polyline>
                  </svg>
                  <span class="att-name">{f.name}</span>
                  {#if f.detected.detail}<span class="meta">{f.detected.detail}</span>{/if}
                </span>
              {/each}
            </div>
          {/if}
        </div>
      </div>

      <div class="turn-a">
        {#if turn.events.length === 0 && !turn.answer && !turn.error}
          <div class="trace-step" style="margin-bottom:12px">
            <span class="spinner"></span>
            <span class="live-label">Waiting for the model…</span>
            <span style="color:var(--ink-4)">first token can take 30s+ on a small CPU model</span>
          </div>
        {/if}

        {#if turn.thinking}
          <Thinking
            text={turn.thinking}
            streaming={!turn.thinkingDone}
            seconds={turn.thinkingSeconds}
          />
        {/if}

        <ToolTrace events={turn.events} />

        {#if turn.answer}<div class="answer">{turn.answer}</div>{/if}

        {#each turn.results as r}
          {#if r.kind === 'aggregate'}
            <div style="margin-top:16px">
              <AggregateTable
                data={r.payload as AggregateResponse}
                dimensions={['group']}
                title="Result"
              />
            </div>
          {:else if r.kind === 'search'}
            {@const sr = r.payload as SearchResponse}
            <div class="card" style="margin-top:16px">
              <div class="card-head">
                <h2 class="card-title">Matching records ({sr.records.length}{sr.truncated ? '+' : ''})</h2>
              </div>
              <div class="table-scroll">
                <table class="data">
                  <thead>
                    <tr><th>Accession</th><th>Strain</th><th>Collected</th><th>State</th><th>Host</th><th>Lineage</th><th class="num">Len</th></tr>
                  </thead>
                  <tbody>
                    {#each sr.records as rec}
                      <tr>
                        <td class="mono">{rec.accession}</td>
                        <td>{rec.strain_name ?? '—'}</td>
                        <td class="mono">{rec.collected ?? '—'}</td>
                        <td>{rec.state ?? rec.country ?? '—'}</td>
                        <td>{rec.host ?? '—'}</td>
                        <td class="mono">{rec.lineage ?? 'unclassified'}</td>
                        <td class="num">{rec.length}</td>
                      </tr>
                    {/each}
                  </tbody>
                </table>
              </div>
              <ResultContext ctx={sr.context} />
            </div>
          {:else if r.kind === 'classify'}
            {@const cr = r.payload as ClassifyResponse}
            <div class="card" style="margin-top:16px">
              <div class="card-head">
                <h2 class="card-title">Classification ({cr.calls.length} sequences · {cr.scheme})</h2>
              </div>
              <div class="table-scroll">
                <table class="data">
                  <thead>
                    <tr><th>Sequence</th><th>Subtype / Clade</th><th class="num">Support</th><th>Method</th><th>Notes</th></tr>
                  </thead>
                  <tbody>
                    {#each cr.calls as c}
                      <tr>
                        <td class="mono">{c.id}</td>
                        <td class="mono">{c.label ?? 'unclassified'}</td>
                        <td class="num">{c.label ? `${(c.support * 100).toFixed(1)}%` : '—'}</td>
                        <td>{c.method}</td>
                        <td>{c.unclassified_reason ?? '—'}</td>
                      </tr>
                    {/each}
                  </tbody>
                </table>
              </div>
              {#if cr.warnings?.length}
                {#each cr.warnings as w}
                  <div class="callout warn" style="margin-top:10px">
                    <span class="ico">
                      <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                        <path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z"></path><path d="M12 9v4"></path><path d="M12 17h.01"></path>
                      </svg>
                    </span>
                    <span>{w}</span>
                  </div>
                {/each}
              {/if}
            </div>
          {:else if r.kind === 'tree'}
            {@const tr = r.payload as TreeResult}
            <div class="card" style="margin-top:16px">
              <div class="card-head">
                <h2 class="card-title">Phylogeny ({tr.method}, {tr.n_tips} tips · {(tr.duration_ms / 1000).toFixed(1)} s)</h2>
                <button type="button" class="btn" onclick={() => downloadText(`tree-${tr.n_tips}tips.nwk`, tr.newick)}>
                  <svg class="icon-sm" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" x2="12" y1="15" y2="3"></line>
                  </svg>
                  <span>Download .nwk</span>
                </button>
              </div>
              <pre class="newick-pre">{tr.newick}</pre>
              {#if tr.warnings?.length}
                {#each tr.warnings as w}
                  <div class="callout warn" style="margin-top:10px">
                    <span class="ico">
                      <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                        <path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z"></path><path d="M12 9v4"></path><path d="M12 17h.01"></path>
                      </svg>
                    </span>
                    <span>{w}</span>
                  </div>
                {/each}
              {/if}
              {#if tr.context}<ResultContext ctx={tr.context} />{/if}
            </div>
          {/if}
        {/each}

        {#if turn.error}
          <div class="callout warn" style="margin-top:12px">
            <span class="ico">
              <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z"></path><path d="M12 9v4"></path><path d="M12 17h.01"></path>
              </svg>
            </span>
            <span><b>That query did not complete.</b> {turn.error}</span>
          </div>
        {/if}
      </div>
    {/each}
  </div>
</div>

<Composer
  onsubmit={ask}
  onstop={stop}
  {busy}
  installedModels={data.models?.installed ?? []}
  defaultModel={data.models?.default ?? null}
/>
