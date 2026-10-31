<script lang="ts">
  // «Таблица» layout — dense, aligned columns. A merged number/time cell is
  // shared by a multi-item lesson via `rowspan`.
  import type { Lesson, LessonItem, ScheduleKind } from '../../lib/api/types';
  import { isCancelled, isExchange, itemSubjectLabel, lessonTime } from '../../lib/schedule-view';
  import ExchangeBadge from '../ExchangeBadge.svelte';

  interface Props {
    lessons: Lesson[];
    kind: ScheduleKind;
    showLessonTime?: boolean;
    /** Lesson number to highlight as the current/next one, or null. */
    heroNum?: number | null;
    /** Whether the highlighted lesson is in progress (else upcoming). */
    heroIsCurrent?: boolean;
  }
  let {
    lessons,
    kind,
    showLessonTime = true,
    heroNum = null,
    heroIsCurrent = false,
  }: Props = $props();

  const EMPTY_ITEM: LessonItem = {
    subject: null,
    teacher: null,
    room: null,
    class_name: null,
    groups: null,
    is_method_hour: false,
  };

  function effectiveItems(lesson: Lesson): LessonItem[] {
    return lesson.items.length > 0 ? lesson.items : [EMPTY_ITEM];
  }

  const showTeacher = $derived(kind !== 'teacher');
  const showRoom = $derived(kind !== 'room');
</script>

<div class="table-shell">
  <table class="grid">
    <thead>
      <tr>
        <th scope="col">{showLessonTime ? '№ Время' : '№'}</th>
        <th scope="col">Предмет</th>
        {#if showRoom}
          <th scope="col">Кабинет</th>
        {/if}
      </tr>
    </thead>
    <tbody>
      {#each lessons as lesson (lesson.num)}
        {@const items = effectiveItems(lesson)}
        {#each items as item, i (i)}
          <tr
            class:cancelled={isCancelled(lesson)}
            class:exchange={isExchange(lesson) && !isCancelled(lesson)}
            class:is-now={lesson.num === heroNum}
          >
            {#if i === 0}
              <td class="num-time" rowspan={items.length}>
                <span class="num">{lesson.num}</span>
                {#if showLessonTime}
                  <span class="clock">{lessonTime(lesson)}</span>
                {/if}
              </td>
            {/if}
            <td class="subject-cell">
              {#if i === 0 && lesson.num === heroNum}
                <span class="now-eyebrow">{heroIsCurrent ? 'Сейчас' : 'Далее'}</span>
              {/if}
              <span class="subject-line">
                <span class="subject" class:method={item.is_method_hour}
                  >{itemSubjectLabel(item)}</span
                >
                {#if item.groups}
                  <span class="group">{item.groups}</span>
                {/if}
              </span>
              {#if showTeacher && item.teacher}
                <span class="teacher">{item.teacher}</span>
              {/if}
              {#if i === 0}
                <ExchangeBadge {lesson} />
              {/if}
            </td>
            {#if showRoom}
              <td class="room-cell">
                {#if item.room}
                  <span class="chip">{item.room}</span>
                {:else}
                  <span class="dash">—</span>
                {/if}
              </td>
            {/if}
          </tr>
        {/each}
      {/each}
    </tbody>
  </table>
</div>

<style>
  .table-shell {
    overflow-x: auto;
    overflow-y: hidden;
    -webkit-overflow-scrolling: touch;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    background: var(--color-surface);
  }

  .grid {
    width: 100%;
    border-collapse: collapse;
    font-size: var(--text-sm);
  }

  .grid th,
  .grid td {
    text-align: left;
    padding: var(--space-3);
    border-bottom: 1px solid var(--color-border);
    vertical-align: top;
  }

  .grid tbody tr:last-child td {
    border-bottom: none;
  }

  .grid thead th {
    padding-top: var(--space-3);
    padding-bottom: var(--space-2);
    background: var(--color-surface-2);
    font-size: var(--text-xs);
    font-weight: 650;
    color: var(--color-muted);
  }

  .grid .num-time {
    width: 5rem;
    white-space: nowrap;
    font-variant-numeric: tabular-nums;
  }

  .grid .num-time .num {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 1.75rem;
    height: 1.75rem;
    border-radius: 50%;
    background: var(--color-surface-2);
    font-size: var(--text-xs);
    font-weight: 700;
    color: var(--color-muted);
  }

  .grid .num-time .clock {
    display: block;
    margin-top: var(--space-1);
    font-size: var(--text-xs);
    color: var(--color-muted);
    white-space: nowrap;
  }

  .grid tr.is-now td {
    background: var(--color-accent-soft);
  }

  .grid tr.is-now .num-time .num {
    background: var(--color-accent);
    color: var(--color-accent-contrast);
  }

  .now-eyebrow {
    display: block;
    margin-bottom: 2px;
    font-size: var(--text-xs);
    font-weight: 700;
    color: var(--color-accent);
  }

  .grid .subject-cell {
    min-width: 8rem;
  }

  .subject-line {
    display: block;
  }

  .subject {
    font-weight: 650;
    line-height: 1.3;
    color: var(--color-text);
  }

  .subject.method {
    font-style: italic;
  }

  .group {
    margin-left: var(--space-2);
    font-size: var(--text-xs);
    font-weight: 700;
    color: var(--color-accent);
  }

  .teacher {
    display: block;
    margin-top: 2px;
    font-size: var(--text-xs);
    color: var(--color-muted);
  }

  .chip {
    display: inline-flex;
    align-items: center;
    padding: 1px var(--space-2);
    border-radius: var(--radius-pill);
    background: var(--color-surface-2);
    font-size: var(--text-xs);
    font-weight: 600;
    color: var(--color-muted);
    white-space: nowrap;
  }

  .dash {
    color: var(--color-subtle);
  }

  .grid :global(.badge) {
    margin-top: var(--space-1);
    white-space: nowrap;
  }

  .cancelled .subject {
    color: var(--color-cancel);
    text-decoration: line-through;
  }

  .exchange .subject {
    color: var(--color-exchange);
  }

  @media (max-width: 420px) {
    .grid th,
    .grid td {
      padding: var(--space-2);
    }

    .grid .num-time {
      width: 3.5rem;
    }
  }
</style>
