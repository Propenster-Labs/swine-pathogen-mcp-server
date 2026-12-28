<script lang="ts" module>
  import type { Detected } from '$lib/files';

  export type Attachment = {
    name: string;
    bytes: number;
    detected: Detected;
    content: string;
  };
</script>

<script lang="ts">
  import { detect, isBinaryKind } from '$lib/files';
  import ModelPicker from './ModelPicker.svelte';
  import { loadModel, saveModel } from '$lib/models';

  let { onsubmit, onstop, busy, installedModels = [], defaultModel = null }: {
    onsubmit: (q: string, files: Attachment[], model: string) => void;
    onstop?: () => void;
    busy: boolean;
    installedModels?: string[];
    defaultModel?: string | null;
  } = $props();

  let draft = $state('');
  let files = $state<Attachment[]>([]);
  let dragging = $state(false);
  let model = $state(loadModel(installedModels, defaultModel));
  let box: HTMLTextAreaElement;

  $effect(() => saveModel(model));

  const canSend = $derived(!busy && (draft.trim().length > 0 || files.length > 0));

  function grow() {
    if (!box) return;
    box.style.height = 'auto';
    box.style.height = Math.min(box.scrollHeight, 180) + 'px';
  }

  function submit() {
    if (!canSend) return;
    onsubmit(draft.trim(), files, model);
    draft = ''; files = [];
    queueMicrotask(grow);
  }

  function onKey(e: KeyboardEvent) {
    if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); submit(); }
  }

  const MAX_BYTES = 64 * 1024 * 1024;

  async function take(list: FileList | null) {
    for (const f of Array.from(list ?? [])) {
      if (f.size > MAX_BYTES) {
        files = [...files, {
          name: f.name, bytes: f.size, content: '',
          detected: {
            kind: 'unknown',
            detail: `${(f.size / 1048576).toFixed(0)} MB`,
            handledBy: [],
            warning: `Over the ${MAX_BYTES / 1048576} MB limit. Split it, or point the ingest job at it instead.`
          }
        }];
        continue;
      }

      const head = await f.slice(0, 65_536).text().catch(() => '');
      const detected = detect(f.name, head, f.size);

      const content = isBinaryKind(detected.kind) && detected.kind !== 'document'
        ? await asDataUrl(f)
        : await f.text().catch(() => head);

      files = [...files, { name: f.name, bytes: f.size, detected, content }];
    }
  }

  function asDataUrl(f: File): Promise<string> {
    return new Promise((res) => {
      const r = new FileReader();
      r.onload = () => res(String(r.result));
      r.onerror = () => res('');
      r.readAsDataURL(f);
    });
  }

  function pick() {
    const i = document.createElement('input');
    i.type = 'file';
    i.multiple = true;
    i.onchange = () => take(i.files);
    i.click();
  }

  function onPaste(e: ClipboardEvent) {
    const t = e.clipboardData?.getData('text') ?? '';
    if (t.length < 4000) return;
    e.preventDefault();
    const d = detect('pasted.txt', t.slice(0, 65_536), t.length);
    if (d.kind === 'unknown') { draft += t; grow(); return; }
    files = [...files, { name: `pasted ${d.kind}`, bytes: t.length, detected: d, content: t }];
  }
</script>

<div class="composer-wrap">
  <div class="composer">
    <div
      class="dropzone"
      class:over={dragging}
      role="group"
      ondragenter={(e) => { e.preventDefault(); dragging = true; }}
      ondragover={(e) => e.preventDefault()}
      ondragleave={() => (dragging = false)}
      ondrop={(e) => { e.preventDefault(); dragging = false; take(e.dataTransfer?.files ?? null); }}
    >
      <div class="composer-box">
        {#if files.length}
          <div class="attachments">
            {#each files as f, i}
              <span class="attachment" class:warn={!!f.detected.warning}>
                <svg class="icon-sm" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z"></path><polyline points="14 2 14 8 20 8"></polyline>
                </svg>
                <span class="att-name">{f.name}</span>
                <span class="meta">{f.detected.detail}</span>
                <button
                  type="button"
                  onclick={() => (files = files.filter((_, j) => j !== i))}
                  aria-label="Remove {f.name}"
                >
                  <svg class="icon-sm" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <path d="M18 6 6 18"></path><path d="m6 6 12 12"></path>
                  </svg>
                </button>
              </span>
            {/each}
          </div>
          {#each files.filter((f) => f.detected.warning) as f}
            <div class="att-warning">{f.detected.warning}</div>
          {/each}
        {/if}

        <textarea
          bind:this={box}
          bind:value={draft}
          oninput={grow}
          onkeydown={onKey}
          onpaste={onPaste}
          rows="1"
          aria-label="Ask a question"
          placeholder="Ask about lineages, trends, or attach FASTA, trees, or tables…"
        ></textarea>

        <div class="composer-row">
          <button type="button" class="attach-btn" onclick={pick} title="Attach FASTA, Newick, or table">
            <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="m21.44 11.05-9.19 9.19a6 6 0 0 1-8.49-8.49l8.57-8.57A4 4 0 1 1 18 8.84l-8.59 8.57a2 2 0 0 1-2.83-2.83l8.49-8.48"></path>
            </svg>
            <span class="attach-label">Attach</span>
          </button>

          <ModelPicker bind:value={model} installed={installedModels} />

          <span class="composer-hint">Enter to send</span>

          {#if busy && onstop}
            <button type="button" class="send-btn" onclick={onstop} aria-label="Stop" title="Stop this turn">
              <svg class="icon-sm" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                <rect x="6" y="6" width="12" height="12" rx="1"></rect>
              </svg>
            </button>
          {:else}
            <button type="button" class="send-btn" onclick={submit} disabled={!canSend} aria-label="Send">
              <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M12 19V5"></path><path d="m5 12 7-7 7 7"></path>
              </svg>
            </button>
          {/if}
        </div>
      </div>
    </div>
  </div>
</div>
