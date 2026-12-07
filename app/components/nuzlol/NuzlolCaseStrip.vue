<script setup lang="ts">
import { nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { nuzlolLoadingArt } from '~/utils/lol-nuzlol'

export interface NuzlolStripTile {
  key: string
  /** Data Dragon champion ID, for the art. */
  id: string
  name: string
  /** The skin drawn on the tile, 0 or absent for the base skin. */
  skinNum?: number
  skinName?: string
}

/**
 * The case-opening strip: loading-screen tiles (champions, and skins the player owns) glide past a
 * needle and stop on the winner. The winner is always the API's draw; the tiles around it are
 * decoration. A change of `spinKey` rolls the strip for `duration` ms; under reduced motion it lands
 * at once. With a winner and no roll pending, it simply rests on it.
 */
const props = withDefaults(defineProps<{
  candidates: readonly NuzlolStripTile[]
  winner: NuzlolStripTile | null
  spinKey?: string | number | null
  /** Length of the glide, in milliseconds. */
  duration?: number
}>(), {
  spinKey: null,
  duration: 11000,
})

const emit = defineEmits<{
  landed: []
}>()

const TILE = 88
const LANDING = 52
const strip = ref<HTMLElement | null>(null)
const sequence = ref<NuzlolStripTile[]>([])
const offset = ref(0)
const rolling = ref(false)
let fallback: ReturnType<typeof setTimeout> | null = null

const artOf = (tile: NuzlolStripTile) => nuzlolLoadingArt(tile.id, tile.skinNum ?? 0)

// Data Dragon lacks the loading art of some recent skins: fall back to the base skin, then to nothing.
const onArtError = (event: Event, tile: NuzlolStripTile) => {
  const img = event.target as HTMLImageElement
  const base = nuzlolLoadingArt(tile.id, 0)
  if (img.src !== base) img.src = base
  else img.classList.add('invisible')
}

const buildSequence = (land: NuzlolStripTile | null) => {
  const pool = props.candidates.length ? props.candidates : land ? [land] : []
  const tiles: NuzlolStripTile[] = []
  for (let i = 0; i < LANDING + 5 && pool.length; i++) {
    const pick = pool[Math.floor(Math.random() * pool.length)]
    if (pick) tiles.push(pick)
  }
  if (land) tiles[LANDING] = land
  sequence.value = tiles
}

const centeredOn = (slot: number, jitter = 0) => {
  const width = strip.value?.clientWidth ?? 600
  return -(slot * TILE - width / 2 + TILE / 2 + jitter)
}

const finish = () => {
  if (fallback) clearTimeout(fallback)
  fallback = null
  if (!rolling.value) return
  rolling.value = false
  emit('landed')
}

const roll = async () => {
  buildSequence(props.winner)
  rolling.value = false
  offset.value = 0
  await nextTick()
  rolling.value = true
  // One painted frame at the start, then the long glide: the transition needs a start it has drawn.
  requestAnimationFrame(() => requestAnimationFrame(() => {
    offset.value = centeredOn(LANDING, (Math.random() - 0.5) * (TILE * 0.6))
  }))
  fallback = setTimeout(finish, props.duration + 1500)
}

watch(() => props.spinKey, (key, before) => {
  if (key != null && key !== before && props.winner) void roll()
})

buildSequence(props.winner)

onMounted(() => {
  // A strip shown after its draw rests on the winner, without a glide.
  if (props.winner && props.spinKey == null) offset.value = centeredOn(LANDING)
})

onBeforeUnmount(() => {
  if (fallback) clearTimeout(fallback)
})
</script>

<template>
  <div ref="strip" class="relative h-[176px] overflow-hidden rounded-3 bg-night">
    <div
      class="absolute top-2 left-0 flex"
      :class="rolling ? 'nz-roll' : ''"
      :style="{ transform: `translateX(${offset}px)`, '--nz-roll': `${duration}ms` }"
      @transitionend="finish"
    >
      <div v-for="(tile, i) in sequence" :key="i" class="w-[88px] shrink-0 px-1">
        <div class="relative h-[160px] overflow-hidden rounded-2 bg-night-2" data-photo>
          <img v-if="artOf(tile)" :src="artOf(tile)" alt="" decoding="async" class="absolute inset-0 size-full object-cover" @error="onArtError($event, tile)">
          <div class="absolute inset-0 bg-scrim-rise" />
          <span class="absolute inset-x-1 bottom-1 flex flex-col">
            <span class="truncate text-[11px] leading-tight font-[700] text-on-night">{{ tile.name }}</span>
            <span v-if="tile.skinNum && tile.skinName" class="truncate text-[10px] leading-tight text-on-night-2">{{ tile.skinName }}</span>
          </span>
        </div>
      </div>
    </div>
    <span aria-hidden="true" class="absolute inset-y-0 left-1/2 w-0.5 -translate-x-1/2 bg-on-night" />
  </div>
</template>

<style scoped>
/* The case-opening glide: long, decelerating, once per spin. Reduced motion lands it at once. */
.nz-roll {
  transition: transform var(--nz-roll, 11s) cubic-bezier(0.1, 0.75, 0.12, 1);
}

@media (prefers-reduced-motion: reduce) {
  .nz-roll {
    transition-duration: 1ms;
  }
}
</style>
