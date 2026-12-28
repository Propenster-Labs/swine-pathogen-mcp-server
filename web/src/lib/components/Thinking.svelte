<script lang="ts">
  let { text, streaming, seconds }: {
    text: string;
    streaming: boolean;
    seconds: number | null;
  } = $props();

  let open = $state(true);
  $effect(() => { if (!streaming) open = false; });
</script>

<details class="thinking" bind:open>
  <summary class="thinking-head">
    <svg class="icon-sm chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <path d="m9 18 6-6-6-6"></path>
    </svg>
    {#if streaming}
      <span class="spinner"></span><span class="live-label">Thinking</span>
    {:else}
      <span>Thought for {seconds ?? 0}s</span>
    {/if}
  </summary>
  <div class="thinking-body">{text}</div>
</details>
