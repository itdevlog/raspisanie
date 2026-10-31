<script lang="ts">
  // /variants — a read-only comparison screen: the SAME day rendered in four
  // alternative layouts so the best one can be picked before touching the real
  // Schedule screen.
  //
  // Data: the currently selected entity's day when available; otherwise the
  // built-in {@link SAMPLE_DAY}. The page always renders, even with no school
  // selected.
  import {
    api as defaultApi,
    selection as defaultSelection,
    serverToday as defaultToday,
    createAsync,
    SAMPLE_DAY,
    type DaySchedule,
    type ScheduleApiClient,
    type SelectionStore,
    type TodayStore,
  } from '../lib';
  import ScheduleBody from '../components/schedule/ScheduleBody.svelte';
  import StateNotice from '../components/StateNotice.svelte';
  import Icon from '../components/Icon.svelte';

  interface Props {
    client?: ScheduleApiClient;
    selection?: SelectionStore;
    today?: TodayStore;
    /** W41: gate free-lesson hiding on the school flag (default `true`). */
    strikeoutFreeLsn?: boolean;
    /** Return to the previous screen. */
    onBack?: () => void;
  }
  let {
    client = defaultApi,
    selection = defaultSelection,
    today = defaultToday,
    strikeoutFreeLsn = true,
    onBack,
  }: Props = $props();

  /** The preview payload plus whether it came from the built-in sample. */
  interface Preview {
    day: DaySchedule;
    sample: boolean;
    /** True when a real day loaded but had no lessons, so the sample stands in. */
    emptyReal?: boolean;
  }

  const previewResource = createAsync<Preview>(async () => {
    const schoolId = selection.schoolId;
    const name = selection.name;
    if (!schoolId || !name) {
      return { day: SAMPLE_DAY, sample: true };
    }
    try {
      const realDay = await client.getDay(schoolId, selection.kind, name, today.today || undefined);
      if (realDay.lessons.length === 0) {
        return { day: SAMPLE_DAY, sample: true, emptyReal: true };
      }
      return { day: realDay, sample: false };
    } catch {
      return { day: SAMPLE_DAY, sample: true };
    }
  });

  const loadKey = $derived(
    `${selection.schoolId ?? ''}|${selection.kind}|${selection.name ?? ''}|${today.today}`,
  );
  $effect(() => {
    void loadKey;
    void previewResource.load();
  });

  const preview = $derived(previewResource.data ?? { day: SAMPLE_DAY, sample: true });
  const day = $derived(preview.day);
  const usingSample = $derived(preview.sample);
</script>

<section class="variants">
  <header class="variants-head">
    <button type="button" class="back" aria-label="Назад" onclick={() => onBack?.()}>
      <Icon name="arrow-left" size={18} />
      <span>Назад</span>
    </button>
    <div class="variants-title">
      <h2>Варианты расписания</h2>
    </div>
  </header>

  <p class="intro">
    Один и тот же день в четырёх оформлениях — выберите самый удобный. Вид можно выбрать в настройках
    («Вид расписания»), экран расписания использует его сразу.
  </p>

  {#if usingSample}
    <StateNotice
      tone="muted"
      title="Показан примерный день"
      detail={preview.emptyReal
        ? 'В расписании на этот день нет уроков — показан пример для сравнения.'
        : 'Школа и класс не выбраны — данные для сравнения вымышленные.'}
    />
  {/if}

  <section class="variant" data-variant="cards">
    <div class="variant-head">
      <span class="variant-num">1</span>
      <h3>1. Карточки</h3>
    </div>
    <p class="caption">Каждый урок — отдельная карточка: слева время, справа предмет.</p>
    <ScheduleBody {day} kind={day.kind} view="cards" {strikeoutFreeLsn} chrome={false} />
  </section>

  <section class="variant" data-variant="table">
    <div class="variant-head">
      <span class="variant-num">2</span>
      <h3>2. Таблица</h3>
    </div>
    <p class="caption">Плотные выровненные столбцы — удобно быстро просматривать.</p>
    <ScheduleBody {day} kind={day.kind} view="table" {strikeoutFreeLsn} chrome={false} />
  </section>

  <section class="variant" data-variant="timeline">
    <div class="variant-head">
      <span class="variant-num">3</span>
      <h3>3. Таймлайн</h3>
    </div>
    <p class="caption">Вертикальная шкала времени: пустые промежутки видны как разрывы.</p>
    <ScheduleBody {day} kind={day.kind} view="timeline" {strikeoutFreeLsn} chrome={false} />
  </section>

  <section class="variant" data-variant="now-next">
    <div class="variant-head">
      <span class="variant-num">4</span>
      <h3>4. Сейчас / далее</h3>
    </div>
    <p class="caption">Крупная карточка ближайшего урока, остальные — компактным списком.</p>
    <ScheduleBody {day} kind={day.kind} view="nownext" {strikeoutFreeLsn} chrome={false} />
  </section>
</section>

<style>
  .variants {
    display: grid;
    gap: var(--space-4);
    text-align: left;
  }

  .variants-head {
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
  }

  .back:hover {
    border-color: var(--color-border-strong);
    background: var(--color-surface-2);
  }

  .variants-title {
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

  .intro {
    margin: 0;
    max-width: 44rem;
    color: var(--color-muted);
    font-size: var(--text-sm);
    line-height: 1.6;
  }

  .variant {
    display: grid;
    gap: var(--space-3);
    padding: var(--space-4);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    background: var(--color-surface);
  }

  .variant-head {
    display: flex;
    align-items: center;
    gap: var(--space-2);
  }

  .variant-num {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 1.75rem;
    height: 1.75rem;
    border-radius: 50%;
    background: var(--color-accent-soft);
    color: var(--color-accent);
    font-size: var(--text-xs);
    font-weight: 700;
  }

  .variant > .variant-head h3 {
    margin: 0;
    font-size: var(--text-lg);
    font-weight: 650;
  }

  .caption {
    margin: 0;
    color: var(--color-muted);
    font-size: var(--text-sm);
  }

  @media (max-width: 480px) {
    .variants-head {
      flex-direction: column;
    }

    .variant {
      padding: var(--space-3);
    }
  }
</style>
