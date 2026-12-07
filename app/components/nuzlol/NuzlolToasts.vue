<script setup lang="ts">
import { useNuzlolStore } from '~/stores/nuzlol'
import { getChampionIconUrl } from '~/utils/ddragon'
import { nuzlolToastTone } from '~/utils/lol-nuzlol'

/** The run's notifications: what a game, a click or a kill in progress just did. Silent on purpose. */
const store = useNuzlolStore()

const TONES = {
  win: 'border-l-win',
  loss: 'border-l-loss',
  neutral: 'border-l-line-strong',
} as const

const iconUrl = (icon: string | null) => (icon && store.meta?.version ? getChampionIconUrl(icon, store.meta.version) : '')
</script>

<template>
  <div
    aria-live="polite"
    class="pointer-events-none fixed right-3 bottom-[calc(76px+env(safe-area-inset-bottom,0px))] z-[80] flex w-[min(360px,calc(100vw-24px))] flex-col gap-2 md:right-6 md:bottom-6"
  >
    <TransitionGroup name="nz-toast">
      <div
        v-for="toast in store.toasts"
        :key="toast.id"
        class="pointer-events-auto flex items-start gap-3 rounded-3 border border-l-4 border-line bg-surface p-3 shadow-float"
        :class="TONES[nuzlolToastTone(toast.kind)]"
      >
        <img v-if="iconUrl(toast.icon)" :src="iconUrl(toast.icon)" alt="" class="size-10 shrink-0 rounded-2">
        <div class="min-w-0 flex-1">
          <p class="m-0 text-[14px] font-[680] text-ink">{{ toast.title }}</p>
          <p v-if="toast.text" class="m-0 mt-0.5 text-[13px] text-ink-2">{{ toast.text }}</p>
        </div>
        <button
          type="button"
          aria-label="Fermer la notification"
          class="inline-flex size-7 shrink-0 cursor-pointer items-center justify-center rounded-1 text-ink-3 hover:bg-neutral-soft hover:text-ink"
          @click="store.dismiss(toast.id)"
        >
          <Icon name="lucide:x" class="size-3.5" />
        </button>
      </div>
    </TransitionGroup>
  </div>
</template>

<style scoped>
.nz-toast-enter-active,
.nz-toast-leave-active {
  transition: opacity var(--d-2, 160ms) var(--ease-out), transform var(--d-2, 160ms) var(--ease-out);
}

.nz-toast-enter-from,
.nz-toast-leave-to {
  opacity: 0;
  transform: translateY(6px);
}
</style>
