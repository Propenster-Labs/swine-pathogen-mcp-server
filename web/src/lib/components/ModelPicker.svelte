<script lang="ts">
  import { catalogue, type ModelOption } from '$lib/models';

  let { value = $bindable(), installed = [] }: {
    value: string;
    installed?: string[];
  } = $props();

  let open = $state(false);
  const options = $derived(catalogue(installed));
  const current = $derived(options.find((m) => m.id === value));

  function choose(m: ModelOption) {
    value = m.id;
    open = false;
  }
</script>

<svelte:window
  onclick={(e) => {
    if (open && !(e.target as HTMLElement).closest('.model-picker')) open = false;
  }}
  onkeydown={(e) => {
    if (open && e.key === 'Escape') open = false;
  }}
/>

<div class="model-picker">
  <button
    type="button"
    class="model-btn"
    aria-haspopup="listbox"
    aria-expanded={open}
    aria-label="Select model"
    onclick={(e) => { e.stopPropagation(); open = !open; }}
  >
    <span class="model-dot"></span>
    <span class="model-btn-label">{current?.label ?? (value || 'No model')}</span>
    <svg class="icon-sm" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" style="transform: rotate({open ? '180deg' : '0deg'}); transition: transform 150ms ease; color: var(--ink-3)">
      <path d="m6 9 6 6 6-6"></path>
    </svg>
  </button>

  {#if open}
    <div class="model-menu" role="listbox" aria-label="Available models">
      <div class="model-group">Available Models</div>
      {#if options.length === 0}
        <div class="model-opt-note" style="padding:8px">
          No chat models reported. Configure Gemini or run <code class="mono">ollama pull qwen2.5:1.5b</code>.
        </div>
      {/if}
      {#each options as m}
        <button
          type="button"
          class="model-opt"
          role="option"
          aria-selected={m.id === value}
          onclick={() => choose(m)}
        >
          <div class="model-opt-top">
            <span class="model-opt-name">{m.label}</span>
            {#if m.speed === 'fast'}<span class="badge-tag accent">fast on CPU</span>
            {:else if m.speed === 'slow'}<span class="badge-tag low">slow on CPU</span>{/if}
            <span class="model-opt-size">{m.id}</span>
          </div>
          {#if m.note}<div class="model-opt-note">{m.note}</div>{/if}
        </button>
      {/each}
    </div>
  {/if}
</div>
