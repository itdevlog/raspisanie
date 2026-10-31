<script lang="ts">
  // Landing screen — a calm dashboard for the selected school.
  import {
    api as defaultApi,
    selection as defaultSelection,
    serverToday as defaultToday,
    favorites as defaultFavorites,
    createAsync,
    KIND_LABELS,
    type Favorite,
    type FavoritesStore,
    type ScheduleApiClient,
    type ScheduleKind,
    type School,
    type SchoolsResponse,
    type SelectionStore,
    type TodayStore,
  } from '../lib';
  import FavoriteSummary from '../components/FavoriteSummary.svelte';
  import StateNotice from '../components/StateNotice.svelte';
  import Icon from '../components/Icon.svelte';

  interface Props {
    client?: ScheduleApiClient;
    selection?: SelectionStore;
    today?: TodayStore;
    favorites?: FavoritesStore;
    /** Open the per-kind list screen for `kind`. */
    onOpenList?: (kind: ScheduleKind) => void;
    /** Open a specific entity: select it and jump to its schedule. */
    onOpenEntity?: (kind: ScheduleKind, name: string) => void;
  }
  let {
    client = defaultApi,
    selection = defaultSelection,
    today = defaultToday,
    favorites = defaultFavorites,
    onOpenList,
    onOpenEntity,
  }: Props = $props();

  const schoolsResource = createAsync<SchoolsResponse>(async () => {
    const response = await client.getSchools();
    // Adopt the server's today in the same round-trip.
    today.adopt(response.today);
    return response;
  });

  $effect(() => {
    void schoolsResource.load();
  });

  function handleSchoolChange(schoolId: string) {
    selection.selectSchool(schoolId);
  }

  /**
   * Short label for a school's quick-select button: the first run of digits in
   * the name («МАОУ СОШ №16» → `16`), falling back to the id suffix
   * (`school_16` → `16`) when the name carries no number.
   */
  function schoolNumber(school: School): string {
    const fromName = school.name.match(/\d+/);
    if (fromName) {
      return fromName[0];
    }
    const fromId = school.id.match(/(\d+)$/);
    return fromId ? fromId[1] : school.id;
  }

  /** One quick-select button per school, in the order the API returns them. */
  const schoolChoices = $derived(
    (schoolsResource.data?.schools ?? []).map((school) => ({
      id: school.id,
      name: school.name,
      label: schoolNumber(school),
    })),
  );

  const selectedSchool = $derived(
    schoolsResource.data?.schools.find((school) => school.id === selection.schoolId) ?? null,
  );

  // Favorites of every kind for the selected school (insertion order).
  const favoriteItems = $derived(
    selection.schoolId ? favorites.list(selection.schoolId) : ([] as Favorite[]),
  );

  function removeFavorite(kind: ScheduleKind, name: string) {
    if (selection.schoolId) {
      favorites.remove(selection.schoolId, kind, name);
    }
  }

  const sections = [
    { kind: 'class' as const, label: 'Классы', icon: 'graduation' as const, hint: 'По параллелям' },
    { kind: 'teacher' as const, label: 'Учителя', icon: 'users' as const, hint: 'По алфавиту' },
    { kind: 'room' as const, label: 'Кабинеты', icon: 'door' as const, hint: 'По номерам' },
  ];
</script>

<section class="home">
  {#if schoolsResource.status === 'error'}
    <StateNotice tone="error" title="Ошибка загрузки школ" detail={schoolsResource.error ?? ''} />
  {:else if schoolsResource.status === 'loading' || schoolsResource.status === 'idle'}
    <div class="loading-card" role="status">
      <span class="visually-hidden">Загрузка…</span>
      <span class="skeleton skeleton-title"></span>
      <span class="skeleton skeleton-line"></span>
    </div>
  {:else if schoolsResource.data}
    <div class="intro">
      <p class="eyebrow">{today.today ? `Сегодня, ${today.today}` : 'Сегодня'}</p>
      <h2 class="intro-title">Ваше расписание</h2>
      <p class="intro-sub">
        {#if selectedSchool}
          Быстрый доступ к урокам, учителям и кабинетам
        {:else}
          Выберите школу, чтобы начать
        {/if}
      </p>
    </div>

    {#if schoolChoices.length > 0}
      <nav class="school-quick" aria-label="Быстрый выбор школы">
        {#each schoolChoices as choice (choice.id)}
          <button
            type="button"
            class="school-number"
            class:is-active={choice.id === selection.schoolId}
            aria-pressed={choice.id === selection.schoolId}
            title={choice.name}
            onclick={() => handleSchoolChange(choice.id)}
          >
            {choice.label}
          </button>
        {/each}
      </nav>
    {/if}

    {#if selectedSchool?.city}
      <p class="school-city">{selectedSchool.city}</p>
    {/if}

    {#if !selection.schoolId}
      <StateNotice tone="muted" title="Выберите школу" detail="Затем выберите нужный раздел." />
    {:else}
      {#if favoriteItems.length > 0}
        <section class="favorites" aria-labelledby="favorites-heading">
          <div class="section-head">
            <h3 id="favorites-heading">Избранное</h3>
            <span class="count">{favoriteItems.length}</span>
          </div>
          <ul class="favorite-list">
            {#each favoriteItems as favorite (favorite.kind + '|' + favorite.name)}
              <li class="favorite-card">
                <div class="favorite-header">
                  <button
                    type="button"
                    class="favorite-open"
                    aria-label={`Открыть расписание: ${favorite.name}`}
                    onclick={() => onOpenEntity?.(favorite.kind, favorite.name)}
                  >
                    <span class="favorite-icon" aria-hidden="true">
                      <Icon name="star" size={18} filled />
                    </span>
                    <span class="favorite-name">{favorite.name}</span>
                    <span class="favorite-kind">{KIND_LABELS[favorite.kind]}</span>
                    <Icon name="chevron-right" size={18} />
                  </button>
                  <button
                    type="button"
                    class="favorite-remove"
                    aria-label={`Удалить из избранного: ${favorite.name}`}
                    onclick={() => removeFavorite(favorite.kind, favorite.name)}
                  >
                    <Icon name="x" size={17} />
                  </button>
                </div>
                <FavoriteSummary
                  {client}
                  schoolId={favorite.schoolId}
                  kind={favorite.kind}
                  name={favorite.name}
                  today={today.today}
                />
              </li>
            {/each}
          </ul>
        </section>
      {/if}

      <nav class="sections" aria-label="Разделы">
        {#each sections as section (section.kind)}
          <button
            type="button"
            class="section-btn"
            data-section={section.kind}
            aria-label={section.label}
            onclick={() => onOpenList?.(section.kind)}
          >
            <span class="section-icon" aria-hidden="true">
              <Icon name={section.icon} size={22} />
            </span>
            <span class="section-copy">
              <span class="section-label">{section.label}</span>
              <span class="section-hint">{section.hint}</span>
            </span>
            <Icon name="chevron-right" size={18} />
          </button>
        {/each}
      </nav>
    {/if}
  {/if}
</section>

<style>
  .home {
    text-align: left;
  }

  .intro {
    margin: 2px 0 18px;
  }

  .intro-title {
    margin-top: 4px;
    font-size: clamp(1.5rem, 4vw, 2rem);
    font-weight: 800;
    letter-spacing: -0.04em;
  }

  .intro-sub {
    margin-top: 4px;
    color: var(--color-muted);
    font-size: var(--text-sm);
  }

  .loading-card {
    display: grid;
    gap: 12px;
    padding: 22px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    background: var(--color-surface);
  }

  .skeleton {
    display: block;
    height: 16px;
    border-radius: 8px;
    background: linear-gradient(
      90deg,
      var(--color-surface-2),
      var(--color-surface-3),
      var(--color-surface-2)
    );
    background-size: 200% 100%;
    animation: shimmer 1.4s ease infinite;
  }

  .skeleton-title {
    width: 42%;
    height: 24px;
  }

  .skeleton-line {
    width: 72%;
  }

  @keyframes shimmer {
    to {
      background-position: -200% 0;
    }
  }

  .school-quick {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin: 0 0 12px;
    padding: 10px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    background: var(--color-surface);
    box-shadow: var(--shadow-xs);
  }

  .school-number {
    min-width: 44px;
    min-height: 40px;
    padding: 8px 14px;
    border: 1px solid var(--color-border);
    border-radius: 12px;
    background: var(--color-surface-2);
    color: var(--color-text);
    font-size: var(--text-sm);
    font-weight: 700;
    transition: background-color 0.15s ease, border-color 0.15s ease,
      color 0.15s ease;
  }

  .school-number:hover {
    border-color: var(--color-border-strong);
    background: var(--color-surface-3);
  }

  .school-number.is-active {
    border-color: var(--color-accent);
    background: var(--color-accent);
    color: var(--color-accent-contrast);
    box-shadow: 0 5px 14px color-mix(in srgb, var(--color-accent) 25%, transparent);
  }

  .school-city {
    margin: 0 0 22px;
    padding-left: 2px;
    color: var(--color-muted);
    font-size: var(--text-sm);
  }

  .section-head {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 10px;
  }

  .section-head h3 {
    font-size: var(--text-lg);
    font-weight: 750;
  }

  .count {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-width: 22px;
    height: 22px;
    padding: 0 7px;
    border-radius: var(--radius-pill);
    background: var(--color-surface-3);
    color: var(--color-muted);
    font-size: 0.6875rem;
    font-weight: 700;
  }

  .favorites {
    margin-bottom: 24px;
  }

  .favorite-list {
    display: grid;
    gap: 10px;
  }

  .favorite-card {
    overflow: hidden;
    padding: 6px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    background: var(--color-surface);
    box-shadow: var(--shadow-xs);
  }

  .favorite-header {
    display: flex;
    align-items: center;
    gap: 4px;
  }

  .favorite-open {
    display: flex;
    align-items: center;
    gap: 10px;
    flex: 1;
    min-width: 0;
    min-height: 44px;
    padding: 7px 8px;
    border: 0;
    border-radius: 12px;
    background: transparent;
    color: var(--color-text);
    text-align: left;
    transition: background-color 0.15s ease;
  }

  .favorite-open:hover {
    background: var(--color-surface-2);
  }

  .favorite-icon {
    display: grid;
    place-items: center;
    width: 34px;
    height: 34px;
    flex: none;
    border-radius: 11px;
    background: #fff5dc;
    color: #e0a117;
  }

  :global([data-theme='dark']) .favorite-icon,
  :global([data-skin='dark']) .favorite-icon,
  :global([data-skin='youth']) .favorite-icon {
    background: #3a3118;
    color: #f8c95b;
  }

  .favorite-name {
    flex: 1;
    min-width: 0;
    overflow: hidden;
    font-size: var(--text-base);
    font-weight: 700;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .favorite-kind {
    flex: none;
    color: var(--color-subtle);
    font-size: var(--text-xs);
    font-weight: 600;
  }

  .favorite-remove {
    display: grid;
    place-items: center;
    width: 40px;
    height: 40px;
    flex: none;
    border: 0;
    border-radius: 12px;
    background: transparent;
    color: var(--color-subtle);
    transition: background-color 0.15s ease, color 0.15s ease;
  }

  .favorite-remove:hover {
    background: var(--color-cancel-soft);
    color: var(--color-cancel);
  }

  .sections {
    display: grid;
    gap: 10px;
    margin: 4px 0 8px;
  }

  .section-btn {
    display: flex;
    align-items: center;
    gap: 14px;
    width: 100%;
    min-height: 68px;
    padding: 14px 16px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    background: var(--color-surface);
    color: var(--color-text);
    text-align: left;
    box-shadow: var(--shadow-xs);
    transition: border-color 0.15s ease, transform 0.15s ease,
      background-color 0.15s ease;
  }

  .section-btn:hover {
    border-color: var(--color-accent);
    background: var(--color-surface-2);
  }

  .section-btn:active {
    transform: scale(0.995);
  }

  .section-icon {
    display: grid;
    place-items: center;
    width: 44px;
    height: 44px;
    flex: none;
    border-radius: 14px;
    background: var(--color-accent-soft);
    color: var(--color-accent);
  }

  .section-copy {
    display: grid;
    flex: 1;
    min-width: 0;
    gap: 1px;
  }

  .section-label {
    font-size: var(--text-base);
    font-weight: 700;
  }

  .section-hint {
    color: var(--color-subtle);
    font-size: var(--text-xs);
  }

  .section-btn > :global(svg) {
    color: var(--color-subtle);
  }

  @media (min-width: 620px) {
    .sections {
      grid-template-columns: repeat(3, 1fr);
    }

    .section-btn {
      flex-direction: column;
      align-items: flex-start;
      gap: 12px;
      min-height: 136px;
      padding: 18px;
    }

    .section-btn > :global(svg) {
      display: none;
    }

    .section-copy {
      margin-top: auto;
    }
  }
</style>
