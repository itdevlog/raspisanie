<script lang="ts">
  // Day/week/month period switch: Сегодня / Завтра / Неделя / Месяц.
  export type Period = 'today' | 'tomorrow' | 'week' | 'month';

  interface Props {
    /** Active tab, or `null` when no day tab applies (e.g. a non-baseline day). */
    value: Period | null;
    onChange: (period: Period) => void;
  }
  let { value, onChange }: Props = $props();

  const options: { id: Period; label: string }[] = [
    { id: 'today', label: 'Сегодня' },
    { id: 'tomorrow', label: 'Завтра' },
    { id: 'week', label: 'Неделя' },
    { id: 'month', label: 'Месяц' },
  ];
</script>

<div class="periods" role="tablist" aria-label="Период">
  {#each options as option (option.id)}
    <button
      type="button"
      role="tab"
      aria-selected={value === option.id}
      class="period"
      class:is-active={value === option.id}
      onclick={() => onChange(option.id)}
    >
      {option.label}
    </button>
  {/each}
</div>

<style>
  .periods {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 3px;
    margin-bottom: 14px;
    padding: 4px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface-2);
  }

  .period {
    min-width: 0;
    min-height: 40px;
    padding: 7px 4px;
    border: 0;
    border-radius: 10px;
    background: transparent;
    color: var(--color-muted);
    font-size: var(--text-sm);
    font-weight: 650;
    white-space: nowrap;
    transition: background-color 0.15s ease, color 0.15s ease,
      box-shadow 0.15s ease;
  }

  .period:hover {
    color: var(--color-text);
  }

  .period.is-active {
    background: var(--color-surface);
    color: var(--color-text);
    box-shadow: var(--shadow-xs);
  }

  .period[aria-selected='true'] {
    color: var(--color-text);
  }
</style>
