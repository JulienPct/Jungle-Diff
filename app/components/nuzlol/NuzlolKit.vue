<script setup lang="ts">
import { computed } from 'vue'
import { useNuzlolStore } from '~/stores/nuzlol'
import { getItemIconUrl } from '~/utils/ddragon'
import { nuzlolKitSource, nuzlolPlainText, nuzlolRuneIcon } from '~/utils/lol-nuzlol'
import type { LoLNuzlolKit } from '~/lib/types'

/** An imposed build: its items, its keystone and where it comes from. */
const props = withDefaults(defineProps<{
  kit: LoLNuzlolKit | null
  archetype?: string | null
  tone?: 'surface' | 'night'
  compact?: boolean
}>(), {
  archetype: null,
  tone: 'surface',
  compact: false,
})

const store = useNuzlolStore()

const version = computed(() => store.meta?.version ?? '')
const items = computed(() => (props.kit?.items ?? []).filter(id => id > 0))
const itemName = (id: number) => nuzlolPlainText(store.meta?.items.find(i => i.id === id)?.name ?? `Objet ${id}`)
const keystone = computed(() => {
  const id = props.kit?.keystone
  if (!id || !store.meta) return null
  for (const tree of store.meta.runes) {
    const rune = tree.keystones.find(k => k.id === id)
    if (rune) return rune
  }
  return null
})
const source = computed(() => nuzlolKitSource(props.kit))
const night = computed(() => props.tone === 'night')
</script>

<template>
  <div class="flex min-w-0 flex-col gap-1.5">
    <div class="flex flex-wrap items-center gap-1.5">
      <span
        v-if="archetype"
        class="inline-flex h-6 items-center rounded-1 px-2 text-[12px] font-[680]"
        :class="night ? 'bg-night/80 text-on-night' : 'bg-neutral-soft text-ink'"
      >{{ archetype }}</span>
      <img
        v-if="keystone"
        :src="nuzlolRuneIcon(keystone.icon)"
        :alt="keystone.name"
        :title="keystone.name"
        class="size-7 rounded-full p-0.5"
        :class="night ? 'bg-night/80' : 'bg-sunken'"
      >
      <img
        v-for="id in items"
        :key="id"
        :src="version ? getItemIconUrl(id, version) : ''"
        :alt="itemName(id)"
        :title="itemName(id)"
        class="size-7 rounded-1 shadow-hair"
      >
      <span
        v-if="!items.length"
        class="text-[12.5px]"
        :class="night ? 'text-on-night-2' : 'text-ink-3'"
      >Build fixé à la 1re game qui respecte l’archétype</span>
    </div>
    <span
      v-if="!compact && source && items.length"
      class="text-[12px]"
      :class="night ? 'text-on-night-2' : 'text-ink-3'"
    >{{ source }}</span>
  </div>
</template>
