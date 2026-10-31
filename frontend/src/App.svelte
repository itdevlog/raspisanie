<script lang="ts">
  // App shell driven by the History-API router. The URL mirrors the share
  // scheme (`/s/{school}/{kind}/{name}?date=…`), so a deep link opens the right
  // screen and back/forward work.
  import Home from './routes/Home.svelte';
  import List from './routes/List.svelte';
  import Schedule from './routes/Schedule.svelte';
  import Tools from './routes/Tools.svelte';
  import Settings from './routes/Settings.svelte';
  import Variants from './routes/Variants.svelte';
  import Icon from './components/Icon.svelte';
  import { untrack } from 'svelte';
  import {
    api as defaultApi,
    route as defaultRoute,
    selection as defaultSelection,
    serverToday as defaultToday,
    favorites as defaultFavorites,
    settings as defaultSettings,
    createAsync,
    enablePush,
    disablePush,
    getPermission,
    isPushSupported,
    telegramEnv,
    initTelegramWebApp,
    initTelegramBackButton,
    type SchoolsResponse,
    type TelegramEnv,
    type RouteStore,
    type FavoritesStore,
    type ScheduleApiClient,
    type ScheduleKind,
    type SelectionStore,
    type SettingsStore,
    type TodayStore,
  } from './lib';

  interface Props {
    client?: ScheduleApiClient;
    selection?: SelectionStore;
    today?: TodayStore;
    favorites?: FavoritesStore;
    settings?: SettingsStore;
    router?: RouteStore;
    /** Injectable push opt-in (tests); defaults to the real {@link enablePush}. */
    pushEnable?: typeof enablePush;
    /** Injectable push opt-out (tests); defaults to the real {@link disablePush}. */
    pushDisable?: typeof disablePush;
    /** Test seam: force whether the header bell is shown; defaults to Web Push support. */
    pushSupported?: boolean;
    /** Injectable Telegram WebApp env (tests); defaults to the real `window.Telegram`. */
    telegram?: TelegramEnv;
    /** Element to receive Telegram theme CSS variables; defaults to `<html>`. */
    themeTarget?: { style: { setProperty(name: string, value: string): void } };
  }
  let {
    client = defaultApi,
    selection = defaultSelection,
    today = defaultToday,
    favorites = defaultFavorites,
    settings = defaultSettings,
    router = defaultRoute,
    pushEnable = enablePush,
    pushDisable = disablePush,
    pushSupported: injectedPushSupported = undefined,
    telegram = typeof window === 'undefined' ? { webApp: undefined } : telegramEnv(),
    themeTarget = typeof document === 'undefined' ? undefined : document.documentElement,
  }: Props = $props();

  // Parse the initial location and subscribe to popstate (back/forward).
  $effect(() => {
    const unsubscribe = router.start();
    return unsubscribe;
  });

  // The shell owns the school feature flags. Fetch `/api/schools` once and
  // thread `STRIKEOUT_FREE_LSN` (default true) down to the schedule screens so
  // the flag actually reaches the UI; also adopt the server's today here.
  const schoolsResource = createAsync<SchoolsResponse>(async () => {
    const response = await client.getSchools();
    today.adopt(response.today);
    return response;
  });

  $effect(() => {
    void schoolsResource.load();
  });

  const selectedSchool = $derived(
    schoolsResource.data?.schools.find((school) => school.id === selection.schoolId) ?? null,
  );
  const schoolStrikeoutFreeLsn = $derived(selectedSchool?.features?.strikeout_free_lsn ?? true);
  // The header offers the school homepage when the school has one and the
  // feature is enabled; missing `features`/`homepage` mirrors the server
  // default (enabled).
  const showHomepageLink = $derived(
    !!selectedSchool?.homepage_url && (selectedSchool?.features?.homepage ?? true),
  );
  // A `null` user override follows the school feature flag; an explicit
  // true/false wins (the user's strike-through preference).
  const strikeoutFreeLsn = $derived(settings.strikeoutFreeLsn ?? schoolStrikeoutFreeLsn);

  // The header bell is a master on/off switch for push. It is shown only where
  // Web Push is usable; `pushSupported` is injectable so tests can force it.
  const pushSupported = $derived(injectedPushSupported ?? isPushSupported());
  // Local submit state. The `pushState` rune is what re-renders the bell after a
  // subscribe: the browser permission read (`getPermission`) is not reactive.
  let pushState = $state<'idle' | 'busy' | 'on'>('idle');
  let pushNotice = $state<string | null>(null);
  // Push is class-only (MVP), so the master switch needs a selected class.
  const hasNotificationTarget = $derived(
    selection.schoolId !== null && selection.name !== null && selection.kind === 'class',
  );
  // The single on/off rule shared with Schedule and Settings: an unset flag
  // (null — never chosen) defers to the browser permission, an explicit false
  // keeps notifications off, and an explicit true requires a live subscription.
  const bellOn = $derived(
    (settings.notificationsEnabled ?? true) &&
      (pushState === 'on' || getPermission() === 'granted'),
  );

  // Mirror the chosen skin/accent/font onto `<html>` at start and on change.
  $effect(() => {
    settings.apply();
  });

  // While the theme setting is «Системная», follow the OS preference live:
  // re-apply on every `prefers-color-scheme` flip. A no-op without matchMedia
  // (SSR, jsdom) and inert for the explicit light/dark modes.
  $effect(() => {
    if (typeof window === 'undefined' || typeof window.matchMedia !== 'function') {
      return;
    }
    const query = window.matchMedia('(prefers-color-scheme: dark)');
    if (typeof query.addEventListener !== 'function') {
      return;
    }
    const onChange = () => settings.apply();
    query.addEventListener('change', onChange);
    return () => query.removeEventListener('change', onChange);
  });

  // "Default section on open": adopt the configured kind once, when no entity
  // is selected yet.
  let adoptedDefault = false;
  $effect(() => {
    const preferred = settings.defaultKind;
    if (!adoptedDefault && selection.name === null) {
      adoptedDefault = true;
      if (selection.kind !== preferred) {
        selection.selectKind(preferred);
      }
    }
  });

  // W24: inside Telegram only — expand/ready + adopt the SDK theme. A regular
  // browser (no SDK) hits the no-op branch and is completely unaffected.
  $effect(() => {
    if (!themeTarget) {
      return;
    }
    return initTelegramWebApp(telegram, themeTarget);
  });

  // W24: show the Telegram BackButton on any non-Home screen and route it home.
  $effect(() => {
    return initTelegramBackButton(telegram, router.route, () => router.goTo('home'));
  });

  // A schedule deep link carries the selection in the URL: adopt it into the
  // selection store so the screen opens on the linked class/teacher/room.
  $effect(() => {
    const current = router.route;
    if (current.view === 'schedule' && current.school && current.name) {
      if (selection.schoolId !== current.school) {
        selection.selectSchool(current.school);
      }
      if (selection.kind !== current.kind || selection.name !== current.name) {
        selection.selectEntity(current.kind, current.name);
      }
    }
  });

  // A list deep link carries the active kind: keep the selection in sync.
  $effect(() => {
    const current = router.route;
    if (current.view === 'list' && selection.kind !== current.kind) {
      selection.selectKind(current.kind);
    }
  });

  // Auto-favorite: any opened entity (its schedule shown for a school+name) is
  // added to favorites. `favorites.add` is idempotent, so re-opening the same
  // entity is a no-op. The write is untracked: reading the favorites state here
  // would re-subscribe the effect, so removing the entity from the schedule's
  // own toggle would immediately re-add it.
  $effect(() => {
    const current = router.route;
    if (current.view === 'schedule' && current.school && current.name) {
      const { school, kind, name } = current;
      untrack(() => favorites.add(school, kind, name));
    }
  });

  /**
   * Open the schedule tab. When an entity is selected, encode it in the URL
   * (share scheme); otherwise switch to the bare schedule view.
   */
  function openSchedule(): void {
    const school = selection.schoolId;
    const name = selection.name;
    const current = router.route;
    if (school && name) {
      const next = { view: 'schedule' as const, school, kind: selection.kind, name, date: null };
      // Avoid pushing a duplicate entry when already showing this entity.
      if (
        current.view === 'schedule' &&
        current.school === school &&
        current.kind === selection.kind &&
        current.name === name &&
        current.date === null
      ) {
        return;
      }
      router.navigate(next);
    } else {
      router.goTo('schedule');
    }
  }

  /**
   * Open a specific entity picked in the list: adopt it into the selection
   * store and jump to its schedule (encoded in the URL via `openSchedule`).
   */
  function openEntity(kind: ScheduleKind, name: string): void {
    selection.selectEntity(kind, name);
    openSchedule();
  }

  /** Open the per-kind list screen for `kind`. */
  function openList(kind: ScheduleKind): void {
    const current = router.route;
    if (current.view === 'list' && current.kind === kind && selection.kind === kind) {
      return;
    }
    selection.selectKind(kind);
    router.navigate({ view: 'list', kind });
  }

  /**
   * List-screen kind switch: make `kind` active and keep the URL in sync.
   * Selecting the already-active kind is a no-op.
   */
  function handleKindChange(kind: ScheduleKind): void {
    if (selection.kind === kind && router.route.view === 'list') {
      return;
    }
    selection.selectKind(kind);
    router.navigate({ view: 'list', kind });
  }

  /** The schedule/tools back button returns to the list for the current kind. */
  function backToList(): void {
    router.navigate({ view: 'list', kind: selection.kind });
  }

  /**
   * W38: open a specific day from the month calendar. Encodes the date in the
   * same share scheme so the URL is deep-linkable and the back button works.
   */
  function openDay(date: string): void {
    const school = selection.schoolId;
    const name = selection.name;
    if (!school || !name) {
      return;
    }
    router.navigate({ view: 'schedule', school, kind: selection.kind, name, date });
  }

  const currentRoute = $derived(router.route);
  const view = $derived(currentRoute.view);
  const pinnedDate = $derived(currentRoute.view === 'schedule' ? currentRoute.date : null);
  // A schedule view is only meaningful when the URL actually carries an entity.
  // A bare `/schedule` (no entity) falls back to the landing instead of a broken
  // screen.
  const showSchedule = $derived(
    currentRoute.view === 'schedule' && currentRoute.school !== null && currentRoute.name !== null,
  );
  // A bare `/schedule` falls back to Home; keep the nav highlight truthful.
  const navView = $derived(currentRoute.view === 'schedule' && !showSchedule ? 'home' : currentRoute.view);

  // Every screen starts at the top. Without this, opening Variants from the
  // bottom of Settings (or a favorite from a long Home) lands mid-page.
  $effect(() => {
    const viewName = currentRoute.view;
    if (typeof document === 'undefined' || !viewName) {
      return;
    }
    document.documentElement.scrollTop = 0;
    document.body.scrollTop = 0;
  });

  function goHome(): void {
    if (router.route.view === 'home') {
      return;
    }
    router.goTo('home');
  }

  /**
   * Toggle the master push switch from the header bell. Turning off drops the
   * subscription and clears the shared flag; turning on requires a selected
   * class, then subscribes it and lights the flag so every control agrees.
   */
  async function toggleNotifications(): Promise<void> {
    if (bellOn) {
      pushState = 'busy';
      pushNotice = null;
      const result = await pushDisable();
      if (result.ok) {
        pushState = 'idle';
        settings.setNotificationsEnabled(false);
        pushNotice = 'Уведомления выключены';
      } else {
        pushState = 'on';
        pushNotice = result.error ?? 'Не удалось выключить уведомления';
      }
      return;
    }
    const schoolId = selection.schoolId;
    const name = selection.name;
    if (!schoolId || !name || selection.kind !== 'class') {
      pushNotice = 'Выберите класс, чтобы включить уведомления.';
      return;
    }
    pushState = 'busy';
    pushNotice = null;
    const result = await pushEnable({
      schoolId,
      name,
      kind: 'class',
      quiet: settings.pushQuietHours,
    });
    if (result.ok) {
      pushState = 'on';
      settings.setNotificationsEnabled(true);
    } else {
      pushState = 'idle';
      settings.setNotificationsEnabled(false);
      pushNotice = result.error ?? 'Не удалось включить уведомления';
    }
  }
</script>

<main>
  <header class="app-header">
    <div class="header-row">
      <div class="brand" aria-hidden="true">
        <Icon name="calendar" size={19} strokeWidth={2} />
      </div>
      <div class="header-titles">
        <span class="header-kicker">Расписание</span>
        <h1 class="app-header-title">{selectedSchool?.name ?? 'Расписание'}</h1>
      </div>
      <div class="header-actions">
        {#if pushSupported}
          <button
            type="button"
            class="bell nika-btn nika-btn-light icon-btn"
            class:on={bellOn}
            class:inactive={!hasNotificationTarget}
            aria-label="Уведомления"
            aria-pressed={bellOn}
            disabled={pushState === 'busy'}
            onclick={toggleNotifications}
          >
            <svg class="bell-icon" viewBox="0 0 24 24" aria-hidden="true" focusable="false">
              <path
                class="bell-body"
                d="M18 8a6 6 0 0 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
              <path
                d="M13.73 21a2 2 0 0 1-3.46 0"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
            </svg>
          </button>
        {/if}
        <button
          type="button"
          class="gear nika-btn nika-btn-light icon-btn"
          aria-label="Настройки"
          onclick={() => router.goTo('settings')}
        >
          <Icon name="settings" size={20} />
        </button>
      </div>
    </div>
    {#if selectedSchool?.updated || (showHomepageLink && selectedSchool)}
      <div class="app-header-sub">
        {#if selectedSchool?.updated}
          <span class="app-header-subtitle">Обновлено {selectedSchool.updated}</span>
        {/if}
        {#if showHomepageLink && selectedSchool}
          <a class="site-link" href={selectedSchool.homepage_url}>Школьный сайт</a>
        {/if}
      </div>
    {/if}
    {#if pushNotice}
      <p class="bell-hint" role="status">{pushNotice}</p>
    {/if}
  </header>

  <div class="app-content">
    {#if view === 'settings'}
      <Settings
        {settings}
        {selection}
        {schoolStrikeoutFreeLsn}
        {pushSupported}
        {pushEnable}
        {pushDisable}
        onBack={goHome}
        onOpenVariants={() => router.goTo('variants')}
      />
    {:else if view === 'variants'}
      <Variants {client} {selection} {today} onBack={goHome} />
    {:else if view === 'tools'}
      <Tools {client} {selection} {today} onBack={backToList} />
    {:else if showSchedule}
      <Schedule
        {client}
        {selection}
        {today}
        {favorites}
        {pinnedDate}
        {strikeoutFreeLsn}
        showLessonTime={settings.showLessonTime}
        scheduleView={settings.scheduleView}
        pushQuietHours={settings.pushQuietHours}
        {pushSupported}
        {pushEnable}
        {pushDisable}
        notificationsEnabled={settings.notificationsEnabled}
        onNotificationsChange={(on) => settings.setNotificationsEnabled(on)}
        onOpenDay={openDay}
        onBack={backToList}
        onHome={goHome}
      />
    {:else if view === 'list'}
      <List
        {client}
        {selection}
        {favorites}
        onKindChange={handleKindChange}
        onOpenEntity={openEntity}
        onOpenFreeRooms={() => router.goTo('tools')}
        onBack={goHome}
      />
    {:else}
      <Home
        {client}
        {selection}
        {today}
        {favorites}
        onOpenList={openList}
        onOpenEntity={openEntity}
      />
    {/if}
  </div>

  <nav class="app-nav" aria-label="Основная навигация">
    <a
      class="nav-link"
      class:is-active={navView === 'home'}
      href="/"
      aria-current={navView === 'home' ? 'page' : undefined}
      onclick={(event) => {
        event.preventDefault();
        goHome();
      }}
    >
      <Icon name="home" size={21} />
      <span>Главная</span>
    </a>
    <a
      class="nav-link"
      class:is-active={navView === 'list' || navView === 'tools'}
      href="/list/{selection.kind}"
      aria-current={navView === 'list' || navView === 'tools' ? 'page' : undefined}
      onclick={(event) => {
        event.preventDefault();
        openList(selection.kind);
      }}
    >
      <Icon name="grid" size={21} />
      <span>Разделы</span>
    </a>
    <a
      class="nav-link"
      class:is-active={navView === 'schedule'}
      href="/schedule"
      aria-current={navView === 'schedule' ? 'page' : undefined}
      onclick={(event) => {
        event.preventDefault();
        openSchedule();
      }}
    >
      <Icon name="calendar" size={21} />
      <span>Расписание</span>
    </a>
    <a
      class="nav-link"
      class:is-active={navView === 'settings' || navView === 'variants'}
      href="/settings"
      aria-current={navView === 'settings' || navView === 'variants' ? 'page' : undefined}
      onclick={(event) => {
        event.preventDefault();
        router.goTo('settings');
      }}
    >
      <Icon name="settings" size={21} />
      <span>Настройки</span>
    </a>
  </nav>
</main>

<style>
  main {
    min-height: 100dvh;
    text-align: left;
    padding-bottom: calc(var(--nav-height) + 28px);
  }

  .app-header {
    position: sticky;
    top: 0;
    z-index: 30;
    margin: 0;
    padding: 10px max(16px, env(safe-area-inset-left)) 10px max(16px, env(safe-area-inset-right));
    border-bottom: 1px solid var(--color-border);
    background: color-mix(in srgb, var(--color-surface) 88%, transparent);
    backdrop-filter: blur(18px) saturate(1.25);
    -webkit-backdrop-filter: blur(18px) saturate(1.25);
  }

  .header-row,
  .app-header-sub,
  .bell-hint {
    width: min(100%, var(--page-max));
    margin-inline: auto;
  }

  .header-row {
    display: flex;
    align-items: center;
    gap: 12px;
    min-height: 48px;
  }

  .brand {
    display: grid;
    place-items: center;
    width: 40px;
    height: 40px;
    flex: none;
    border-radius: 13px;
    background: linear-gradient(145deg, var(--color-accent), var(--color-accent-hover));
    color: var(--color-accent-contrast);
    box-shadow: 0 6px 16px color-mix(in srgb, var(--color-accent) 28%, transparent);
  }

  .header-titles {
    flex: 1;
    min-width: 0;
  }

  .header-kicker {
    display: block;
    margin-bottom: 1px;
    color: var(--color-subtle);
    font-size: 0.6875rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    line-height: 1.2;
    text-transform: uppercase;
  }

  .app-header-title {
    margin: 0;
    overflow: hidden;
    color: var(--color-text);
    font-size: clamp(1.0625rem, 2.6vw, 1.25rem);
    font-weight: 750;
    letter-spacing: -0.025em;
    line-height: 1.25;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .header-actions {
    display: flex;
    align-items: center;
    gap: 6px;
    flex: none;
  }

  .icon-btn {
    width: 42px;
    height: 42px;
    min-height: 42px;
    min-width: 42px;
    padding: 0;
    border: 1px solid transparent;
    border-radius: 13px;
    background: transparent;
    box-shadow: none;
    color: var(--color-muted);
  }

  .icon-btn:hover {
    background: var(--color-surface-2);
    color: var(--color-text);
  }

  .bell.on {
    background: var(--color-accent-soft);
    color: var(--color-accent);
  }

  .bell.on .bell-body {
    fill: currentColor;
  }

  .bell.inactive {
    opacity: 0.55;
  }

  .bell:disabled {
    opacity: 0.55;
    cursor: default;
  }

  .bell-icon {
    width: 21px;
    height: 21px;
  }

  .app-header-sub {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 4px 14px;
    padding: 2px 0 0 52px;
    color: var(--color-muted);
    font-size: var(--text-xs);
  }

  .app-header-subtitle {
    font-style: normal;
    font-weight: 500;
  }

  .site-link {
    color: var(--color-accent);
    font-weight: 650;
    text-decoration: none;
  }

  .site-link:hover {
    text-decoration: underline;
  }

  .bell-hint {
    padding: 8px 0 2px 52px;
    color: var(--color-muted);
    font-size: var(--text-xs);
    font-weight: 600;
  }

  .app-content {
    width: min(100%, var(--page-max));
    margin-inline: auto;
    padding: 20px max(16px, env(safe-area-inset-left)) 0 max(16px, env(safe-area-inset-right));
  }

  .app-nav {
    position: fixed;
    right: 50%;
    bottom: max(14px, env(safe-area-inset-bottom));
    z-index: 40;
    display: grid;
    grid-template-columns: repeat(4, minmax(64px, 1fr));
    width: min(calc(100% - 24px), 30rem);
    padding: 6px;
    transform: translateX(50%);
    border: 1px solid color-mix(in srgb, var(--color-border) 80%, transparent);
    border-radius: 22px;
    background: color-mix(in srgb, var(--color-surface) 88%, transparent);
    box-shadow: var(--shadow-md);
    backdrop-filter: blur(20px) saturate(1.3);
    -webkit-backdrop-filter: blur(20px) saturate(1.3);
  }

  .nav-link {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 3px;
    min-height: 52px;
    border-radius: 16px;
    color: var(--color-muted);
    font-size: 0.6875rem;
    font-weight: 650;
    letter-spacing: -0.01em;
    text-decoration: none;
    transition: background-color 0.15s ease, color 0.15s ease;
  }

  .nav-link:hover {
    background: var(--color-surface-2);
    color: var(--color-text);
    text-decoration: none;
  }

  .nav-link.is-active {
    background: var(--color-accent-soft);
    color: var(--color-accent);
  }

  @media (min-width: 720px) {
    .app-header {
      padding-top: 12px;
      padding-bottom: 12px;
    }

    .app-nav {
      grid-template-columns: repeat(4, 1fr);
      width: 27rem;
      padding: 5px;
    }

    .nav-link {
      flex-direction: row;
      gap: 8px;
      min-height: 46px;
      font-size: 0.75rem;
    }
  }
</style>
