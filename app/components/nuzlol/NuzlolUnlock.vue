<script setup lang="ts">
import { computed, onBeforeUnmount, ref, watch } from 'vue'
import { useNuzlolVoice } from '~/composables/useNuzlolVoice'
import { useNuzlolStore } from '~/stores/nuzlol'
import type { LoLNuzlolRunState } from '~/lib/types'
import NuzlolPortrait from './NuzlolPortrait.vue'

/**
 * The unlock popup: a champion who just joined the run (a kill drop, live or applied by a sync, or a
 * hatched egg) gets its own card with a short chime, one at a time, instead of a plain toast. As in
 * Pokémon, this is where a drop or an egg is named: the owner gets a field, and closing the card
 * without a name ends the chance (`name` with `null`). A card with a field waits for the player.
 */
const props = defineProps<{
  run: LoLNuzlolRunState | null
  editable: boolean
}>()

const emit = defineEmits<{
  name: [uid: string, nickname: string | null]
}>()

const store = useNuzlolStore()
const voice = useNuzlolVoice()

const SHOWN_MS = 6500
let timer: ReturnType<typeof setTimeout> | null = null

const current = computed(() => store.unlocks[0] ?? null)
const shiny = computed(() => !!current.value?.title.includes('SHINY'))
const title = computed(() => current.value?.title.replace(/^✦ SHINY ! /, '') ?? '')
const championName = computed(() => {
  const icon = current.value?.icon
  return (icon && store.meta?.champions.find(c => c.id === icon)?.name) || icon || ''
})
const waiting = computed(() => Math.max(0, store.unlocks.length - 1))

const nickname = ref('')
const naming = computed(() => {
  const uid = current.value?.uid
  return !!uid && props.editable && !!props.run?.champions.some(c => c.uid === uid && c.renameOpen)
})

const close = () => {
  const entry = current.value
  if (!entry) return
  if (naming.value && entry.uid) emit('name', entry.uid, nickname.value.trim() || null)
  store.dismissUnlock(entry.id)
}

watch(() => current.value?.id, (id) => {
  if (timer) clearTimeout(timer)
  timer = null
  nickname.value = ''
  if (id == null) return
  voice.chime()
  if (!naming.value) timer = setTimeout(close, SHOWN_MS)
}, { immediate: true })

// The run prop may update after the queue does: a card that turns out to be nameable stops its timer.
watch(naming, (value) => {
  if (value && timer) {
    clearTimeout(timer)
    timer = null
  }
})

onBeforeUnmount(() => {
  if (timer) clearTimeout(timer)
})
</script>

<template>
  <div class="pointer-events-none fixed inset-x-0 top-[76px] z-[85] flex justify-center px-3" role="status" aria-live="polite">
    <Transition name="nz-unlock" mode="out-in">
      <div
        v-if="current"
        :key="current.id"
        class="pointer-events-auto flex w-[min(420px,100%)] items-center gap-4 rounded-5 border border-line bg-surface p-3.5 pr-3 shadow-float"
      >
        <NuzlolPortrait
          v-if="current.icon"
          :champion-id="current.icon"
          :name="championName"
          size="sm"
          class="!w-[64px]"
        />
        <div class="flex min-w-0 flex-1 flex-col gap-1">
          <span class="inline-flex w-fit items-center gap-1.5 rounded-1 px-2 py-0.5 text-[11.5px] font-[700] tracking-wide uppercase" :class="shiny ? 'bg-violet-soft text-violet-ink' : 'bg-win-soft text-win-ink'">
            <Icon :name="shiny ? 'lucide:sparkles' : 'lucide:lock-open'" class="size-3.5" aria-hidden="true" />
            {{ shiny ? 'Shiny débloqué' : 'Débloqué' }}
          </span>
          <p class="m-0 text-[16px] leading-tight font-[700] text-ink">{{ title }}</p>
          <p v-if="current.text" class="m-0 text-[13px] text-ink-2">{{ current.text }}</p>
          <form v-if="naming" class="mt-1 flex gap-2" @submit.prevent="close">
            <label class="sr-only" :for="`nz-unlock-name-${current.id}`">Surnom</label>
            <input
              :id="`nz-unlock-name-${current.id}`"
              v-model="nickname"
              maxlength="24"
              autocomplete="off"
              placeholder="Petit nom… maintenant ou jamais"
              class="h-8 min-w-0 flex-1 rounded-2 border border-line-strong bg-surface px-2.5 text-[13.5px] text-ink outline-none focus-visible:border-canopy"
            >
            <UiButton size="sm" type="submit">{{ nickname.trim() ? 'Nommer' : 'Sans surnom' }}</UiButton>
          </form>
          <p v-if="waiting" class="type-small m-0 text-ink-3">+{{ waiting }} à suivre</p>
        </div>
        <button
          type="button"
          aria-label="Fermer"
          class="inline-flex size-8 shrink-0 cursor-pointer items-center justify-center self-start rounded-2 text-ink-3 hover:bg-neutral-soft hover:text-ink"
          @click="close"
        >
          <Icon name="lucide:x" class="size-4" />
        </button>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.nz-unlock-enter-active,
.nz-unlock-leave-active {
  transition: opacity 200ms var(--ease-out), transform 200ms var(--ease-out);
}

.nz-unlock-enter-from {
  opacity: 0;
  transform: translateY(-8px) scale(0.97);
}

.nz-unlock-leave-to {
  opacity: 0;
  transform: translateY(-4px);
}
</style>
