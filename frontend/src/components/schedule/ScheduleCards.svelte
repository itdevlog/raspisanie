<script lang="ts">
  // «Карточки» layout — one card per lesson: a compact time rail plus a
  // strong subject, muted teacher and room chip.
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

  /** A lesson's items, or a single placeholder so free slots still render. */
  function effectiveItems(lesson: Lesson): LessonItem[] {
    return lesson.items.length > 0 ? lesson.items : [EMPTY_ITEM];
  }

  const showTeacher = $derived(kind !== 'teacher');
  const showRoom = $derived(kind !== 'room');
</script>

<ul class="cards">
  {#each lessons as lesson (lesson.num)}
    <li
      class="card"
      class:no-time={!showLessonTime}
      class:cancelled={isCancelled(lesson)}
      class:exchange={isExchange(lesson) && !isCancelled(lesson)}
      class:is-now={lesson.num === heroNum}
    >
      {#if lesson.num === heroNum}
        <span class="now-eyebrow">{heroIsCurrent ? 'Сейчас' : 'Далее'}</span>
      {/if}

      {#if showLessonTime}
        <div class="card-time">
          <span class="num">{lesson.num}</span>
          <span class="clock">{lessonTime(lesson)}</span>
        </div>
      {/if}

      <div class="card-body">
        {#each effectiveItems(lesson) as item, i (i)}
          <div class="card-item">
            <span class="subject" class:method={item.is_method_hour}>{itemSubjectLabel(item)}</span>
            <div class="meta">
              {#if item.groups}
                <span class="group">{item.groups}</span>
              {/if}
              {#if showTeacher && item.teacher}
                <span class="teacher">{item.teacher}</span>
              {/if}
              {#if showRoom && item.room}
                <span class="chip">{item.room}</span>
              {/if}
            </div>
          </div>
        {/each}
      </div>

      <ExchangeBadge {lesson} />
    </li>
  {/each}
</ul>

<style>
  .cards {
    list-style: none;
    margin: 0;
    padding: 0;
    display: grid;
    gap: var(--space-2);
  }

  .card {
    position: relative;
    display: grid;
    grid-template-columns: 5.25rem minmax(0, 1fr) auto;
    gap: var(--space-3);
    align-items: center;
    padding: var(--space-3) var(--space-4);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    background: var(--color-surface);
    transition:
      border-color 0.15s ease,
      background 0.15s ease,
      transform 0.15s ease;
  }

  .card:hover {
    border-color: var(--color-border-strong);
  }

  .card.no-time {
    grid-template-columns: minmax(0, 1fr) auto;
  }

  .card.is-now {
    border-color: color-mix(in srgb, var(--color-accent) 40%, var(--color-border));
    background: var(--color-accent-soft);
  }

  .now-eyebrow {
    grid-column: 1 / -1;
    justify-self: start;
    margin-bottom: calc(var(--space-1) * -1);
    font-size: var(--text-xs);
    font-weight: 700;
    letter-spacing: 0.02em;
    color: var(--color-accent);
  }

  .card-time {
    display: flex;
    flex-direction: column;
    gap: var(--space-1);
    align-items: flex-start;
  }

  .card-time .num {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 1.75rem;
    height: 1.75rem;
    border-radius: 50%;
    background: var(--color-surface-2);
    font-size: var(--text-xs);
    font-weight: 700;
    color: var(--color-muted);
    font-variant-numeric: tabular-nums;
  }

  .card.is-now .card-time .num {
    background: var(--color-accent);
    color: var(--color-accent-contrast);
  }

  .card-time .clock {
    font-size: var(--text-xs);
    font-weight: 600;
    color: var(--color-muted);
    white-space: nowrap;
    font-variant-numeric: tabular-nums;
  }

  .card-body {
    display: grid;
    gap: var(--space-3);
    min-width: 0;
  }

  .card-item {
    display: grid;
    gap: var(--space-1);
  }

  .subject {
    font-size: var(--text-base);
    font-weight: 650;
    line-height: 1.3;
    color: var(--color-text);
    overflow-wrap: anywhere;
  }

  .subject.method {
    font-style: italic;
  }

  .meta {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: var(--space-1) var(--space-2);
  }

  .group {
    font-size: var(--text-xs);
    font-weight: 700;
    color: var(--color-accent);
  }

  .teacher {
    font-size: var(--text-sm);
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

  .cancelled .subject {
    color: var(--color-cancel);
    text-decoration: line-through;
  }

  .exchange .subject {
    color: var(--color-exchange);
  }

  @media (max-width: 400px) {
    .card {
      grid-template-columns: 4.5rem minmax(0, 1fr) auto;
      padding: var(--space-3);
      gap: var(--space-2);
    }

    .card-time .clock {
      font-size: 0.6875rem;
      letter-spacing: -0.01em;
    }
  }
</style>
