<script setup lang="ts">
import { computed } from 'vue'
import { nuzlolLoadingArt } from '~/utils/lol-nuzlol'

/**
 * A champion's loading-screen portrait, the card every NuzLoL list is made of. A fallen champion is
 * drawn in grey; a shiny carries its star on a violet chip (gold stays the ladder's in Canopée).
 */
const props = withDefaults(defineProps<{
  championId: string
  skinNum?: number
  name: string
  sub?: string
  shiny?: boolean
  level?: number | null
  status?: 'alive' | 'dead' | 'gone'
  size?: 'sm' | 'md' | 'lg'
  selected?: boolean
  /** Fills its grid cell instead of the size's fixed width; the size still picks the captions. */
  fluid?: boolean
}>(), {
  skinNum: 0,
  sub: undefined,
  shiny: false,
  level: null,
  status: 'alive',
  size: 'md',
  selected: false,
  fluid: false,
})

const art = computed(() => nuzlolLoadingArt(props.championId, props.skinNum))

// Data Dragon lacks the loading art of some recent skins: fall back to the base skin, then to the initials.
const onArtError = (event: Event) => {
  const img = event.target as HTMLImageElement
  const base = nuzlolLoadingArt(props.championId, 0)
  if (img.src !== base) img.src = base
  else img.classList.add('invisible')
}
const fallen = computed(() => props.status !== 'alive')
const initials = computed(() => props.name.slice(0, 2).toUpperCase())

const WIDTHS = { sm: 'w-[84px]', md: 'w-[120px]', lg: 'w-[176px]' } as const
</script>

<template>
  <figure
    class="relative m-0 shrink-0 overflow-hidden rounded-4 bg-night shadow-hair"
    :class="[fluid ? 'w-full' : WIDTHS[size], selected ? 'outline-2 outline-offset-2 outline-canopy' : '']"
  >
    <div class="relative aspect-[308/560]" data-photo>
      <span class="absolute inset-0 flex items-center justify-center font-wide text-[1.5rem] font-[750] text-on-night-2">{{ initials }}</span>
      <img
        v-if="art"
        :key="art"
        :src="art"
        :alt="name"
        loading="lazy"
        class="absolute inset-0 size-full object-cover transition-[filter] duration-200 ease-out"
        :class="fallen ? 'grayscale opacity-60' : ''"
        @error="onArtError"
      >
      <div class="absolute inset-0 bg-scrim-rise" />
      <span
        v-if="shiny"
        title="Shiny"
        class="absolute top-1.5 left-1.5 inline-flex h-6 items-center gap-1 rounded-full bg-violet-soft px-2 text-[11px] font-[700] text-violet-ink"
      >
        <Icon name="lucide:sparkles" class="size-3" aria-hidden="true" />
        <span v-if="size !== 'sm'">Shiny</span>
      </span>
      <span
        v-if="level != null"
        title="Niveau"
        class="absolute top-1.5 right-1.5 inline-flex h-6 min-w-6 items-center justify-center rounded-full bg-night/80 px-1.5 font-mono text-[11px] font-semibold tabular-nums text-on-night"
      >{{ level }}</span>
      <span
        v-if="fallen"
        class="absolute inset-x-1.5 top-[42%] rounded-1 bg-night/80 py-1 text-center text-[11px] font-[700] tracking-[0.06em] text-on-night-loss uppercase"
      >{{ status === 'dead' ? 'Tombé' : 'Parti' }}</span>
    </div>
    <figcaption class="absolute inset-x-0 bottom-0 px-2 pb-2">
      <span class="block truncate text-[13px] leading-tight font-[700] text-on-night">{{ name }}</span>
      <span v-if="sub && size !== 'sm'" class="block truncate text-[11px] leading-tight text-on-night-2">{{ sub }}</span>
    </figcaption>
  </figure>
</template>
