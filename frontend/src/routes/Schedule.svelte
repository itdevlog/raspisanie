<script lang="ts">
  // Schedule screen: period tabs, day/week/month views, entity actions.
  import {
    api as defaultApi,
    selection as defaultSelection,
    serverToday as defaultToday,
    favorites as defaultFavorites,
    createAsync,
    parseRuDate,
    addDays,
    dayHeading,
    shareSchedule,
    buildShareUrl,
    enablePush,
    disablePush,
    getPermission,
    supportsServiceWorker,
    offlineState,
    connectivityEnv,
    isSecondShift,
    shiftLabel,
    shiftMonth,
    swipe,
    watchConnectivity,
    watchServiceWorkerCache,
    type CalendarResponse,
    type ConnectivityEnv,
    type DaySchedule,
    type FavoritesStore,
    type NowHint,
    type NowResponse,
    type PushResult,
    type ScheduleApiClient,
    type ScheduleView,
    type SelectionStore,
    type TodayStore,
    type WeekScheduleResponse,
  } from '../lib';
  import FavoriteButton from '../components/FavoriteButton.svelte';
  import OpenInTelegram from '../components/OpenInTelegram.svelte';
  import Icon from '../components/Icon.svelte';
  import { untrack } from 'svelte';
  import PeriodTabs, { type Period } from '../components/PeriodTabs.svelte';
  import DayView from '../components/DayView.svelte';
  import WeekView from '../components/WeekView.svelte';
  import CalendarView from '../components/CalendarView.svelte';
  import StateNotice from '../components/StateNotice.svelte';

  interface Props {
    client?: ScheduleApiClient;
    selection?: SelectionStore;
    today?: TodayStore;
    favorites?: FavoritesStore;
    /** Date pinned by a share link (`DD.MM.YYYY`), or null to use server today. */
    pinnedDate?: string | null;
    /** Raised when a calendar day is opened; the shell can sync the URL. */
    onOpenDay?: (date: string) => void;
    /** Return to the list view (the kind tab bar's landing screen). */
    onBack?: () => void;
    /** Return to the home screen (the school/entity landing screen). */
    onHome?: () => void;
    /** Browser origin used when building the share link; defaults to `location`. */
    origin?: string;
    /** Injectable navigator for tests; defaults to the global `navigator`. */
    navigatorLike?: Parameters<typeof shareSchedule>[2];
    /** Injectable connectivity env for tests; defaults to `window`. */
    connectivity?: ConnectivityEnv;
    /** Injectable push opt-in (tests); defaults to the real {@link enablePush}. */
    pushEnable?: typeof enablePush;
    /** Injectable push opt-out (tests); defaults to the real {@link disablePush}. */
    pushDisable?: typeof disablePush;
    /** Test seam: start with notifications already enabled. */
    pushInitiallyOn?: boolean;
    /** Test seam: force whether Web Push UI is available. */
    pushSupported?: boolean;
    /**
     * W41 fix: `STRIKEOUT_FREE_LSN` for the selected school, threaded from the
     * shell (`/api/schools`). Default `true` keeps the strike-through behavior.
     */
    strikeoutFreeLsn?: boolean;
    /** Show lesson numbers/times (user setting; forwarded to the day/week views). */
    showLessonTime?: boolean;
    /** Day layout chosen in Settings; defaults to «Карточки». */
    scheduleView?: ScheduleView;
    /** «Не беспокоить ночью» (Web Push) — carried into the initial subscribe. */
    pushQuietHours?: boolean;
    /** Master push flag from the shell; this screen never owns it. `null` =
     *  never chosen → defer to the browser permission. */
    notificationsEnabled?: boolean | null;
    /** Publish the master push flag when this screen enables/disables push. */
    onNotificationsChange?: (on: boolean) => void;
  }
  let {
    client = defaultApi,
    selection = defaultSelection,
    today = defaultToday,
    favorites = defaultFavorites,
    pinnedDate = null,
    onOpenDay,
    onBack,
    onHome,
    origin = typeof window === 'undefined' ? '' : window.location.origin,
    navigatorLike = undefined,
    connectivity = typeof window === 'undefined' ? undefined : connectivityEnv(),
    pushEnable = enablePush,
    pushDisable = disablePush,
    pushInitiallyOn = false,
    pushSupported = undefined,
    strikeoutFreeLsn = true,
    showLessonTime = true,
    scheduleView = 'cards',
    pushQuietHours = true,
    notificationsEnabled = null,
    onNotificationsChange,
  }: Props = $props();

  let period = $state<Period>('today');
  // Day cursor: offset from the baseline (server today, or a pinned share date).
  let dayOffset = $state(0);
  let weekOffset = $state(0);
  const WEEK_OFFSET_MIN = -2;
  const WEEK_OFFSET_MAX = 2;
  let noPeriodDate = $state<string | null>(null);
  let monthCursor = $state<{ year: number; month: number } | null>(null);
  let shareDate = $state<string | null>(null);
  let shareNotice = $state<string | null>(null);

  let pushState = $state<'idle' | 'busy' | 'on'>(untrack(() => pushInitiallyOn) ? 'on' : 'idle');
  let pushNotice = $state<string | null>(null);
  let online = $state(true);
  let fromCache = $state(false);

  const dayBase = $derived(shareDate ?? today.today);
  const dayDate = $derived(dayBase ? addDays(dayBase, dayOffset) : null);
  const activeTab = $derived<Period | null>(
    period === 'week' || period === 'month'
      ? period
      : dayOffset === 0
        ? 'today'
        : dayOffset === 1
          ? 'tomorrow'
          : null,
  );

  $effect(() => {
    shareDate = pinnedDate;
    dayOffset = 0;
  });

  $effect(() => {
    if (!connectivity) {
      return;
    }
    return watchConnectivity(connectivity, (value) => {
      online = value;
    });
  });

  $effect(() => {
    const container = typeof navigator === 'undefined' ? undefined : navigator.serviceWorker;
    return watchServiceWorkerCache(container, (value) => {
      fromCache = value;
    });
  });

  const dayResource = createAsync<DaySchedule>(async () => {
    const schoolId = selection.schoolId;
    const name = selection.name;
    if (!schoolId || !name) {
      throw new Error('Выберите расписание');
    }
    const date = dayDate;
    if (!date) {
      throw new Error('Не удалось определить дату');
    }
    return client.getDay(schoolId, selection.kind, name, date);
  });

  const nowResource = createAsync<NowResponse>(async () => {
    const schoolId = selection.schoolId;
    const name = selection.name;
    const date = dayDate;
    if (!schoolId || !name || !date) {
      throw new Error('Нет данных для текущего урока');
    }
    return client.getNow(schoolId, selection.kind, name, date);
  });

  const weekResource = createAsync<WeekScheduleResponse>(async () => {
    const schoolId = selection.schoolId;
    const name = selection.name;
    if (!schoolId || !name) {
      throw new Error('Выберите расписание');
    }
    return client.getWeek(schoolId, selection.kind, name, weekOffset);
  });

  const calendarResource = createAsync<CalendarResponse>(async () => {
    const schoolId = selection.schoolId;
    const name = selection.name;
    const cursor = monthCursor;
    if (!schoolId || !name || !cursor) {
      throw new Error('Выберите расписание');
    }
    return client.getCalendar(schoolId, selection.kind, name, cursor.year, cursor.month);
  });

  const bodyKey = $derived(
    `${selection.schoolId ?? ''}|${selection.kind}|${selection.name ?? ''}|${period}|${weekOffset}|${dayDate ?? ''}|${
      period === 'month' ? `${monthCursor?.year ?? ''}|${monthCursor?.month ?? ''}` : ''
    }`,
  );

  $effect(() => {
    if (monthCursor === null && today.isLoaded) {
      const parsed = parseRuDate(today.today);
      if (parsed) {
        monthCursor = { year: parsed.year, month: parsed.month };
      }
    }
  });

  $effect(() => {
    if (!today.isLoaded) {
      void today.load().catch(() => {
        // Failure is non-fatal.
      });
    }
  });

  $effect(() => {
    void bodyKey;
    if (period === 'month') {
      if (monthCursor) {
        void calendarResource.load();
      }
    } else if (period === 'week') {
      void weekResource.load();
    } else if (!noPeriodDate && dayDate) {
      void dayResource.load();
    }
  });

  const nowKey = $derived(
    `${selection.schoolId ?? ''}|${selection.kind}|${selection.name ?? ''}|${dayDate ?? ''}`,
  );
  $effect(() => {
    void nowKey;
    const dayMode = period !== 'week' && period !== 'month';
    if (dayMode && !noPeriodDate && dayDate) {
      void nowResource.load();
    }
  });

  const nowHint = $derived<NowHint | null>(
    nowResource.data
      ? {
          current: nowResource.data.current?.num ?? null,
          next: nowResource.data.next?.num ?? null,
        }
      : null,
  );

  const isFavorite = $derived(
    selection.schoolId !== null &&
      selection.name !== null &&
      favorites.has(selection.schoolId, selection.kind, selection.name),
  );

  function handleToggleFavorite() {
    const schoolId = selection.schoolId;
    const name = selection.name;
    if (schoolId && name) {
      favorites.toggle(schoolId, selection.kind, name);
    }
  }

  function handlePeriodChange(next: Period) {
    noPeriodDate = null;
    shareDate = null;
    if (next === 'today') {
      dayOffset = 0;
    } else if (next === 'tomorrow') {
      dayOffset = 1;
    }
    period = next;
  }

  function handleSelectDay(date: string) {
    const calendarDay = calendarResource.data?.days.find((day) => day.date === date);
    if (calendarDay?.no_period) {
      noPeriodDate = date;
      shareDate = null;
      dayOffset = 0;
      period = 'today';
      onOpenDay?.(date);
      return;
    }
    noPeriodDate = null;
    shareDate = date;
    dayOffset = 0;
    period = 'today';
    onOpenDay?.(date);
  }

  function shiftCalendarMonth(delta: number) {
    if (monthCursor) {
      monthCursor = shiftMonth(monthCursor.year, monthCursor.month, delta);
    }
  }

  function shiftWeek(delta: number) {
    const next = weekOffset + delta;
    if (next < WEEK_OFFSET_MIN || next > WEEK_OFFSET_MAX) {
      return;
    }
    weekOffset = next;
  }

  function shiftDay(delta: number) {
    dayOffset += delta;
    period = dayOffset === 0 ? 'today' : 'tomorrow';
  }

  const canGoPrevWeek = $derived(weekOffset > WEEK_OFFSET_MIN);
  const canGoNextWeek = $derived(weekOffset < WEEK_OFFSET_MAX);

  async function handleShare() {
    const schoolId = selection.schoolId;
    const name = selection.name;
    if (!schoolId || !name) {
      return;
    }
    const date = dayDate ?? null;
    const url = buildShareUrl(origin, schoolId, selection.kind, name, date);
    const result = await shareSchedule(url, { title: 'Расписание', text: name }, navigatorLike);
    if (result.ok) {
      shareNotice = result.method === 'share' ? null : 'Ссылка скопирована';
    } else {
      shareNotice = result.error ?? 'Не удалось поделиться';
    }
  }

  const bodyStatus = $derived(
    period === 'week'
      ? weekResource.status
      : period === 'month'
        ? calendarResource.status
        : dayResource.status,
  );
  const bodyError = $derived(
    period === 'week'
      ? weekResource.error
      : period === 'month'
        ? calendarResource.error
        : dayResource.error,
  );
  const hasEntity = $derived(selection.name !== null);

  const telegramTarget = $derived({
    school: selection.schoolId ?? '',
    kind: selection.kind,
    name: selection.name ?? '',
    date: dayDate ?? null,
  });

  const canUsePush = $derived(
    pushSupported ??
      (supportsServiceWorker() && (typeof window === 'undefined' || 'Notification' in window)),
  );
  const isPushOn = $derived(
    (notificationsEnabled ?? true) && (pushState === 'on' || getPermission() === 'granted'),
  );
  const savedClass = $derived(
    selection.schoolId !== null && selection.kind === 'class' && selection.name !== null,
  );
  const offline = $derived(offlineState({ online, fromCache }));

  async function handleEnablePush() {
    const schoolId = selection.schoolId;
    const name = selection.name;
    if (!schoolId || !name) {
      pushNotice = 'Выберите класс, чтобы включить уведомления.';
      return;
    }
    pushState = 'busy';
    pushNotice = null;
    const date = dayDate ?? null;
    const url = buildShareUrl(origin, schoolId, selection.kind, name, date);
    const result: PushResult = await pushEnable({
      schoolId,
      name,
      kind: 'class',
      url,
      quiet: pushQuietHours,
    });
    if (result.ok) {
      pushState = 'on';
      onNotificationsChange?.(true);
    } else {
      pushState = 'idle';
      onNotificationsChange?.(false);
      pushNotice = result.error ?? 'Не удалось включить уведомления';
    }
  }

  async function handleDisablePush() {
    pushState = 'busy';
    pushNotice = null;
    const result = await pushDisable();
    if (result.ok) {
      pushState = 'idle';
      onNotificationsChange?.(false);
      pushNotice = 'Уведомления выключены';
    } else {
      pushState = 'on';
      pushNotice = result.error ?? 'Не удалось выключить уведомления';
    }
  }
</script>

<section class="schedule">
  <div class="schedule-toolbar">
    <button type="button" class="back" aria-label="К списку" onclick={() => onBack?.()}>
      <Icon name="arrow-left" size={19} />
      <span>К списку</span>
    </button>
    <button type="button" class="back back-home" aria-label="На главную" onclick={() => onHome?.()}>
      <Icon name="home" size={18} />
      <span>На главную</span>
    </button>
  </div>

  <div class="entity-head">
    <div class="entity-copy">
      <p class="eyebrow">{selection.kind === 'class' ? 'Класс' : selection.kind === 'teacher' ? 'Учитель' : 'Кабинет'}</p>
      <h2>
        Расписание{selection.name ? ` ${selection.name}` : ''}
        {#if period !== 'week' && period !== 'month' && dayResource.data && isSecondShift(dayResource.data.shift)}<span
            class="shift-badge">{shiftLabel(dayResource.data.shift)}</span
          >{/if}
      </h2>
    </div>
  </div>

  {#if !selection.schoolId}
    <StateNotice title="Школа не выбрана" detail="Сначала выберите школу в списке." />
  {:else}
    {#if offline}
      <p class="offline" data-tone={offline.tone} role="status">
        <span class="offline-icon" aria-hidden="true"><Icon name="clock" size={17} /></span>
        <span>
          <strong>{offline.title}</strong>
          <span class="offline-detail">{offline.detail}</span>
        </span>
      </p>
    {/if}

    <PeriodTabs value={activeTab} onChange={handlePeriodChange} />

    {#if shareDate}
      <p class="pinned" role="status">Расписание на {dayDate}</p>
    {/if}

    {#if !hasEntity}
      <StateNotice
        tone="muted"
        title="Выберите расписание"
        detail="Укажите класс, учителя или кабинет."
      />
    {:else if noPeriodDate}
      <StateNotice
        tone="muted"
        title="Нет учебного периода"
        detail="Дата {noPeriodDate} вне учебного периода."
      />
    {:else if period === 'week'}
      <div
        class="week-pane"
        use:swipe={{ onLeft: () => shiftWeek(1), onRight: () => shiftWeek(-1) }}
      >
        <div class="week-nav">
          <button
            type="button"
            class="nav-arrow"
            aria-label="Предыдущая неделя"
            disabled={!canGoPrevWeek}
            onclick={() => shiftWeek(-1)}
          >
            <Icon name="chevron-left" size={20} />
          </button>
          <span class="week-label" role="status">
            {weekOffset === 0
              ? 'Текущая неделя'
              : weekOffset > 0
                ? `+${weekOffset} нед.`
                : `${weekOffset} нед.`}
          </span>
          <button
            type="button"
            class="nav-arrow"
            aria-label="Следующая неделя"
            disabled={!canGoNextWeek}
            onclick={() => shiftWeek(1)}
          >
            <Icon name="chevron-right" size={20} />
          </button>
        </div>
        {#if bodyStatus === 'error'}
          <StateNotice tone="error" title="Ошибка загрузки" detail={bodyError ?? ''} />
        {:else if bodyStatus === 'loading' || bodyStatus === 'idle'}
          <div class="loading" role="status">
            <span class="spinner" aria-hidden="true"></span>
            Загрузка…
          </div>
        {:else if weekResource.data && weekResource.data.days.length > 0}
          <WeekView
            week={weekResource.data}
            kind={selection.kind}
            {strikeoutFreeLsn}
            {showLessonTime}
            view={scheduleView}
          />
        {:else}
          <StateNotice title="Занятий нет" detail="Расписание на неделю пустое." />
        {/if}
      </div>
    {:else if period === 'month'}
      {#if bodyStatus === 'error'}
        <StateNotice tone="error" title="Ошибка загрузки" detail={bodyError ?? ''} />
      {:else if bodyStatus === 'loading' || bodyStatus === 'idle'}
        <div class="loading" role="status">
          <span class="spinner" aria-hidden="true"></span>
          Загрузка…
        </div>
      {:else if monthCursor && calendarResource.data}
        <CalendarView
          month={calendarResource.data}
          year={monthCursor.year}
          monthNumber={monthCursor.month}
          today={today.today}
          onSelectDay={handleSelectDay}
          onPrevMonth={() => shiftCalendarMonth(-1)}
          onNextMonth={() => shiftCalendarMonth(1)}
        />
      {/if}
    {:else}
      <div class="day-pane" use:swipe={{ onLeft: () => shiftDay(1), onRight: () => shiftDay(-1) }}>
        {#if dayDate}
          <div class="day-nav">
            <button
              type="button"
              class="nav-arrow"
              aria-label="Предыдущий день"
              onclick={() => shiftDay(-1)}
            >
              <Icon name="chevron-left" size={20} />
            </button>
            <span class="day-label" role="status">{dayHeading(dayDate)}</span>
            <button
              type="button"
              class="nav-arrow"
              aria-label="Следующий день"
              onclick={() => shiftDay(1)}
            >
              <Icon name="chevron-right" size={20} />
            </button>
          </div>
        {/if}
        {#if bodyStatus === 'error'}
          <StateNotice tone="error" title="Ошибка загрузки" detail={bodyError ?? ''} />
        {:else if bodyStatus === 'loading' || bodyStatus === 'idle'}
          <div class="loading" role="status">
            <span class="spinner" aria-hidden="true"></span>
            Загрузка…
          </div>
        {:else if dayResource.data}
          <DayView
            day={dayResource.data}
            kind={selection.kind}
            {strikeoutFreeLsn}
            {showLessonTime}
            view={scheduleView}
            now={nowHint}
            showHeading={false}
          />
        {/if}
      </div>
    {/if}

    {#if hasEntity}
      <div class="actions-panel">
        <div class="action-row">
          <FavoriteButton
            active={isFavorite}
            onToggle={handleToggleFavorite}
            label={selection.name ?? undefined}
          />
          <button type="button" class="share primary-action" onclick={handleShare}>
            <Icon name="share" size={18} />
            Поделиться
          </button>
          <OpenInTelegram target={telegramTarget} />
        </div>
        {#if shareNotice}
          <p class="share-notice" role="status">{shareNotice}</p>
        {/if}
        {#if canUsePush && selection.kind === 'class'}
          <div class="push-row">
            <button
              type="button"
              class="push"
              disabled={pushState === 'busy' || (!isPushOn && !savedClass)}
              onclick={isPushOn ? handleDisablePush : handleEnablePush}
            >
              <Icon name={isPushOn ? 'check' : 'send'} size={17} />
              {isPushOn ? 'Выключить уведомления' : 'Включить уведомления'}
            </button>
            {#if !isPushOn && !savedClass}
              <p class="share-notice" role="status">Выберите класс, чтобы включить уведомления.</p>
            {/if}
            {#if pushNotice}
              <p class="share-notice" role="status">{pushNotice}</p>
            {/if}
          </div>
        {/if}
      </div>
    {/if}
  {/if}
</section>

<style>
  .schedule {
    text-align: left;
  }

  .schedule-toolbar {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 14px;
  }

  .back {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    min-height: 40px;
    padding: 7px 12px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-pill);
    background: var(--color-surface);
    color: var(--color-muted);
    font-size: var(--text-xs);
    font-weight: 650;
    box-shadow: var(--shadow-xs);
    transition: background-color 0.15s ease, color 0.15s ease;
  }

  .back:hover {
    background: var(--color-surface-2);
    color: var(--color-text);
  }

  .back-home {
    margin-left: auto;
    border-color: transparent;
    background: transparent;
    box-shadow: none;
  }

  .entity-head {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    gap: 12px;
    margin-bottom: 16px;
  }

  .entity-copy {
    min-width: 0;
  }

  .entity-copy h2 {
    margin-top: 2px;
    font-size: clamp(1.375rem, 3.8vw, 1.875rem);
    font-weight: 800;
    letter-spacing: -0.04em;
    line-height: 1.18;
    overflow-wrap: anywhere;
  }

  .shift-badge {
    display: inline-flex;
    align-items: center;
    margin-left: 8px;
    padding: 4px 9px;
    border-radius: var(--radius-pill);
    background: var(--color-accent-soft);
    color: var(--color-accent);
    font-size: var(--text-xs);
    font-weight: 700;
    letter-spacing: 0;
    vertical-align: middle;
  }

  .pinned {
    margin: -4px 0 14px;
    padding: 8px 12px;
    border-radius: var(--radius-sm);
    background: var(--color-accent-soft);
    color: var(--color-accent);
    font-size: var(--text-xs);
    font-weight: 650;
  }

  .week-pane,
  .day-pane {
    touch-action: pan-y;
  }

  .week-nav,
  .day-nav {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 14px;
    padding: 5px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface);
    box-shadow: var(--shadow-xs);
  }

  .nav-arrow {
    display: grid;
    place-items: center;
    width: 40px;
    height: 40px;
    flex: none;
    border: 0;
    border-radius: 11px;
    background: var(--color-surface-2);
    color: var(--color-text);
    transition: background-color 0.15s ease;
  }

  .nav-arrow:hover {
    background: var(--color-surface-3);
  }

  .nav-arrow:disabled {
    opacity: 0.35;
    cursor: default;
  }

  .week-label {
    color: var(--color-muted);
    font-size: var(--text-sm);
    font-weight: 650;
  }

  .day-label {
    color: var(--color-text);
    font-size: var(--text-sm);
    font-weight: 750;
    letter-spacing: -0.01em;
    text-align: center;
  }

  .loading {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    min-height: 140px;
    color: var(--color-muted);
    font-size: var(--text-sm);
  }

  .spinner {
    width: 18px;
    height: 18px;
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

  .offline {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    margin: 0 0 14px;
    padding: 11px 13px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface);
    color: var(--color-muted);
    font-size: var(--text-xs);
    line-height: 1.4;
  }

  .offline[data-tone='offline'] {
    border-color: color-mix(in srgb, var(--color-cancel) 30%, var(--color-border));
    background: var(--color-cancel-soft);
    color: var(--color-cancel);
  }

  .offline-icon {
    margin-top: 1px;
  }

  .offline strong {
    display: block;
    font-weight: 700;
  }

  .offline-detail {
    display: block;
    margin-top: 1px;
    opacity: 0.85;
  }

  .actions-panel {
    margin-top: 20px;
    padding: 12px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    background: var(--color-surface);
    box-shadow: var(--shadow-xs);
  }

  .action-row {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }

  .action-row > :global(button),
  .action-row > :global(a) {
    flex: 1;
  }

  .primary-action {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    min-height: 44px;
    padding: 9px 16px;
    border: 1px solid transparent;
    border-radius: var(--radius-sm);
    background: var(--color-accent);
    color: var(--color-accent-contrast);
    font-size: var(--text-sm);
    font-weight: 700;
  }

  .primary-action:hover {
    background: var(--color-accent-hover);
  }

  .share-notice {
    margin: 10px 2px 0;
    color: var(--color-muted);
    font-size: var(--text-xs);
  }

  .push-row {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
    margin-top: 10px;
    padding-top: 10px;
    border-top: 1px solid var(--color-border);
  }

  .push {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 7px;
    min-height: 42px;
    padding: 8px 13px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-sm);
    background: var(--color-surface-2);
    color: var(--color-text);
    font-size: var(--text-xs);
    font-weight: 650;
  }

  .push:hover {
    border-color: var(--color-border-strong);
  }

  .push:disabled {
    opacity: 0.5;
    cursor: default;
  }

  .push-row .share-notice {
    flex-basis: 100%;
    margin: 0;
  }

  [role='status'] {
    color: var(--color-muted);
  }

  @media (max-width: 430px) {
    .back span {
      display: none;
    }

    .back {
      padding: 7px 10px;
    }

    .action-row > :global(button),
    .action-row > :global(a) {
      flex: 1 1 calc(50% - 4px);
    }
  }
</style>
