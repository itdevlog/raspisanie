<script lang="ts">
  // Settings screen (gear in the app header).
  import {
    selection as defaultSelection,
    settings as defaultSettings,
    buildShareUrl,
    enablePush,
    disablePush,
    getPermission,
    supportsServiceWorker,
    ACCENT_LABELS,
    DEFAULT_KIND_LABELS,
    DUAL_THEME_SKINS,
    FONT_LABELS,
    SCHEDULE_VIEW_LABELS,
    SKIN_LABELS,
    THEME_LABELS,
    type Accent,
    type DefaultKind,
    type FontSize,
    type PushResult,
    type ScheduleView,
    type SelectionStore,
    type SettingsStore,
    type Skin,
    type ThemeMode,
  } from '../lib';
  import StateNotice from '../components/StateNotice.svelte';
  import Icon from '../components/Icon.svelte';
  import { untrack } from 'svelte';

  interface Props {
    settings?: SettingsStore;
    selection?: SelectionStore;
    /** Return to the landing screen. */
    onBack?: () => void;
    /** Open the read-only schedule layout comparison (`/variants`). */
    onOpenVariants?: () => void;
    /**
     * School `STRIKEOUT_FREE_LSN` value, used as the strike-through checkbox's
     * state while the user has no explicit override (`null`).
     */
    schoolStrikeoutFreeLsn?: boolean;
    /** Browser origin used when building the push share link; defaults to `location`. */
    origin?: string;
    /** Injectable push opt-in (tests); defaults to the real {@link enablePush}. */
    pushEnable?: typeof enablePush;
    /** Injectable push opt-out (tests); defaults to the real {@link disablePush}. */
    pushDisable?: typeof disablePush;
    /** Test seam: force whether Web Push UI is available. */
    pushSupported?: boolean;
    /** Test seam: start with notifications already enabled. */
    pushInitiallyOn?: boolean;
    /** Clear the offline schedule cache; defaults to the Cache Storage API. */
    clearCache?: () => Promise<void>;
  }
  let {
    settings = defaultSettings,
    selection = defaultSelection,
    onBack,
    onOpenVariants,
    schoolStrikeoutFreeLsn = true,
    origin = typeof window === 'undefined' ? '' : window.location.origin,
    pushEnable = enablePush,
    pushDisable = disablePush,
    pushSupported = undefined,
    pushInitiallyOn = false,
    clearCache = defaultClearCache,
  }: Props = $props();

  const SKINS: Skin[] = ['classic', 'minimal', 'dark', 'contrast', 'youth'];
  const THEMES: ThemeMode[] = ['system', 'light', 'dark'];
  /** Skins that pin `color-scheme: dark` in `app.css` (so «Режим» cannot apply). */
  const FIXED_DARK_SKINS: Skin[] = ['dark', 'youth'];
  const ACCENTS: Accent[] = ['blue', 'green', 'purple'];
  const FONTS: FontSize[] = ['normal', 'large'];
  const DEFAULT_KINDS: DefaultKind[] = ['class', 'teacher'];
  const SCHEDULE_VIEWS: ScheduleView[] = ['cards', 'table', 'timeline', 'nownext'];

  let pushState = $state<'idle' | 'busy' | 'on'>(untrack(() => pushInitiallyOn) ? 'on' : 'idle');
  let pushNotice = $state<string | null>(null);
  let cacheNotice = $state<string | null>(null);
  let resetNotice = $state<string | null>(null);

  // Keep `<html>` in sync while this screen is open (the shell also applies on
  // every settings change, so this is belt-and-braces for standalone use).
  $effect(() => {
    settings.apply();
  });

  const strikeoutChecked = $derived(settings.strikeoutFreeLsn ?? schoolStrikeoutFreeLsn);

  const canUsePush = $derived(
    pushSupported ??
      (supportsServiceWorker() && (typeof window === 'undefined' || 'Notification' in window)),
  );
  const isPushOn = $derived(
    (settings.notificationsEnabled ?? true) &&
      (pushState === 'on' || getPermission() === 'granted'),
  );
  /** Push is class-only (MVP) and needs a saved class name. */
  const savedClass = $derived(
    selection.schoolId !== null && selection.kind === 'class' && selection.name !== null,
  );

  function defaultClearCache(): Promise<void> {
    if (typeof caches === 'undefined') {
      return Promise.resolve();
    }
    return caches.keys().then(async (keys) => {
      await Promise.all(keys.map((key) => caches.delete(key)));
    });
  }

  function handleSkinChange(event: Event) {
    settings.setSkin((event.currentTarget as HTMLInputElement).value as Skin);
  }
  function handleThemeChange(event: Event) {
    settings.setTheme((event.currentTarget as HTMLInputElement).value as ThemeMode);
  }
  function handleAccentChange(event: Event) {
    settings.setAccent((event.currentTarget as HTMLInputElement).value as Accent);
  }
  function handleFontChange(event: Event) {
    settings.setFontSize((event.currentTarget as HTMLInputElement).value as FontSize);
  }
  function handleDefaultKindChange(event: Event) {
    settings.setDefaultKind((event.currentTarget as HTMLInputElement).value as DefaultKind);
  }
  function handleStrikeoutChange(event: Event) {
    settings.setStrikeoutFreeLsn((event.currentTarget as HTMLInputElement).checked);
  }
  function handleShowLessonTimeChange(event: Event) {
    settings.setShowLessonTime((event.currentTarget as HTMLInputElement).checked);
  }
  function handleScheduleViewChange(event: Event) {
    settings.setScheduleView((event.currentTarget as HTMLInputElement).value as ScheduleView);
  }

  function handleReset() {
    settings.reset();
    resetNotice = 'Настройки сброшены';
  }

  async function handleClearCache() {
    cacheNotice = null;
    try {
      await clearCache();
      cacheNotice = 'Кэш расписания очищен';
    } catch {
      cacheNotice = 'Не удалось очистить кэш';
    }
  }

  async function handleEnablePush() {
    const schoolId = selection.schoolId;
    const name = selection.name;
    if (!schoolId || !name) {
      pushNotice = 'Сначала выберите класс';
      return;
    }
    pushState = 'busy';
    pushNotice = null;
    const url = buildShareUrl(origin, schoolId, 'class', name, null);
    const result: PushResult = await pushEnable({
      schoolId,
      name,
      kind: 'class',
      url,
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

  /**
   * «Не беспокоить ночью». Persist the preference; if push is already on,
   * re-upsert the existing browser subscription with the new `quiet` value.
   */
  async function handlePushQuietChange(event: Event) {
    const quiet = (event.currentTarget as HTMLInputElement).checked;
    settings.setPushQuietHours(quiet);
    if (!isPushOn) {
      return;
    }
    const schoolId = selection.schoolId;
    const name = selection.name;
    if (!schoolId || !name) {
      return;
    }
    pushNotice = null;
    const url = buildShareUrl(origin, schoolId, 'class', name, null);
    const result: PushResult = await pushEnable({ schoolId, name, kind: 'class', url, quiet });
    if (!result.ok) {
      pushNotice = result.error ?? 'Не удалось сохранить настройку';
    }
  }

  async function handleDisablePush() {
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
  }
</script>

<section class="settings">
  <div class="settings-head">
    <button type="button" class="back" aria-label="На главную" onclick={() => onBack?.()}>
      <Icon name="arrow-left" size={19} />
    </button>
    <div>
      <h2>Настройки</h2>
    </div>
  </div>

  <fieldset>
    <legend><span class="legend-icon"><Icon name="sparkles" size={17} /></span>Оформление</legend>

    <div class="group" role="radiogroup" aria-label="Стиль оформления">
      <span class="group-label">Стиль</span>
      <div class="choices">
        {#each SKINS as skin (skin)}
          <label class="choice">
            <input
              type="radio"
              name="skin"
              value={skin}
              checked={settings.skin === skin}
              onchange={handleSkinChange}
            />
            <span class="choice-dot skin-{skin}" aria-hidden="true"></span>
            <span>{SKIN_LABELS[skin]}</span>
          </label>
        {/each}
      </div>
    </div>

    <div class="group" role="radiogroup" aria-label="Светлый или тёмный режим">
      <span class="group-label">Режим</span>
      <div class="choices">
        {#each THEMES as theme (theme)}
          <label class="choice">
            <input
              type="radio"
              name="theme"
              value={theme}
              checked={settings.theme === theme}
              onchange={handleThemeChange}
            />
            <span>{THEME_LABELS[theme]}</span>
          </label>
        {/each}
      </div>
    </div>

    {#if !DUAL_THEME_SKINS.includes(settings.skin)}
      <p class="hint" role="note">
        Этот стиль всегда {FIXED_DARK_SKINS.includes(settings.skin) ? 'тёмный' : 'светлый'} — «Режим»
        на него не влияет.
      </p>
    {/if}

    <div class="group" role="radiogroup" aria-label="Цвет акцента">
      <span class="group-label">Цвет</span>
      <div class="choices">
        {#each ACCENTS as accent (accent)}
          <label class="choice">
            <input
              type="radio"
              name="accent"
              value={accent}
              checked={settings.accent === accent}
              onchange={handleAccentChange}
            />
            <span class="accent-dot accent-{accent}" aria-hidden="true"></span>
            <span>{ACCENT_LABELS[accent]}</span>
          </label>
        {/each}
      </div>
    </div>

    <div class="group" role="radiogroup" aria-label="Размер шрифта">
      <span class="group-label">Шрифт</span>
      <div class="choices">
        {#each FONTS as font (font)}
          <label class="choice">
            <input
              type="radio"
              name="font"
              value={font}
              checked={settings.fontSize === font}
              onchange={handleFontChange}
            />
            <span>{FONT_LABELS[font]}</span>
          </label>
        {/each}
      </div>
    </div>
  </fieldset>

  <fieldset>
    <legend><span class="legend-icon"><Icon name="calendar" size={17} /></span>Вид расписания</legend>

    <div class="group" role="radiogroup" aria-label="Вид расписания">
      <span class="group-label">Оформление дня</span>
      <div class="choices">
        {#each SCHEDULE_VIEWS as view (view)}
          <label class="choice">
            <input
              type="radio"
              name="schedule-view"
              value={view}
              checked={settings.scheduleView === view}
              onchange={handleScheduleViewChange}
            />
            <span>{SCHEDULE_VIEW_LABELS[view]}</span>
          </label>
        {/each}
      </div>
    </div>

    <p class="hint" role="note">
      Так выглядит расписание дня. Другой формат — из сравнения вариантов ниже.
    </p>
  </fieldset>

  <fieldset>
    <legend><span class="legend-icon"><Icon name="grid" size={17} /></span>Поведение</legend>

    <div class="group" role="radiogroup" aria-label="Раздел по умолчанию">
      <span class="group-label">Раздел по умолчанию</span>
      <div class="choices">
        {#each DEFAULT_KINDS as kind (kind)}
          <label class="choice">
            <input
              type="radio"
              name="default-kind"
              value={kind}
              checked={settings.defaultKind === kind}
              onchange={handleDefaultKindChange}
            />
            <span>{DEFAULT_KIND_LABELS[kind]}</span>
          </label>
        {/each}
      </div>
    </div>

    <div class="switches">
      <label class="toggle">
        <input type="checkbox" checked={strikeoutChecked} onchange={handleStrikeoutChange} />
        <span class="switch" aria-hidden="true"></span>
        <span>Зачёркивать свободные уроки</span>
      </label>

      <label class="toggle">
        <input
          type="checkbox"
          checked={settings.showLessonTime}
          onchange={handleShowLessonTimeChange}
        />
        <span class="switch" aria-hidden="true"></span>
        <span>Показывать номер урока и время</span>
      </label>
    </div>
  </fieldset>

  <fieldset>
    <legend><span class="legend-icon"><Icon name="send" size={17} /></span>Уведомления</legend>
    {#if canUsePush}
      <button
        type="button"
        class="push"
        class:is-on={isPushOn}
        disabled={pushState === 'busy' || (!isPushOn && !savedClass)}
        onclick={isPushOn ? handleDisablePush : handleEnablePush}
      >
        <Icon name={isPushOn ? 'check' : 'send'} size={18} />
        {isPushOn ? 'Выключить уведомления' : 'Включить уведомления'}
      </button>
      {#if !isPushOn && !savedClass}
        <p class="hint" role="status">Выберите класс, чтобы включить уведомления.</p>
      {/if}
      <label class="toggle toggle-spaced">
        <input type="checkbox" checked={settings.pushQuietHours} onchange={handlePushQuietChange} />
        <span class="switch" aria-hidden="true"></span>
        <span>🌙 Не беспокоить ночью (22:00–07:00)</span>
      </label>
      {#if pushNotice}
        <p class="hint" role="status">{pushNotice}</p>
      {/if}
    {:else}
      <StateNotice
        tone="muted"
        title="Уведомления недоступны"
        detail="Браузер не поддерживает Web Push."
      />
    {/if}
  </fieldset>

  <fieldset>
    <legend><span class="legend-icon"><Icon name="settings" size={17} /></span>Прочее</legend>
    <div class="actions">
      <button type="button" class="reset" onclick={handleReset}>
        <Icon name="refresh" size={17} />
        Сбросить настройки
      </button>
      <button type="button" class="clear-cache" onclick={handleClearCache}>
        <Icon name="trash" size={17} />
        Очистить кэш расписания
      </button>
      <button type="button" class="variants" onclick={() => onOpenVariants?.()}>
        <Icon name="grid" size={17} />
        Показать варианты расписания
        <Icon name="chevron-right" size={17} />
      </button>
    </div>
    {#if resetNotice}
      <p class="hint" role="status">{resetNotice}</p>
    {/if}
    {#if cacheNotice}
      <p class="hint" role="status">{cacheNotice}</p>
    {/if}
  </fieldset>

  <p class="version">Расписание · {new Date().getFullYear()}</p>
</section>

<style>
  .settings {
    text-align: left;
  }

  .settings-head {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 20px;
  }

  .back {
    display: grid;
    place-items: center;
    width: 42px;
    height: 42px;
    flex: none;
    border: 1px solid var(--color-border);
    border-radius: 13px;
    background: var(--color-surface);
    color: var(--color-text);
    box-shadow: var(--shadow-xs);
  }

  .back:hover {
    background: var(--color-surface-2);
  }

  .settings-head h2 {
    margin-top: 1px;
    font-size: clamp(1.375rem, 3.6vw, 1.75rem);
    font-weight: 800;
    letter-spacing: -0.035em;
  }

  fieldset {
    min-width: 0;
    margin: 0 0 14px;
    padding: 0;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    background: var(--color-surface);
    box-shadow: var(--shadow-xs);
  }

  legend {
    display: flex;
    align-items: center;
    gap: 8px;
    width: 100%;
    padding: 18px 18px 0;
    color: var(--color-text);
    font-size: var(--text-lg);
    font-weight: 750;
    letter-spacing: -0.02em;
  }

  .legend-icon {
    display: grid;
    place-items: center;
    width: 30px;
    height: 30px;
    border-radius: 9px;
    background: var(--color-accent-soft);
    color: var(--color-accent);
  }

  .group {
    padding: 16px 18px 4px;
  }

  .group + .group {
    padding-top: 12px;
  }

  .group-label {
    display: block;
    margin-bottom: 8px;
    color: var(--color-muted);
    font-size: var(--text-xs);
    font-weight: 650;
  }

  .choices {
    display: flex;
    flex-wrap: wrap;
    gap: 7px;
  }

  .choice {
    position: relative;
    display: inline-flex;
    align-items: center;
    gap: 7px;
    min-height: 40px;
    padding: 7px 12px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-sm);
    background: var(--color-surface);
    color: var(--color-muted);
    font-size: var(--text-sm);
    font-weight: 600;
    cursor: pointer;
    transition: border-color 0.15s ease, background-color 0.15s ease,
      color 0.15s ease;
  }

  .choice:hover {
    border-color: var(--color-border-strong);
    color: var(--color-text);
  }

  .choice input {
    position: absolute;
    width: 1px;
    height: 1px;
    opacity: 0;
    pointer-events: none;
  }

  .choice:has(input:checked) {
    border-color: var(--color-accent);
    background: var(--color-accent-soft);
    color: var(--color-accent);
    box-shadow: inset 0 0 0 1px var(--color-accent);
  }

  .choice:has(input:focus-visible) {
    outline: 2px solid var(--color-accent);
    outline-offset: 2px;
  }

  .choice-dot {
    width: 13px;
    height: 13px;
    flex: none;
    border: 1px solid var(--color-border-strong);
    border-radius: 50%;
  }

  .skin-classic {
    background: linear-gradient(135deg, #ffffff 50%, #365df0 50%);
  }

  .skin-minimal {
    background: linear-gradient(135deg, #ffffff 50%, #c7ccd6 50%);
  }

  .skin-dark {
    background: linear-gradient(135deg, #151a23 50%, #7f8a9c 50%);
  }

  .skin-contrast {
    background: linear-gradient(135deg, #000000 50%, #ffff00 50%);
  }

  .skin-youth {
    background: linear-gradient(135deg, #171b30 50%, #8b7bff 50%);
  }

  .accent-dot {
    width: 13px;
    height: 13px;
    flex: none;
    border-radius: 50%;
  }

  .accent-blue {
    background: #365df0;
  }

  .accent-green {
    background: #0f8a4b;
  }

  .accent-purple {
    background: #7c3aed;
  }

  .switches {
    display: grid;
    gap: 2px;
    padding: 8px 18px 14px;
  }

  .toggle {
    position: relative;
    display: flex;
    align-items: center;
    gap: 12px;
    min-height: 48px;
    padding: 6px 0;
    color: var(--color-text);
    font-size: var(--text-sm);
    font-weight: 550;
    cursor: pointer;
  }

  .toggle-spaced {
    margin: 8px 18px 6px;
    border-top: 1px solid var(--color-border);
    padding-top: 12px;
  }

  .toggle input {
    position: absolute;
    width: 1px;
    height: 1px;
    opacity: 0;
    pointer-events: none;
  }

  .switch {
    position: relative;
    width: 42px;
    height: 25px;
    flex: none;
    border-radius: var(--radius-pill);
    background: var(--color-track);
    transition: background-color 0.18s ease;
  }

  .switch::after {
    content: '';
    position: absolute;
    top: 3px;
    left: 3px;
    width: 19px;
    height: 19px;
    border-radius: 50%;
    background: #ffffff;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.22);
    transition: transform 0.18s ease;
  }

  .toggle input:checked + .switch {
    background: var(--color-accent);
  }

  .toggle input:checked + .switch::after {
    transform: translateX(17px);
  }

  .toggle input:focus-visible + .switch {
    outline: 2px solid var(--color-accent);
    outline-offset: 2px;
  }

  .hint {
    margin: 0;
    padding: 0 18px 14px;
    color: var(--color-muted);
    font-size: var(--text-xs);
    line-height: 1.45;
  }

  .group .hint {
    padding: 0;
  }

  .push {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    width: calc(100% - 36px);
    min-height: 46px;
    margin: 16px 18px 4px;
    border: 1px solid transparent;
    border-radius: var(--radius-sm);
    background: var(--color-accent);
    color: var(--color-accent-contrast);
    font-size: var(--text-sm);
    font-weight: 700;
    transition: opacity 0.15s ease, background-color 0.15s ease;
  }

  .push:hover {
    background: var(--color-accent-hover);
  }

  .push.is-on {
    border-color: var(--color-border);
    background: var(--color-surface-2);
    color: var(--color-text);
  }

  .push:disabled {
    opacity: 0.5;
    cursor: default;
  }

  .actions {
    display: grid;
    gap: 7px;
    padding: 16px 18px 14px;
  }

  .actions button {
    display: flex;
    align-items: center;
    gap: 10px;
    min-height: 48px;
    padding: 9px 12px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-sm);
    background: var(--color-surface);
    color: var(--color-text);
    font-size: var(--text-sm);
    font-weight: 600;
    text-align: left;
    transition: background-color 0.15s ease, border-color 0.15s ease;
  }

  .actions button:hover {
    border-color: var(--color-border-strong);
    background: var(--color-surface-2);
  }

  .actions button > :global(svg:first-child) {
    color: var(--color-muted);
  }

  .actions button > :global(svg:last-child) {
    margin-left: auto;
    color: var(--color-subtle);
  }

  .actions .clear-cache {
    color: var(--color-cancel);
  }

  .actions .clear-cache > :global(svg:first-child) {
    color: var(--color-cancel);
  }

  .version {
    margin: 8px 0 0;
    color: var(--color-subtle);
    font-size: var(--text-xs);
    text-align: center;
  }

  @media (min-width: 720px) {
    .settings {
      max-width: var(--content-max);
      margin-inline: auto;
    }

    .actions {
      grid-template-columns: repeat(2, 1fr);
    }

    .actions .variants {
      grid-column: 1 / -1;
    }
  }
</style>
