<script lang="ts">
  // Dispatcher for a single day's body: shared day chrome (heading and
  // notices) plus the chosen lesson layout. The real Schedule screen and the
  // `/variants` comparison both render through here.
  import type { DaySchedule, ScheduleKind } from '../../lib/api/types';
  import type { NowHint } from '../../lib/schedule-view';
  import type { ScheduleView } from '../../lib/stores/settings.svelte';
  import { dayState, dayTitle, isHiddenFreeLesson } from '../../lib/schedule-view';
  import ScheduleCards from './ScheduleCards.svelte';
  import ScheduleNowNext from './ScheduleNowNext.svelte';
  import ScheduleTable from './ScheduleTable.svelte';
  import ScheduleTimeline from './ScheduleTimeline.svelte';
  import StateNotice from '../StateNotice.svelte';

  interface Props {
    day: DaySchedule;
    kind: ScheduleKind;
    /** Which layout to render. */
    view: ScheduleView;
    /** Gate free-lesson strike-through on `STRIKEOUT_FREE_LSN`. */
    strikeoutFreeLsn?: boolean;
    /** Show lesson numbers/times (user setting). */
    showLessonTime?: boolean;
    /** Server current/next hint for the `nownext` layout (optional). */
    now?: NowHint | null;
    /**
     * Render the day chrome (heading/notices). `false` is used by the
     * `/variants` comparison, which supplies its own section captions.
     */
    chrome?: boolean;
    /** Show the day heading (`<h3>`); default `true`. */
    showHeading?: boolean;
  }
  let {
    day,
    kind,
    view,
    strikeoutFreeLsn = true,
    showLessonTime = true,
    now = null,
    chrome = true,
    showHeading = true,
  }: Props = $props();

  const visibleLessons = $derived(
    day.lessons.filter((lesson) => !isHiddenFreeLesson(lesson, strikeoutFreeLsn)),
  );
  const state = $derived(dayState({ ...day, lessons: visibleLessons }));

  // Highlight the current/next lesson in every layout using the server
  // `/now` hint.
  const heroNum = $derived(now?.current ?? now?.next ?? null);
  const heroIsCurrent = $derived(now?.current != null);
</script>

<section class="day">
  {#if chrome && showHeading}
    <h3>{dayTitle(day)}</h3>
  {/if}

  {#if chrome && state === 'vacation'}
    <StateNotice tone="muted" title="Каникулы" detail="В этот день занятий нет." />
  {:else if chrome && state === 'weekend'}
    <StateNotice tone="muted" title="Выходной" detail="В этот день занятий нет." />
  {:else if chrome && state === 'no_period'}
    <StateNotice tone="muted" title="Нет учебного периода" detail="Дата вне учебного периода." />
  {:else if chrome && state === 'empty'}
    <StateNotice title="Занятий нет" detail="Расписание на этот день пустое." />
  {:else}
    {#if view === 'cards'}
      <ScheduleCards lessons={visibleLessons} {kind} {showLessonTime} {heroNum} {heroIsCurrent} />
    {:else if view === 'table'}
      <ScheduleTable lessons={visibleLessons} {kind} {showLessonTime} {heroNum} {heroIsCurrent} />
    {:else if view === 'timeline'}
      <ScheduleTimeline
        lessons={visibleLessons}
        {kind}
        {showLessonTime}
        {heroNum}
        {heroIsCurrent}
      />
    {:else if view === 'nownext'}
      <ScheduleNowNext lessons={visibleLessons} {kind} {showLessonTime} {now} />
    {/if}
  {/if}
</section>

<style>
  .day {
    margin-bottom: var(--space-5);
  }

  h3 {
    margin: 0 0 var(--space-3);
    padding-bottom: var(--space-2);
    border-bottom: 1px solid var(--color-border);
    font-size: var(--text-sm);
    font-weight: 650;
    color: var(--color-muted);
    letter-spacing: 0.01em;
  }
</style>
