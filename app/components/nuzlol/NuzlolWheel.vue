<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useNuzlolVoice } from '~/composables/useNuzlolVoice'
import { useNuzlolStore } from '~/stores/nuzlol'
import { getChampionIconUrl } from '~/utils/ddragon'
import { nuzlolSplashArt } from '~/utils/lol-nuzlol'
import type { LoLNuzlolSkinDto, LoLNuzlolWheel, LoLNuzlolWheelCandidate } from '~/lib/types'
import NuzlolCaseStrip from './NuzlolCaseStrip.vue'
import type { NuzlolStripTile } from './NuzlolCaseStrip.vue'
import NuzlolKit from './NuzlolKit.vue'

/**
 * A capture wheel. The API draws the winner; the strip only rolls to it, case-opening style, then the
 * champion is revealed with its voice line, its skin and its imposed build. The strip shows the
 * candidates and the skins the player owns of them. Under reduced motion the strip lands at once.
 */
const props = withDefaults(defineProps<{
  wheel: LoLNuzlolWheel
  ownedKeys: string[]
  canEdit: boolean
  rerolls: number
  busy?: boolean
  /** Skins the player owns, by champion key (base skins left out). */
  skins?: Record<string, LoLNuzlolSkinDto[]>
}>(), {
  busy: false,
  skins: () => ({}),
})

const emit = defineEmits<{
  spin: [reroll: boolean]
  confirm: [nickname: string]
  release: []
}>()

const store = useNuzlolStore()
const voice = useNuzlolVoice()

const revealed = ref(props.wheel.status === 'spun')
const nickname = ref('')
const spinKey = ref<string | null>(null)

const version = computed(() => store.meta?.version ?? '')
const owned = computed(() => new Set(props.ownedKeys))
const eligible = computed(() => props.wheel.candidates.filter(c => !owned.value.has(c.key)))
const winner = computed(() => (props.wheel.winner != null ? props.wheel.candidates[props.wheel.winner] ?? null : null))
const result = computed(() => props.wheel.result)
const winnerTile = computed<NuzlolStripTile | null>(() => {
  const w = winner.value
  if (!w || props.wheel.status !== 'spun') return null
  const r = result.value
  return { key: w.key, id: w.id, name: w.name, skinNum: r && !r.skinPending ? r.skinNum : 0, skinName: r?.skinName }
})

const iconOf = (c: LoLNuzlolWheelCandidate) => (version.value ? getChampionIconUrl(c.id, version.value) : '')

const stripTiles = computed<NuzlolStripTile[]>(() => {
  const champions = eligible.value.length ? eligible.value : props.wheel.candidates
  return champions.flatMap(c => [
    { key: c.key, id: c.id, name: c.name },
    ...(props.skins[c.key] ?? []).map(s => ({ key: c.key, id: c.id, name: c.name, skinNum: s.num, skinName: s.name })),
  ])
})

const landed = () => {
  revealed.value = true
  voice.play(winner.value?.key)
}

// A spin answered by the API (a first spin or a reroll) rolls the strip; a wheel already spun when
// the page opened is simply shown.
watch(() => [props.wheel.spunOn, props.wheel.rerolls] as const, (now, before) => {
  if (props.wheel.status === 'spun' && now[0] && (now[0] !== before[0] || now[1] !== before[1])) {
    revealed.value = false
    spinKey.value = `${now[0]}-${now[1]}`
  }
})

watch(() => props.wheel.status, (status) => {
  if (status === 'ready') revealed.value = false
})

const confirm = () => emit('confirm', nickname.value.trim())
</script>

<template>
  <section class="flex flex-col gap-4 rounded-5 border border-line bg-surface p-4 shadow-card">
    <header class="flex flex-wrap items-baseline justify-between gap-2">
      <h3 class="type-title m-0 text-ink">Roue de capture · game {{ wheel.gameNo }}</h3>
      <span class="type-mono text-ink-3">{{ eligible.length }} champion{{ eligible.length > 1 ? 's' : '' }} possible{{ eligible.length > 1 ? 's' : '' }}</span>
    </header>

    <NuzlolCaseStrip :candidates="stripTiles" :winner="winnerTile" :spin-key="spinKey" :duration="11000" @landed="landed" />

    <div v-if="wheel.status === 'ready'" class="flex flex-wrap items-center justify-between gap-3">
      <p class="type-body m-0 text-ink-2">
        {{ wheel.kind === 'any'
          ? 'Game de capture gagnée : tous les champions jamais affrontés sont déjà dans la run, la roue tire parmi tous ceux que tu n’as pas.'
          : 'Game de capture gagnée : un champion jamais affronté et pas encore dans la run t’attend.' }}
      </p>
      <UiButton v-if="canEdit" variant="primary" :busy="busy" :disabled="!eligible.length" @click="emit('spin', false)">
        <Icon name="lucide:rotate-cw" class="size-4" />
        Tourner la roue
      </UiButton>
    </div>

    <div
      v-else-if="wheel.status === 'spun' && revealed && winner && result"
      class="nz-reveal relative overflow-hidden rounded-4 bg-night p-4 text-on-night md:p-5"
    >
      <div
        aria-hidden="true"
        data-photo
        class="absolute inset-0 bg-night-2 bg-cover bg-[position:right_25%] after:absolute after:inset-0 after:bg-scrim-side after:content-['']"
        :style="{ backgroundImage: `url(${nuzlolSplashArt(winner.id, result.skinNum)})` }"
      />
      <div class="relative flex max-w-[460px] flex-col gap-3">
        <div class="flex flex-wrap items-center gap-2">
          <span class="type-label text-on-night-2">Capturé</span>
          <span v-if="result.shiny" class="inline-flex h-6 items-center gap-1 rounded-full bg-violet-soft px-2 text-[11px] font-[700] text-violet-ink">
            <Icon name="lucide:sparkles" class="size-3" /> Shiny
          </span>
        </div>
        <button type="button" class="w-fit cursor-pointer border-0 bg-transparent p-0 text-left" title="Réécouter" @click="voice.play(winner.key)">
          <span class="type-d2 block text-on-night">{{ winner.name }}</span>
          <span class="block text-[13px] text-on-night-2">{{ winner.title }} · {{ result.skinPending ? 'skin tiré dès que le client LoL est lu' : result.skinName }}</span>
        </button>
        <NuzlolKit :kit="result.kit" :archetype="result.build" tone="night" />
        <form v-if="canEdit" class="flex flex-wrap items-end gap-2" @submit.prevent="confirm">
          <label class="flex min-w-[180px] flex-1 flex-col gap-1">
            <span class="text-[12px] font-semibold text-on-night-2">Surnom (facultatif)</span>
            <input v-model="nickname" maxlength="24" class="h-9 rounded-2 border border-on-night-line bg-night/80 px-3 text-[14px] text-on-night outline-none focus-visible:border-on-night">
          </label>
          <UiButton type="submit" variant="night" size="sm" :busy="busy">Le garder</UiButton>
          <UiButton v-if="rerolls > 0" variant="quiet" size="sm" class="text-on-night-2 hover:text-ink" :disabled="busy" @click="emit('spin', true)">
            Relancer ({{ rerolls }})
          </UiButton>
          <UiButton variant="quiet" size="sm" class="text-on-night-2 hover:text-ink" :disabled="busy" @click="emit('release')">Relâcher</UiButton>
        </form>
      </div>
    </div>

    <details v-if="wheel.status === 'ready'" class="group">
      <summary class="cursor-pointer text-[13px] font-semibold text-canopy">Voir les {{ eligible.length }} champions possibles</summary>
      <ul class="m-0 mt-3 grid list-none grid-cols-[repeat(auto-fill,minmax(52px,1fr))] gap-2 p-0">
        <li v-for="c in eligible" :key="c.key" class="flex flex-col items-center gap-1">
          <img v-if="iconOf(c)" :src="iconOf(c)" :alt="c.name" :title="c.name" class="size-11 rounded-2" loading="lazy">
        </li>
      </ul>
    </details>
  </section>
</template>

<style scoped>
.nz-reveal {
  animation: nz-reveal var(--d-3) var(--ease-out) both;
}

@keyframes nz-reveal {
  from { opacity: 0; }
  to { opacity: 1; }
}

</style>
