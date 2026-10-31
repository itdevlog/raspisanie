<script lang="ts">
  // Per-kind list screen — a clean directory with a compact kind switcher,
  // instant search and a two-step class picker.
  import {
    api as defaultApi,
    selection as defaultSelection,
    favorites as defaultFavorites,
    createAsync,
    groupClassesByGrade,
    parseClassName,
    KIND_PLURAL_LABELS,
    type FavoritesStore,
    type ScheduleApiClient,
    type ScheduleKind,
    type SelectionStore,
  } from '../lib';
  import StateNotice from '../components/StateNotice.svelte';
  import Icon from '../components/Icon.svelte';

  interface Props {
    client?: ScheduleApiClient;
    selection?: SelectionStore;
    favorites?: FavoritesStore;
    /** Return to the landing screen. */
    onBack?: () => void;
    /** Switch the active kind (compact switcher). */
    onKindChange?: (kind: ScheduleKind) => void;
    /** Open a specific entity: select it and jump to its schedule. */
    onOpenEntity?: (kind: ScheduleKind, name: string) => void;
    /** Navigate to the free-rooms screen (offered for the «Кабинеты» kind). */
    onOpenFreeRooms?: () => void;
  }
  let {
    client = defaultApi,
    selection = defaultSelection,
    favorites = defaultFavorites,
    onBack,
    onKindChange,
    onOpenEntity,
    onOpenFreeRooms,
  }: Props = $props();

  /** The three entity kinds, in switcher order. */
  const KINDS: ScheduleKind[] = ['class', 'teacher', 'room'];

  const KIND_LOAD_ERROR: Record<ScheduleKind, string> = {
    class: 'Ошибка загрузки классов',
    teacher: 'Ошибка загрузки учителей',
    room: 'Ошибка загрузки кабинетов',
  };
  const KIND_EMPTY: Record<ScheduleKind, string> = {
    class: 'Классы не найдены',
    teacher: 'Учителя не найдены',
    room: 'Кабинеты не найдены',
  };
  const KIND_EMPTY_DETAIL: Record<ScheduleKind, string> = {
    class: 'У школы нет списка классов.',
    teacher: 'У школы нет списка учителей.',
    room: 'У школы нет списка кабинетов.',
  };
  const KIND_SEARCH_PLACEHOLDER: Record<ScheduleKind, string> = {
    class: 'Номер класса…',
    teacher: 'Фамилия или имя…',
    room: 'Номер кабинета…',
  };

  const KIND_ICON: Record<ScheduleKind, 'graduation' | 'users' | 'door'> = {
    class: 'graduation',
    teacher: 'users',
    room: 'door',
  };

  let query = $state('');
  /** Grade chosen in the two-step class picker (`null` = show the grade strip). */
  let selectedGrade = $state<string | null>(null);

  // Names for the ACTIVE kind within the selected school.
  const listResource = createAsync<string[]>(async () => {
    const schoolId = selection.schoolId;
    if (!schoolId) {
      return [];
    }
    if (selection.kind === 'class') {
      return (await client.getClasses(schoolId)).classes;
    }
    if (selection.kind === 'teacher') {
      return (await client.getTeachers(schoolId)).teachers;
    }
    return (await client.getRooms(schoolId)).rooms;
  });

  const kind = $derived(selection.kind);

  const listKey = $derived(`${selection.schoolId ?? ''}|${selection.kind}`);

  // Load the active kind's list whenever the selected school/kind changes, and
  // drop any stale query/grade so the new section starts from a clean filter.
  $effect(() => {
    void listKey;
    query = '';
    selectedGrade = null;
    if (!selection.schoolId) {
      listResource.reset();
      return;
    }
    void listResource.load();
  });

  function handleQueryInput(event: Event) {
    query = (event.currentTarget as HTMLInputElement).value;
  }

  function openEntity(name: string) {
    onOpenEntity?.(kind, name);
  }

  function removeFavorite(name: string) {
    if (selection.schoolId) {
      favorites.remove(selection.schoolId, kind, name);
    }
  }

  // «Избранное» for the active kind (order mirrors the store's insertion order).
  const favoriteItems = $derived(selection.schoolId ? favorites.list(selection.schoolId, kind) : []);

  const allNames = $derived(listResource.data ?? []);

  const filteredNames = $derived.by(() => {
    const normalized = query.trim().toLowerCase();
    if (!normalized) {
      return allNames;
    }
    return allNames.filter((name) => name.toLowerCase().includes(normalized));
  });

  // Two-step class picker: grades first, then the letters within one grade.
  const gradeGroups = $derived(kind === 'class' ? groupClassesByGrade(allNames) : []);
  const selectedGroup = $derived(
    gradeGroups.find((group) => group.grade === selectedGrade) ?? null,
  );

</script>

{#snippet favoriteRows()}
  <li class="section-label" aria-hidden="true">Избранное</li>
  {#each favoriteItems as favorite (favorite.name)}
    <li class="row-item favorite">
      <button
        type="button"
        class="row row-open"
        class:is-selected={selection.name === favorite.name}
        aria-current={selection.name === favorite.name ? 'true' : undefined}
        onclick={() => openEntity(favorite.name)}
      >
        <span class="row-star" aria-hidden="true"><Icon name="star" size={17} filled /></span>
        <span class="row-name">{favorite.name}</span>
        <Icon name="chevron-right" size={18} />
      </button>
      <button
        type="button"
        class="row-remove"
        aria-label={`Удалить из избранного: ${favorite.name}`}
        onclick={() => removeFavorite(favorite.name)}
      >
        <Icon name="x" size={16} />
      </button>
    </li>
  {/each}
{/snippet}

<section class="list">
  <div class="list-head">
    <button type="button" class="back" aria-label="На главную" onclick={() => onBack?.()}>
      <Icon name="arrow-left" size={19} />
    </button>
    <div class="list-heading">
      <h2>{KIND_PLURAL_LABELS[kind]}</h2>
    </div>
    <span class="counter" aria-hidden="true">{allNames.length || ''}</span>
  </div>

  <div class="kind-switch" role="tablist" aria-label="Разделы">
    {#each KINDS as item (item)}
      <button
        type="button"
        role="tab"
        aria-selected={kind === item}
        class="tab"
        class:is-active={kind === item}
        onclick={() => onKindChange?.(item)}
      >
        <Icon name={KIND_ICON[item]} size={17} />
        <span>{KIND_PLURAL_LABELS[item]}</span>
      </button>
    {/each}
  </div>

  {#if !selection.schoolId}
    <StateNotice tone="muted" title="Выберите школу" detail="Затем выберите нужный раздел." />
  {:else}
    <label class="field">
      <span class="visually-hidden">Поиск</span>
      <span class="search-icon" aria-hidden="true"><Icon name="search" size={19} /></span>
      <input
        type="search"
        placeholder={KIND_SEARCH_PLACEHOLDER[kind]}
        autocomplete="off"
        value={query}
        oninput={handleQueryInput}
      />
    </label>

    {#if listResource.status === 'error'}
      <StateNotice
        tone="error"
        title={KIND_LOAD_ERROR[kind]}
        detail={listResource.error ?? ''}
      />
    {:else if listResource.status === 'loading' || listResource.status === 'idle'}
      <div class="list-skeleton" role="status">
        <span class="visually-hidden">Загрузка…</span>
        {#each [0, 1, 2, 3, 4] as row (row)}
          <span class="skeleton" style={`width: ${72 - row * 7}%`}></span>
        {/each}
      </div>
    {:else if allNames.length === 0}
      <StateNotice tone="muted" title={KIND_EMPTY[kind]} detail={KIND_EMPTY_DETAIL[kind]} />
    {:else if filteredNames.length === 0}
      <p class="empty" role="status">Ничего не найдено</p>
    {:else if kind === 'class' && query === '' && gradeGroups.length > 0}
      {#if favoriteItems.length > 0}
        <ul class="rows">
          {@render favoriteRows()}
        </ul>
      {/if}
      {#if selectedGrade === null}
        <div class="picker-head">
          <h3>Выберите параллель</h3>
          <span>{gradeGroups.length}</span>
        </div>
        <div class="grades" role="group" aria-label="Параллели">
          {#each gradeGroups as group (group.grade)}
            <button
              type="button"
              class="grade"
              aria-label={group.grade}
              onclick={() => (selectedGrade = group.grade)}
            >
              <span class="grade-num">{group.grade}</span>
              <span class="grade-count" aria-hidden="true">{group.classes.length}</span>
            </button>
          {/each}
        </div>
      {:else}
        <div class="picker-head">
          <h3 class="grade-heading">{selectedGrade}</h3>
          <button
            type="button"
            class="grades-reset"
            onclick={() => (selectedGrade = null)}
          >
            Все параллели
          </button>
        </div>
        <div class="letters" role="group" aria-label={`Параллель ${selectedGrade}`}>
          {#each selectedGroup?.classes ?? [] as className (className)}
            <button
              type="button"
              class="letter"
              aria-current={selection.name === className}
              onclick={() => openEntity(className)}
            >
              {parseClassName(className)?.letter || className}
            </button>
          {/each}
        </div>
      {/if}
    {:else}
      <ul class="rows">
        {#if favoriteItems.length > 0}
          {@render favoriteRows()}
        {/if}
        {#each filteredNames as name (name)}
          <li class="row-item">
            <button
              type="button"
              class="row row-open"
              class:is-selected={selection.name === name}
              aria-current={selection.name === name ? 'true' : undefined}
              onclick={() => openEntity(name)}
            >
              <span class="row-avatar" aria-hidden="true">
                {kind === 'room' ? '№' : name.slice(0, 1).toUpperCase()}
              </span>
              <span class="row-name">{name}</span>
              <Icon name="chevron-right" size={18} />
            </button>
          </li>
        {/each}
      </ul>
    {/if}

    {#if kind === 'room'}
      <div class="actions">
        <button
          type="button"
          class="free-rooms"
          onclick={() => onOpenFreeRooms?.()}
        >
          <Icon name="clock" size={18} />
          Свободные кабинеты
          <Icon name="chevron-right" size={17} />
        </button>
      </div>
    {/if}
  {/if}
</section>

<style>
  .list {
    text-align: left;
  }

  .list-head {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 18px;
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
    transition: background-color 0.15s ease;
  }

  .back:hover {
    background: var(--color-surface-2);
  }

  .list-heading {
    flex: 1;
    min-width: 0;
  }

  .list-heading h2 {
    margin-top: 1px;
    font-size: clamp(1.375rem, 3.6vw, 1.75rem);
    font-weight: 800;
    letter-spacing: -0.035em;
  }

  .counter {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-width: 34px;
    height: 34px;
    padding: 0 10px;
    border-radius: var(--radius-pill);
    background: var(--color-surface-3);
    color: var(--color-muted);
    font-size: var(--text-xs);
    font-weight: 700;
  }

  .kind-switch {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 3px;
    margin: 0 0 14px;
    padding: 4px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface-2);
  }

  .tab {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    min-height: 42px;
    padding: 7px 8px;
    border: 0;
    border-radius: 10px;
    background: transparent;
    color: var(--color-muted);
    font-size: var(--text-sm);
    font-weight: 650;
    transition: background-color 0.15s ease, color 0.15s ease,
      box-shadow 0.15s ease;
  }

  .tab:hover {
    color: var(--color-text);
  }

  .tab.is-active {
    background: var(--color-surface);
    color: var(--color-text);
    box-shadow: var(--shadow-xs);
  }

  .field {
    display: flex;
    align-items: center;
    gap: 10px;
    min-height: 50px;
    margin-bottom: 18px;
    padding: 0 14px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface);
    box-shadow: var(--shadow-xs);
    transition: border-color 0.15s ease, box-shadow 0.15s ease;
  }

  .field:focus-within {
    border-color: var(--color-accent);
    box-shadow: 0 0 0 3px var(--color-accent-soft);
  }

  .search-icon {
    color: var(--color-subtle);
  }

  .field input {
    flex: 1;
    min-width: 0;
    min-height: 48px;
    padding: 0;
    border: 0;
    outline: 0;
    background: transparent;
    color: var(--color-text);
    font-size: var(--text-base);
  }

  .field input::placeholder {
    color: var(--color-subtle);
  }

  .field input::-webkit-search-cancel-button {
    cursor: pointer;
  }

  .list-skeleton {
    display: grid;
    gap: 10px;
    padding: 8px 0;
  }

  .skeleton {
    display: block;
    height: 58px;
    border-radius: var(--radius-md);
    background: linear-gradient(
      90deg,
      var(--color-surface-2),
      var(--color-surface-3),
      var(--color-surface-2)
    );
    background-size: 200% 100%;
    animation: shimmer 1.4s ease infinite;
  }

  @keyframes shimmer {
    to {
      background-position: -200% 0;
    }
  }

  .rows {
    display: grid;
    gap: 8px;
  }

  .section-label {
    margin: 8px 2px 2px;
    color: var(--color-subtle);
    font-size: var(--text-xs);
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
  }

  .row-item {
    display: flex;
    align-items: stretch;
    gap: 4px;
  }

  .row {
    display: flex;
    align-items: center;
    gap: 11px;
    flex: 1;
    min-width: 0;
    min-height: 58px;
    padding: 8px 12px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface);
    color: var(--color-text);
    text-align: left;
    box-shadow: var(--shadow-xs);
    transition: border-color 0.15s ease, background-color 0.15s ease;
  }

  .row:hover {
    border-color: var(--color-border-strong);
    background: var(--color-surface-2);
  }

  .row.is-selected {
    border-color: var(--color-accent);
    background: var(--color-accent-soft);
  }

  .row > :global(svg) {
    margin-left: auto;
    color: var(--color-subtle);
  }

  .row-star {
    display: grid;
    place-items: center;
    width: 34px;
    height: 34px;
    flex: none;
    border-radius: 11px;
    background: #fff5dc;
    color: #e0a117;
  }

  :global([data-theme='dark']) .row-star,
  :global([data-skin='dark']) .row-star,
  :global([data-skin='youth']) .row-star {
    background: #3a3118;
    color: #f8c95b;
  }

  .row-avatar {
    display: grid;
    place-items: center;
    width: 34px;
    height: 34px;
    flex: none;
    border-radius: 11px;
    background: var(--color-surface-2);
    color: var(--color-muted);
    font-size: var(--text-xs);
    font-weight: 700;
  }

  .row-name {
    flex: 1;
    min-width: 0;
    overflow: hidden;
    font-size: var(--text-base);
    font-weight: 600;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .row-remove {
    display: grid;
    place-items: center;
    width: 42px;
    flex: none;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface);
    color: var(--color-subtle);
    transition: background-color 0.15s ease, color 0.15s ease;
  }

  .row-remove:hover {
    background: var(--color-cancel-soft);
    color: var(--color-cancel);
  }

  .picker-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    margin: 4px 2px 12px;
  }

  .picker-head h3 {
    font-size: var(--text-lg);
    font-weight: 750;
  }

  .picker-head > span {
    color: var(--color-subtle);
    font-size: var(--text-xs);
    font-weight: 650;
  }

  .grades {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(68px, 1fr));
    gap: 8px;
    margin: 0 0 20px;
  }

  .grade {
    display: flex;
    align-items: baseline;
    justify-content: center;
    gap: 5px;
    min-height: 58px;
    padding: 10px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface);
    color: var(--color-text);
    box-shadow: var(--shadow-xs);
    transition: border-color 0.15s ease, background-color 0.15s ease;
  }

  .grade:hover {
    border-color: var(--color-accent);
    background: var(--color-accent-soft);
  }

  .grade-num {
    font-size: var(--text-xl);
    font-weight: 750;
    letter-spacing: -0.03em;
  }

  .grade-count {
    color: var(--color-subtle);
    font-size: 0.6875rem;
    font-weight: 650;
  }

  .letters {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin: 0 0 20px;
  }

  .letter {
    display: grid;
    place-items: center;
    min-width: 52px;
    min-height: 52px;
    padding: 8px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface);
    color: var(--color-text);
    font-size: var(--text-lg);
    font-weight: 700;
    box-shadow: var(--shadow-xs);
  }

  .letter:hover {
    border-color: var(--color-accent);
  }

  .letter[aria-current='true'] {
    border-color: var(--color-accent);
    background: var(--color-accent);
    color: var(--color-accent-contrast);
  }

  .grades-reset {
    min-height: 34px;
    padding: 5px 10px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-pill);
    background: var(--color-surface);
    color: var(--color-muted);
    font-size: var(--text-xs);
    font-weight: 650;
  }

  .grades-reset:hover {
    border-color: var(--color-border-strong);
    color: var(--color-text);
  }

  .actions {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin: 18px 0 6px;
  }

  .free-rooms {
    display: flex;
    align-items: center;
    gap: 9px;
    width: 100%;
    min-height: 54px;
    padding: 10px 14px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    background: var(--color-surface);
    color: var(--color-text);
    font-size: var(--text-sm);
    font-weight: 650;
    box-shadow: var(--shadow-xs);
  }

  .free-rooms:hover {
    border-color: var(--color-accent);
    background: var(--color-surface-2);
  }

  .free-rooms > :global(svg:first-child) {
    color: var(--color-free);
  }

  .free-rooms > :global(svg:last-child) {
    margin-left: auto;
    color: var(--color-subtle);
  }

  .empty {
    padding: 24px 0;
    color: var(--color-muted);
    text-align: center;
  }

  [role='status'] {
    color: var(--color-muted);
  }

  @media (min-width: 640px) {
    .grades {
      grid-template-columns: repeat(auto-fill, minmax(84px, 1fr));
    }
  }
</style>
