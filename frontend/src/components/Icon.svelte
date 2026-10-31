<script lang="ts">
  // One inline icon set, drawn with currentColor. Keeping the paths local
  // avoids an icon-font dependency and lets every skin recolour them.
  export type IconName =
    | 'home'
    | 'grid'
    | 'calendar'
    | 'settings'
    | 'search'
    | 'chevron-right'
    | 'chevron-left'
    | 'users'
    | 'door'
    | 'graduation'
    | 'clock'
    | 'share'
    | 'star'
    | 'arrow-left'
    | 'x'
    | 'sparkles'
    | 'send'
    | 'refresh'
    | 'trash'
    | 'check';

  interface Props {
    name: IconName;
    size?: number;
    strokeWidth?: number;
    /** Fill the shape (used by the favourite star). */
    filled?: boolean;
  }
  let { name, size = 20, strokeWidth = 1.8, filled = false }: Props = $props();
</script>

<svg
  width={size}
  height={size}
  viewBox="0 0 24 24"
  fill={filled ? 'currentColor' : 'none'}
  stroke="currentColor"
  stroke-width={strokeWidth}
  stroke-linecap="round"
  stroke-linejoin="round"
  aria-hidden="true"
  focusable="false"
>
  {#if name === 'home'}
    <path d="M3 10.5 12 3l9 7.5" />
    <path d="M5 9.5V21h14V9.5" />
    <path d="M9.5 21v-6h5v6" />
  {:else if name === 'grid'}
    <rect x="3" y="3" width="7" height="7" rx="2" />
    <rect x="14" y="3" width="7" height="7" rx="2" />
    <rect x="3" y="14" width="7" height="7" rx="2" />
    <rect x="14" y="14" width="7" height="7" rx="2" />
  {:else if name === 'calendar'}
    <rect x="3" y="4.5" width="18" height="17" rx="3" />
    <path d="M8 2.5v4M16 2.5v4M3 9.5h18" />
  {:else if name === 'settings'}
    <path d="M12 15.5a3.5 3.5 0 1 0 0-7 3.5 3.5 0 0 0 0 7Z" />
    <path
      d="M19.4 15a1.7 1.7 0 0 0 .34 1.88l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.7 1.7 0 0 0-1.88-.34 1.7 1.7 0 0 0-1.03 1.56V21a2 2 0 1 1-4 0v-.09A1.7 1.7 0 0 0 8.96 19.4a1.7 1.7 0 0 0-1.88.34l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06A1.7 1.7 0 0 0 4.6 15a1.7 1.7 0 0 0-1.56-1.03H3a2 2 0 1 1 0-4h.09A1.7 1.7 0 0 0 4.6 8.96a1.7 1.7 0 0 0-.34-1.88l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06A1.7 1.7 0 0 0 8.96 4.6 1.7 1.7 0 0 0 10 3.04V3a2 2 0 1 1 4 0v.09a1.7 1.7 0 0 0 1.03 1.56 1.7 1.7 0 0 0 1.88-.34l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06A1.7 1.7 0 0 0 19.4 8.96c.16.52.6.92 1.13 1.03H21a2 2 0 1 1 0 4h-.09A1.7 1.7 0 0 0 19.4 15Z"
    />
  {:else if name === 'search'}
    <circle cx="11" cy="11" r="7.5" />
    <path d="m20.5 20.5-4.2-4.2" />
  {:else if name === 'chevron-right'}
    <path d="m9.5 5 7 7-7 7" />
  {:else if name === 'chevron-left'}
    <path d="m14.5 5-7 7 7 7" />
  {:else if name === 'users'}
    <path d="M16 21v-1.8a4.2 4.2 0 0 0-4.2-4.2H6.2A4.2 4.2 0 0 0 2 19.2V21" />
    <circle cx="9" cy="7" r="4" />
    <path d="M22 21v-1.8a4.2 4.2 0 0 0-3.2-4.08M16.5 3.2a4.2 4.2 0 0 1 0 7.6" />
  {:else if name === 'door'}
    <path d="M13 4.5h4.5A1.5 1.5 0 0 1 19 6v14.5M3 20.5h18" />
    <path d="M13 4.5v15.1a1 1 0 0 1-1.3.96L5 18.5v-13l6.7-1.96A1 1 0 0 1 13 4.5Z" />
    <path d="M9.5 12.5v.01" />
  {:else if name === 'graduation'}
    <path d="m2.5 9.5 9.5-5 9.5 5-9.5 5-9.5-5Z" />
    <path d="M6 11.7v4.8c0 1.7 2.7 3 6 3s6-1.3 6-3v-4.8" />
    <path d="M21.5 9.5v5.5" />
  {:else if name === 'clock'}
    <circle cx="12" cy="12" r="9" />
    <path d="M12 7v5l3.5 2" />
  {:else if name === 'share'}
    <circle cx="18" cy="5" r="2.7" />
    <circle cx="6" cy="12" r="2.7" />
    <circle cx="18" cy="19" r="2.7" />
    <path d="m8.4 10.7 7.2-4.2M8.4 13.3l7.2 4.2" />
  {:else if name === 'star'}
    <path d="m12 2.8 2.9 5.9 6.5.95-4.7 4.58 1.1 6.47L12 17.65 6.2 20.7l1.1-6.47L2.6 9.65l6.5-.95L12 2.8Z" />
  {:else if name === 'arrow-left'}
    <path d="M20 12H4M11 19l-7-7 7-7" />
  {:else if name === 'x'}
    <path d="m6 6 12 12M18 6 6 18" />
  {:else if name === 'sparkles'}
    <path d="m12 3 1.6 4.4L18 9l-4.4 1.6L12 15l-1.6-4.4L6 9l4.4-1.6L12 3Z" />
    <path d="m19 14 .8 2.2L22 17l-2.2.8L19 20l-.8-2.2L16 17l2.2-.8L19 14Z" />
    <path d="m5 14 .8 2.2L8 17l-2.2.8L5 20l-.8-2.2L2 17l2.2-.8L5 14Z" />
  {:else if name === 'send'}
    <path d="m22 2-7 20-4-9-9-4 20-7Z" />
    <path d="M22 2 11 13" />
  {:else if name === 'refresh'}
    <path d="M20 11a8 8 0 1 0-2.35 5.65" />
    <path d="M20 4v7h-7" />
  {:else if name === 'trash'}
    <path d="M4 7h16M9 7V4.5h6V7" />
    <path d="m6.5 7 .8 13.5h9.4L17.5 7" />
    <path d="M10 11v5.5M14 11v5.5" />
  {:else if name === 'check'}
    <path d="m20 6-11 11-5-5" />
  {/if}
</svg>
