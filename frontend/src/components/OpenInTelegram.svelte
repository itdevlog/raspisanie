<script lang="ts">
  // «Открыть в Telegram» control. Hidden when the bot is not configured.
  import { buildStartPayload, buildTelegramDeepLink, type TelegramShareTarget } from '../lib';

  interface Props {
    /** Bot username without `@`; defaults to the configured `VITE_TELEGRAM_BOT`. */
    bot?: string;
    /** Share target to encode in the `start` payload. */
    target: TelegramShareTarget;
    /** Optional label override. */
    label?: string;
  }
  let {
    bot = import.meta.env.VITE_TELEGRAM_BOT ?? '',
    target,
    label = 'Открыть в Telegram',
  }: Props = $props();

  const payload = $derived(buildStartPayload(target));
  const href = $derived(payload ? buildTelegramDeepLink(bot, payload) : null);
</script>

{#if href}
  <a class="open-telegram" {href} target="_blank" rel="noopener noreferrer">
    <svg viewBox="0 0 24 24" width="17" height="17" aria-hidden="true" focusable="false">
      <path
        d="M21.5 4.5 2.9 11.7c-.9.3-.9 1.5 0 1.8l4.6 1.6 1.8 5.4c.2.7 1.1.9 1.6.3l2.5-2.7 4.8 3.5c.6.4 1.4.1 1.6-.6l3.2-15.1c.2-.8-.7-1.5-1.5-1.2Z"
        fill="currentColor"
      />
    </svg>
    <span>{label}</span>
  </a>
{/if}

<style>
  .open-telegram {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 7px;
    min-height: 44px;
    padding: 9px 14px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-sm);
    background: var(--color-surface);
    color: var(--color-link);
    font-size: var(--text-sm);
    font-weight: 650;
    text-decoration: none;
    transition: background-color 0.15s ease, border-color 0.15s ease;
  }

  .open-telegram:hover {
    border-color: var(--color-accent);
    background: var(--color-accent-soft);
    text-decoration: none;
  }
</style>
