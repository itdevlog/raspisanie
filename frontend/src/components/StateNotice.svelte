<script lang="ts">
  // Generic inline notice for empty / holiday / weekend / error states.
  interface Props {
    /** Visual tone; `error` is red, `muted` is subdued. */
    tone?: 'info' | 'muted' | 'error';
    /** Short heading, e.g. «Каникулы». */
    title: string;
    /** Optional explanatory line. */
    detail?: string;
  }
  let { tone = 'info', title, detail }: Props = $props();
</script>

<p class="notice {tone}" role="status">
  <span class="notice-dot" aria-hidden="true"></span>
  <span class="notice-copy">
    <strong>{title}</strong>
    {#if detail}
      <span class="detail">{detail}</span>
    {/if}
  </span>
</p>

<style>
  .notice {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    margin: 14px 0;
    padding: 16px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface);
    color: var(--color-muted);
    text-align: left;
  }

  .notice-dot {
    width: 8px;
    height: 8px;
    flex: none;
    margin-top: 6px;
    border-radius: 50%;
    background: var(--color-accent);
  }

  .notice-copy {
    min-width: 0;
  }

  .notice strong {
    display: block;
    color: var(--color-text);
    font-size: var(--text-sm);
    font-weight: 700;
  }

  .muted {
    background: var(--color-surface-2);
  }

  .muted .notice-dot {
    background: var(--color-subtle);
  }

  .error {
    border-color: color-mix(in srgb, var(--color-cancel) 25%, var(--color-border));
    background: var(--color-cancel-soft);
    color: var(--color-cancel);
  }

  .error .notice-dot {
    background: var(--color-cancel);
  }

  .error strong {
    color: var(--color-cancel);
  }

  .detail {
    display: block;
    margin-top: 2px;
    font-size: var(--text-xs);
    opacity: 0.9;
  }
</style>
