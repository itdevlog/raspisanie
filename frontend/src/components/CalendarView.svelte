<script lang="ts">
  // Month grid for a class/teacher/room.
  //
  // Pure presentation: the parent owns the month cursor and the data; this
  // component renders the grid and raises `onSelectDay`/`onPrevMonth`/
  // `onNextMonth`. Dates come from the server payload (`DD.MM.YYYY`).
  import type { CalendarResponse } from '../lib/api/types';
  import { calendarDayAriaLabel, dayNumber, monthGrid, monthLabel } from '../lib/calendar';
  import { swipe } from '../lib/swipe';
  import Icon from './Icon.svelte';

  interface Props {
    month: CalendarResponse;
    year: number;
    /** 1-based month. */
    monthNumber: number;
    /** Server today `DD.MM.YYYY`, highlighted in the grid. */
    today?: string | null;
    onSelectDay: (date: string) => void;
    onPrevMonth: () => void;
    onNextMonth: () => void;
  }
  let {
    month,
    year,
    monthNumber,
    today = null,
    onSelectDay,
    onPrevMonth,
    onNextMonth,
  }: Props = $props();

  const weekdays = ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс'];
  const cells = $derived(monthGrid(month.days, year, monthNumber));
  const label = $derived(monthLabel(year, monthNumber));
</script>

<section class="calendar" aria-label={label}>
  <header class="nav">
    <button type="button" class="nav-btn" aria-label="Предыдущий месяц" onclick={onPrevMonth}>
      <Icon name="chevron-left" size={18} />
    </button>
    <h3>{label}</h3>
    <button type="button" class="nav-btn" aria-label="Следующий месяц" onclick={onNextMonth}>
      <Icon name="chevron-right" size={18} />
    </button>
  </header>

  <div class="weekdays" aria-hidden="true">
    {#each weekdays as weekday (weekday)}
      <span>{weekday}</span>
    {/each}
  </div>

  <div class="grid" use:swipe={{ onLeft: onNextMonth, onRight: onPrevMonth }}>
    {#each cells as cell, index (cell ? cell.date : `pad-${index}`)}
      {#if cell}
        <button
          type="button"
          class="cell"
          class:weekend={cell.weekend}
          class:vacation={cell.vacation}
          class:no-period={cell.no_period}
          class:exchange={cell.has_exchange}
          class:cancelled={cell.has_cancelled}
          class:has-lessons={cell.lesson_count > 0}
          class:saturday={index % 7 === 5}
          class:sunday={index % 7 === 6}
          class:today={today === cell.date}
          data-exchange={cell.has_exchange ? 'true' : undefined}
          data-cancelled={cell.has_cancelled ? 'true' : undefined}
          data-vacation={cell.vacation ? 'true' : undefined}
          aria-label={calendarDayAriaLabel(cell)}
          onclick={() => onSelectDay(cell.date)}
        >
          <span class="num">{dayNumber(cell.date)}</span>
          <span class="markers" aria-hidden="true">
            {#if cell.has_exchange}
              <span class="marker marker-exchange" title="Замена">З</span>
            {/if}
            {#if cell.has_cancelled}
              <span class="marker marker-cancelled" title="Отмена">О</span>
            {/if}
            {#if cell.vacation}
              <span class="marker marker-vacation" title="Каникулы">К</span>
            {/if}
          </span>
          {#if cell.lesson_count > 0}
            <span class="count" aria-hidden="true">
              <span class="count-dot"></span>
              {cell.lesson_count}
            </span>
          {/if}
        </button>
      {:else}
        <span class="cell pad" aria-hidden="true"></span>
      {/if}
    {/each}
  </div>
</section>

<style>
  .calendar {
    padding: var(--space-3);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    background: var(--color-surface);
  }

  .nav {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-2);
    margin-bottom: var(--space-3);
  }

  .nav h3 {
    margin: 0;
    font-size: var(--text-base);
    font-weight: 650;
    color: var(--color-text);
  }

  .nav-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 2.5rem;
    height: 2.5rem;
    padding: 0;
    border: 1px solid var(--color-border);
    border-radius: 50%;
    background: var(--color-surface);
    color: var(--color-text);
    cursor: pointer;
    transition:
      background 0.15s ease,
      border-color 0.15s ease;
  }

  .nav-btn:hover {
    border-color: var(--color-border-strong);
    background: var(--color-surface-2);
  }

  .weekdays,
  .grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
  }

  .weekdays {
    margin-bottom: var(--space-1);
  }

  .weekdays span {
    padding: var(--space-1) 0;
    text-align: center;
    font-size: var(--text-xs);
    font-weight: 600;
    color: var(--color-subtle);
  }

  .grid {
    gap: 2px;
  }

  .cell {
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    gap: 2px;
    min-height: 3.25rem;
    padding: var(--space-1) 2px;
    border: none;
    border-radius: var(--radius-sm);
    background: transparent;
    color: var(--color-text);
    cursor: pointer;
    font-size: var(--text-sm);
    transition: background 0.15s ease;
  }

  .cell:hover:not(.pad) {
    background: var(--color-surface-2);
  }

  .cell .num {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 1.75rem;
    height: 1.75rem;
    border-radius: 50%;
    font-size: var(--text-sm);
    font-weight: 550;
    font-variant-numeric: tabular-nums;
  }

  .cell.pad {
    cursor: default;
  }

  .cell.has-lessons .num {
    font-weight: 650;
    color: var(--color-text);
  }

  .cell.weekend,
  .cell.no-period {
    color: var(--color-subtle);
  }

  .cell.weekend .num,
  .cell.no-period .num {
    color: var(--color-subtle);
  }

  .cell.vacation {
    background: var(--color-vacation-soft);
  }

  .cell.saturday .num {
    color: var(--color-exchange);
  }

  .cell.sunday .num {
    color: var(--color-cancel);
  }

  .cell.today {
    background: var(--color-accent-soft);
  }

  .cell.today .num {
    background: var(--color-accent);
    color: var(--color-accent-contrast);
  }

  .markers {
    display: flex;
    gap: 2px;
    min-height: 0.7rem;
  }

  .marker {
    font-size: 9px;
    font-weight: 700;
    line-height: 1;
  }

  .marker-exchange {
    color: var(--color-exchange);
  }

  .marker-cancelled {
    color: var(--color-cancel);
  }

  .marker-vacation {
    color: var(--color-vacation);
  }

  .count {
    display: inline-flex;
    align-items: center;
    gap: 3px;
    font-size: 10px;
    font-weight: 600;
    color: var(--color-subtle);
    line-height: 1;
  }

  .count-dot {
    width: 3px;
    height: 3px;
    border-radius: 50%;
    background: currentColor;
  }

  @media (max-width: 380px) {
    .calendar {
      padding: var(--space-2);
    }

    .cell {
      min-height: 2.9rem;
    }

    .cell .num {
      width: 1.55rem;
      height: 1.55rem;
    }
  }
</style>
