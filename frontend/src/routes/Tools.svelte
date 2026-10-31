<script lang="ts">
  // «Свободные кабинеты» screen.
  //
  // The teacher/room/class search lives inside the per-kind lists, so this
  // screen hosts only the free-rooms tool: `client.getFreeRooms` for an
  // inline-selected lesson. Dates come from the server-today store.
  import {
    api as defaultApi,
    selection as defaultSelection,
    serverToday as defaultToday,
    createAsync,
    type FreeRoomsResponse,
    type ScheduleApiClient,
    type SelectionStore,
    type TodayStore,
  } from '../lib';
  import FreeRooms from '../components/FreeRooms.svelte';
  import StateNotice from '../components/StateNotice.svelte';
  import Icon from '../components/Icon.svelte';

  interface Props {
    client?: ScheduleApiClient;
    selection?: SelectionStore;
    today?: TodayStore;
    /** Return to the list view (the kind tab bar's landing screen). */
    onBack?: () => void;
  }
  let {
    client = defaultApi,
    selection = defaultSelection,
    today = defaultToday,
    onBack,
  }: Props = $props();

  const DEFAULT_LESSON = 1;

  let lesson = $state(DEFAULT_LESSON);

  const freeRoomsResource = createAsync<FreeRoomsResponse>(async () => {
    const schoolId = selection.schoolId;
    if (!schoolId) {
      throw new Error('Школа не выбрана');
    }
    const date = today.today || undefined;
    return client.getFreeRooms(schoolId, lesson, date);
  });

  // Load free rooms whenever school/lesson changes and the server today is known.
  $effect(() => {
    void selection.schoolId;
    void lesson;
    if (selection.schoolId && today.isLoaded) {
      void freeRoomsResource.load();
    }
  });

  // Refresh the server today on entry so the free-rooms date is authoritative.
  $effect(() => {
    if (!today.isLoaded) {
      void today.load().catch(() => {
        // Non-fatal: the free-rooms effect stays idle until a date is known.
      });
    }
  });
</script>

<section class="tools">
  <header class="tools-head">
    <button type="button" class="back" aria-label="К списку" onclick={() => onBack?.()}>
      <Icon name="arrow-left" size={18} />
      <span>К списку</span>
    </button>
    <div class="tools-title">
      <h2>Свободные кабинеты</h2>
    </div>
  </header>

  {#if !selection.schoolId}
    <StateNotice title="Школа не выбрана" detail="Сначала выберите школу в списке." />
  {:else}
    <FreeRooms
      date={today.today || null}
      {lesson}
      rooms={freeRoomsResource.data?.free_rooms ?? []}
      status={freeRoomsResource.status}
      error={freeRoomsResource.error}
      onLessonChange={(next) => (lesson = next)}
    />
  {/if}
</section>

<style>
  .tools {
    display: grid;
    gap: var(--space-4);
    text-align: left;
  }

  .tools-head {
    display: flex;
    align-items: flex-start;
    gap: var(--space-3);
  }

  .back {
    display: inline-flex;
    align-items: center;
    gap: var(--space-1);
    min-height: 2.5rem;
    padding: 0 var(--space-3);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-pill);
    background: var(--color-surface);
    color: var(--color-muted);
    font-size: var(--text-sm);
    font-weight: 550;
    cursor: pointer;
    transition:
      background 0.15s ease,
      border-color 0.15s ease;
  }

  .back:hover {
    border-color: var(--color-border-strong);
    background: var(--color-surface-2);
  }

  .tools-title {
    display: grid;
    gap: 2px;
  }

  h2 {
    margin: 0;
    font-size: var(--text-2xl);
    font-weight: 700;
    letter-spacing: -0.02em;
    line-height: 1.15;
  }

  @media (max-width: 480px) {
    .tools-head {
      flex-direction: column;
    }
  }
</style>
