<script lang="ts">
  // Free-rooms view: pick a lesson inline and show free rooms for a date.
  import { LESSONS_PER_DAY, lessonNumbers } from '../lib/schedule-view';
  import StateNotice from './StateNotice.svelte';
  import Icon from './Icon.svelte';

  interface Props {
    /** Date the free-rooms answer is for, as `DD.MM.YYYY` (server today). */
    date: string | null;
    /** Currently selected lesson number (1..12). */
    lesson: number;
    /** Free room names, or `[]` when none are free / not loaded yet. */
    rooms: string[];
    /** Discriminated load state of the free-rooms request. */
    status: 'idle' | 'loading' | 'ready' | 'error';
    /** Human-readable error message when `status === 'error'`. */
    error?: string | null;
    /** Raised when the user picks another lesson. */
    onLessonChange: (lesson: number) => void;
  }
  let { date, lesson, rooms, status, error = null, onLessonChange }: Props = $props();

  const lessons = lessonNumbers(LESSONS_PER_DAY);

  function selectLesson(event: Event) {
    const value = Number((event.currentTarget as HTMLSelectElement).value);
    if (Number.isInteger(value) && value >= 1 && value <= LESSONS_PER_DAY) {
      onLessonChange(value);
    }
  }
</script>

<section class="free-rooms">
  <div class="head">
    <span class="head-icon" aria-hidden="true"><Icon name="door" size={20} /></span>
    <h3>Свободные кабинеты</h3>
  </div>

  <div class="controls">
    <label class="field">
      <span>Урок</span>
      <select value={String(lesson)} onchange={selectLesson}>
        {#each lessons as n (n)}
          <option value={String(n)}>{n}</option>
        {/each}
      </select>
    </label>
    {#if date}
      <p class="date">{date}</p>
    {/if}
  </div>

  {#if status === 'loading' || status === 'idle'}
    <div class="loading" role="status">
      <span class="spinner" aria-hidden="true"></span>
      Загрузка…
    </div>
  {:else if status === 'error'}
    <StateNotice
      tone="error"
      title="Ошибка загрузки"
      detail={error ?? 'Не удалось загрузить свободные кабинеты'}
    />
  {:else if rooms.length === 0}
    <StateNotice tone="muted" title="Все кабинеты заняты" detail="Свободных кабинетов нет." />
  {:else}
    <ul class="rooms">
      {#each rooms as room (room)}
        <li>{room}</li>
      {/each}
    </ul>
  {/if}
</section>

<style>
  .head {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 14px;
  }

  .head-icon {
    display: grid;
    place-items: center;
    width: 38px;
    height: 38px;
    border-radius: 12px;
    background: var(--color-free-soft);
    color: var(--color-free);
  }

  h3 {
    margin: 0;
    font-size: var(--text-lg);
    font-weight: 750;
  }

  .controls {
    display: flex;
    align-items: flex-end;
    gap: 12px;
    margin-bottom: 14px;
    padding: 12px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface);
  }

  .field {
    display: flex;
    flex-direction: column;
    gap: 5px;
    color: var(--color-muted);
    font-size: var(--text-xs);
    font-weight: 650;
  }

  select {
    min-height: 44px;
    min-width: 96px;
    padding: 8px 34px 8px 12px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-sm);
    background: var(--color-surface);
    color: var(--color-text);
    font-size: var(--text-sm);
    font-weight: 600;
  }

  .date {
    margin: 0 0 5px auto;
    color: var(--color-muted);
    font-size: var(--text-xs);
  }

  .rooms {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 12px;
  }

  .rooms li {
    min-width: 58px;
    padding: 11px 14px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-sm);
    background: var(--color-surface);
    color: var(--color-text);
    font-size: var(--text-sm);
    font-weight: 700;
    text-align: center;
    box-shadow: var(--shadow-xs);
  }

  .loading {
    display: flex;
    align-items: center;
    gap: 9px;
    padding: 18px 4px;
    color: var(--color-muted);
    font-size: var(--text-sm);
  }

  .spinner {
    width: 16px;
    height: 16px;
    border: 2px solid var(--color-track);
    border-top-color: var(--color-accent);
    border-radius: 50%;
    animation: spin 0.7s linear infinite;
  }

  @keyframes spin {
    to {
      transform: rotate(360deg);
    }
  }

  [role='status'] {
    color: var(--color-muted);
  }
</style>
