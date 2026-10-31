<script lang="ts">
  // Presentational favorite toggle; the parent owns the favorites store.
  import Icon from './Icon.svelte';

  interface Props {
    /** Whether the entity is currently saved. */
    active: boolean;
    /** Flip the saved state. */
    onToggle: () => void;
    /** Entity name for the accessible label, e.g. «5А». */
    label?: string;
  }
  let { active, onToggle, label }: Props = $props();

  const action = $derived(active ? 'Убрать из избранного' : 'В избранное');
  const ariaLabel = $derived(label ? `${action}: ${label}` : action);
</script>

<button
  type="button"
  class="favorite"
  class:active
  aria-pressed={active}
  aria-label={ariaLabel}
  onclick={onToggle}
>
  <span class="star" aria-hidden="true"><Icon name="star" size={18} filled={active} /></span>
  <span>{active ? 'В избранном' : 'В избранное'}</span>
</button>

<style>
  .favorite {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 7px;
    min-height: 44px;
    padding: 9px 14px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-sm);
    background: var(--color-surface);
    color: var(--color-text);
    font-size: var(--text-sm);
    font-weight: 650;
    transition: border-color 0.15s ease, background-color 0.15s ease,
      color 0.15s ease;
  }

  .favorite:hover {
    border-color: var(--color-border-strong);
    background: var(--color-surface-2);
  }

  .favorite.active {
    border-color: transparent;
    background: #fff5dc;
    color: #9a6700;
  }

  :global([data-theme='dark']) .favorite.active,
  :global([data-skin='dark']) .favorite.active,
  :global([data-skin='youth']) .favorite.active {
    background: #3a3118;
    color: #f8c95b;
  }

  .star {
    display: inline-flex;
  }
</style>
