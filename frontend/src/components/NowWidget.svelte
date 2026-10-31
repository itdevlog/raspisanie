<script lang="ts">
  // Presentational «идёт урок / до начала» summary.
  import type { AsyncStatus } from '../lib/async.svelte';
  import type { LessonSummary, NowResponse } from '../lib/api/types';
  import { formatDuration } from '../lib/format';
  import StateNotice from './StateNotice.svelte';

  interface Props {
    data: NowResponse | null;
    status: AsyncStatus;
    error: string | null;
    /** Optional badge beside the «Сейчас» heading (e.g. «Завтра»). */
    note?: string | null;
  }
  let { data, status, error, note = null }: Props = $props();

  /** `2. Физика · каб. 202 · 09:00-09:45`, skipping absent fields. */
  function summaryLine(lesson: LessonSummary): string {
    const parts = [`${lesson.num}. ${lesson.subject || 'Урок'}`];
    if (lesson.room) {
      parts.push(`каб. ${lesson.room}`);
    }
    if (lesson.time) {
      parts.push(lesson.time);
    }
    return parts.join(' · ');
  }

  const current = $derived(data?.current ?? null);
  const next = $derived(data?.next ?? null);
</script>

<section class="now">
  <div class="now-head">
    <span class="status-dot" class:live={!!current} aria-hidden="true"></span>
    <h3>Сейчас</h3>
    {#if note}<span class="note">{note}</span>{/if}
  </div>

  {#if status === 'error'}
    <StateNotice tone="error" title="Не удалось загрузить текущий урок" detail={error ?? ''} />
  {:else if status === 'loading' || status === 'idle'}
    <p class="loading" role="status">
      <span class="spinner" aria-hidden="true"></span>
      Загрузка…
    </p>
  {:else if current}
    <p class="lesson" role="status">
      <strong>Идёт урок</strong>
      <span class="detail">{summaryLine(current)}</span>
      <span class="hint">осталось {formatDuration(current.in_minutes)}</span>
    </p>
    <p class="next-hint">
      Дальше: {next ? summaryLine(next) : 'на сегодня уроков нет'}
    </p>
  {:else if next}
    <p class="lesson" role="status">
      <strong>До начала</strong>
      <span class="detail">{summaryLine(next)}</span>
      <span class="hint">через {formatDuration(next.in_minutes)}</span>
    </p>
  {:else}
    <StateNotice tone="muted" title="Уроков нет" detail="На сегодня уроков больше нет." />
  {/if}
</section>

<style>
  .now {
    padding: 2px 2px 4px;
  }

  .now-head {
    display: flex;
    align-items: center;
    gap: 7px;
    margin-bottom: 7px;
  }

  .status-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: var(--color-subtle);
  }

  .status-dot.live {
    background: var(--color-vacation);
    box-shadow: 0 0 0 3px var(--color-vacation-soft);
  }

  h3 {
    margin: 0;
    color: var(--color-muted);
    font-size: var(--text-xs);
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
  }

  .note {
    display: inline-block;
    padding: 2px 7px;
    border-radius: var(--radius-pill);
    background: var(--color-accent-soft);
    color: var(--color-accent);
    font-size: 0.6875rem;
    font-weight: 700;
  }

  .lesson {
    margin: 0;
    padding: 11px 12px;
    border-radius: var(--radius-sm);
    background: var(--color-surface-2);
  }

  .lesson strong {
    display: block;
    color: var(--color-subtle);
    font-size: 0.6875rem;
    font-weight: 650;
  }

  .detail {
    display: block;
    margin-top: 1px;
    color: var(--color-text);
    font-size: var(--text-sm);
    font-weight: 600;
    line-height: 1.4;
  }

  .hint {
    display: block;
    margin-top: 1px;
    color: var(--color-muted);
    font-size: var(--text-xs);
  }

  .next-hint {
    margin: 7px 2px 0;
    overflow: hidden;
    color: var(--color-muted);
    font-size: var(--text-xs);
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .loading {
    display: flex;
    align-items: center;
    gap: 8px;
    margin: 0;
    padding: 10px 12px;
    border-radius: var(--radius-sm);
    background: var(--color-surface-2);
    color: var(--color-muted);
    font-size: var(--text-xs);
  }

  .spinner {
    width: 14px;
    height: 14px;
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

  [role='status'] {
    color: var(--color-muted);
  }

  .lesson[role='status'] {
    color: var(--color-text);
  }
</style>
