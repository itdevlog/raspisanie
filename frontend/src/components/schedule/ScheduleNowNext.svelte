<script lang="ts">
  // «Сейчас / далее» layout — a hero card for the current/next lesson plus a
  // compact list of the rest. The server `/now` hint (lesson numbers) picks the
  // hero; without a reliable hint the first lesson is featured.
  import type { Lesson, LessonItem, ScheduleKind } from '../../lib/api/types';
  import {
    isCancelled,
    isExchange,
    itemSubjectLabel,
    lessonTime,
    pickNowNext,
    type NowHint,
  } from '../../lib/schedule-view';
  import ExchangeBadge from '../ExchangeBadge.svelte';
  import StateNotice from '../StateNotice.svelte';

  interface Props {
    lessons: Lesson[];
    kind: ScheduleKind;
    showLessonTime?: boolean;
    /** Server current/next lesson numbers, or `null` when unavailable. */
    now?: NowHint | null;
  }
  let { lessons, kind, showLessonTime = true, now = null }: Props = $props();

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
  const pick = $derived(pickNowNext(lessons, now));
  const heroIndex = $derived(pick.hero ? lessons.indexOf(pick.hero) : -1);
</script>

{#if lessons.length === 0}
  <StateNotice title="Занятий нет" detail="Расписание на этот день пустое." />
{:else}
  <ol class="rest">
    {#each lessons as lesson, i (lesson.num)}
      {#if i === heroIndex}
        {@const hero = lesson}
        <li class="hero-item">
          <article
            class="hero"
            class:cancelled={isCancelled(hero)}
            class:exchange={isExchange(hero) && !isCancelled(hero)}
          >
            <div class="hero-top">
              <span class="hero-eyebrow">{pick.heroIsCurrent ? 'Сейчас' : 'Далее'}</span>
              {#if showLessonTime}
                <span class="hero-clock">{lessonTime(hero)}</span>
                <span class="num">Урок {hero.num}</span>
              {/if}
              <ExchangeBadge lesson={hero} />
            </div>
            <div class="hero-items">
              {#each effectiveItems(hero) as item (item)}
                <div class="hero-entry">
                  <span class="subject hero-subject" class:method={item.is_method_hour}>
                    {itemSubjectLabel(item)}
                  </span>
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
          </article>
        </li>
      {:else}
        <li
          class="rest-item"
          class:cancelled={isCancelled(lesson)}
          class:exchange={isExchange(lesson) && !isCancelled(lesson)}
        >
          {#if showLessonTime}
            <span class="rest-time">
              <span class="num">{lesson.num}</span>
              <span class="clock">{lessonTime(lesson)}</span>
            </span>
          {/if}
          <div class="rest-body">
            {#each effectiveItems(lesson) as item (item)}
              <div class="rest-row">
                <span class="subject" class:method={item.is_method_hour}
                  >{itemSubjectLabel(item)}</span
                >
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
      {/if}
    {/each}
  </ol>
{/if}

<style>
  .rest {
    list-style: none;
    margin: 0;
    padding: 0;
    display: grid;
    gap: var(--space-2);
  }

  .hero-item {
    margin-bottom: var(--space-1);
  }

  .hero {
    display: grid;
    gap: var(--space-3);
    padding: var(--space-4);
    border: 1px solid color-mix(in srgb, var(--color-accent) 32%, var(--color-border));
    border-radius: var(--radius-lg);
    background:
      radial-gradient(120% 100% at 100% 0%, var(--color-accent-soft) 0%, transparent 70%),
      var(--color-surface);
    box-shadow: var(--shadow-sm);
  }

  .hero.cancelled {
    border-color: color-mix(in srgb, var(--color-cancel) 32%, var(--color-border));
    background: var(--color-cancel-soft);
  }

  .hero.exchange {
    border-color: color-mix(in srgb, var(--color-exchange) 32%, var(--color-border));
    background: var(--color-exchange-soft);
  }

  .hero-top {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: var(--space-2);
  }

  .hero-eyebrow {
    padding: 2px var(--space-2);
    border-radius: var(--radius-pill);
    background: var(--color-accent);
    color: var(--color-accent-contrast);
    font-size: var(--text-xs);
    font-weight: 700;
    line-height: 1.4;
  }

  .hero.cancelled .hero-eyebrow {
    background: var(--color-cancel);
  }

  .hero.exchange .hero-eyebrow {
    background: var(--color-exchange);
  }

  .hero-clock {
    font-size: var(--text-lg);
    font-weight: 700;
    color: var(--color-text);
    font-variant-numeric: tabular-nums;
  }

  .hero-top .num {
    font-size: var(--text-sm);
    color: var(--color-muted);
    font-variant-numeric: tabular-nums;
  }

  .hero-items {
    display: grid;
    gap: var(--space-3);
  }

  .hero-entry {
    display: grid;
    gap: var(--space-1);
  }

  .hero-subject {
    font-size: var(--text-xl);
    line-height: 1.25;
  }

  .rest-item {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: var(--space-2) var(--space-3);
    padding: var(--space-3) var(--space-4);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface);
  }

  .rest-time {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 1px;
    min-width: 3.25rem;
    font-variant-numeric: tabular-nums;
  }

  .rest-time .num {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 1.5rem;
    height: 1.5rem;
    border-radius: 50%;
    background: var(--color-surface-2);
    font-size: var(--text-xs);
    font-weight: 700;
    color: var(--color-muted);
  }

  .rest-item .clock {
    font-size: var(--text-xs);
    color: var(--color-muted);
    white-space: nowrap;
  }

  .rest-body {
    flex: 1;
    min-width: 9rem;
    display: grid;
    gap: var(--space-2);
  }

  .rest-row {
    display: grid;
    gap: 2px;
  }

  .subject {
    font-weight: 650;
    line-height: 1.3;
    color: var(--color-text);
  }

  .subject.method {
    font-style: italic;
  }

  .rest-item .subject {
    font-size: var(--text-base);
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
</style>
