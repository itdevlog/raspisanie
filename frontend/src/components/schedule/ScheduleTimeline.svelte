<script lang="ts">
  // «Таймлайн» layout — a vertical time gutter with a dot per lesson and the
  // inter-lesson gaps drawn as visible breaks.
  import type { Lesson, LessonItem, ScheduleKind } from '../../lib/api/types';
  import { isCancelled, isExchange, itemSubjectLabel, lessonTime } from '../../lib/schedule-view';
  import { formatDuration } from '../../lib/format';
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

  function toMinutes(value: string): number | null {
    const match = /^(\d{1,2}):(\d{2})$/.exec(value);
    if (!match) {
      return null;
    }
    return Number(match[1]) * 60 + Number(match[2]);
  }

  /** Free minutes between two lessons (0 when adjacent/overlapping/unknown). */
  function gapMinutes(previous: Lesson, next: Lesson): number {
    const end = toMinutes(previous.end);
    const start = toMinutes(next.start);
    if (end === null || start === null || start <= end) {
      return 0;
    }
    return start - end;
  }

  const showTeacher = $derived(kind !== 'teacher');
  const showRoom = $derived(kind !== 'room');
</script>

<ol class="timeline" class:no-time={!showLessonTime}>
  {#each lessons as lesson, index (lesson.num)}
    {#if index > 0}
      {@const gap = gapMinutes(lessons[index - 1], lesson)}
      {#if gap > 0}
        <li class="tl-gap" aria-hidden="true">
          <span class="tl-gap-line"></span>
          <span class="tl-gap-label">{formatDuration(gap)} перерыв</span>
        </li>
      {/if}
    {/if}
    <li
      class="tl-item"
      class:cancelled={isCancelled(lesson)}
      class:exchange={isExchange(lesson) && !isCancelled(lesson)}
      class:is-now={lesson.num === heroNum}
    >
      {#if showLessonTime}
        <div class="tl-time">
          <span class="num">{lesson.num}</span>
          <span class="clock">{lessonTime(lesson)}</span>
        </div>
      {/if}
      <span class="tl-marker" aria-hidden="true"></span>
      <div class="tl-card">
        {#if lesson.num === heroNum}
          <span class="now-eyebrow">{heroIsCurrent ? 'Сейчас' : 'Далее'}</span>
        {/if}
        {#each effectiveItems(lesson) as item, i (i)}
          <div class="tl-row">
            <span class="subject" class:method={item.is_method_hour}>{itemSubjectLabel(item)}</span>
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
        {/each}
        <ExchangeBadge {lesson} />
      </div>
    </li>
  {/each}
</ol>

<style>
  .timeline {
    list-style: none;
    margin: 0;
    padding: 0;
  }

  .tl-item {
    display: grid;
    grid-template-columns: 5rem 1.25rem minmax(0, 1fr);
    gap: var(--space-2);
    align-items: stretch;
  }

  .timeline.no-time .tl-item {
    grid-template-columns: 1.25rem minmax(0, 1fr);
  }

  .tl-time {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 2px;
    padding-top: var(--space-4);
    font-variant-numeric: tabular-nums;
  }

  .tl-time .num {
    font-size: var(--text-xs);
    font-weight: 700;
    color: var(--color-muted);
  }

  .tl-time .clock {
    font-size: var(--text-xs);
    font-weight: 600;
    color: var(--color-muted);
    white-space: nowrap;
  }

  .tl-marker {
    position: relative;
    width: 2px;
    margin: 0 auto;
    background: var(--color-border);
  }

  .tl-item:first-child .tl-marker {
    border-top-left-radius: 2px;
    border-top-right-radius: 2px;
  }

  .tl-marker::before {
    content: '';
    position: absolute;
    top: var(--space-4);
    left: 50%;
    width: 9px;
    height: 9px;
    margin-left: -4.5px;
    border: 2px solid var(--color-surface);
    border-radius: 50%;
    background: var(--color-accent);
    box-shadow: 0 0 0 1px color-mix(in srgb, var(--color-accent) 30%, transparent);
  }

  .tl-item.cancelled .tl-marker::before {
    background: var(--color-cancel);
  }

  .tl-item.exchange .tl-marker::before {
    background: var(--color-exchange);
  }

  .tl-card {
    display: grid;
    gap: var(--space-2);
    margin: var(--space-1) 0;
    padding: var(--space-3) var(--space-4);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface);
  }

  .tl-item:first-child .tl-card {
    margin-top: 0;
  }

  .tl-item.is-now .tl-card {
    border-color: color-mix(in srgb, var(--color-accent) 40%, var(--color-border));
    background: var(--color-accent-soft);
  }

  .tl-item.is-now .tl-marker::before {
    transform: scale(1.3);
  }

  .now-eyebrow {
    font-size: var(--text-xs);
    font-weight: 700;
    color: var(--color-accent);
  }

  .tl-row {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    gap: var(--space-1) var(--space-2);
  }

  .subject {
    flex-basis: 100%;
    font-size: var(--text-base);
    font-weight: 650;
    line-height: 1.3;
    color: var(--color-text);
  }

  .subject.method {
    font-style: italic;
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

  .tl-gap {
    display: grid;
    grid-template-columns: 5rem 1.25rem minmax(0, 1fr);
    gap: var(--space-2);
    align-items: center;
    min-height: var(--space-6);
  }

  .timeline.no-time .tl-gap {
    grid-template-columns: 1.25rem minmax(0, 1fr);
  }

  .tl-gap-line {
    grid-column: 2;
    justify-self: center;
    width: 2px;
    height: 100%;
    background: repeating-linear-gradient(
      to bottom,
      var(--color-border) 0,
      var(--color-border) 4px,
      transparent 4px,
      transparent 8px
    );
  }

  .timeline.no-time .tl-gap-line {
    grid-column: 1;
  }

  .tl-gap-label {
    grid-column: 3;
    font-size: var(--text-xs);
    color: var(--color-subtle);
  }

  .timeline.no-time .tl-gap-label {
    grid-column: 2;
  }

  .cancelled .subject {
    color: var(--color-cancel);
    text-decoration: line-through;
  }

  .exchange .subject {
    color: var(--color-exchange);
  }

  @media (max-width: 400px) {
    .tl-item,
    .tl-gap {
      grid-template-columns: 4.5rem 1.25rem minmax(0, 1fr);
    }

    .tl-time .clock {
      font-size: 0.6875rem;
      letter-spacing: -0.01em;
    }

    .tl-card {
      padding: var(--space-3);
    }
  }
</style>
