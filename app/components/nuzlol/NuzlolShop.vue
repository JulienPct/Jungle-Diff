<script setup lang="ts">
import { computed, ref } from 'vue'
import { useNuzlolStore } from '~/stores/nuzlol'
import { nuzlolShortName, nuzlolTeam } from '~/utils/lol-nuzlol'
import type { LoLNuzlolAction, LoLNuzlolActionRequest, LoLNuzlolChampion, LoLNuzlolRunDto, LoLNuzlolShopItem } from '~/lib/types'
import NuzlolEggCard from './NuzlolEggCard.vue'
import NuzlolEggDialog from './NuzlolEggDialog.vue'

/**
 * The shop, the bag and the incubator. Gold comes from games (the rules set how much); every
 * purchase and use goes through the API, which owns the prices the run was created with.
 */
const props = defineProps<{
  dto: LoLNuzlolRunDto
  busy?: boolean
}>()

const emit = defineEmits<{
  act: [action: LoLNuzlolAction, request: LoLNuzlolActionRequest]
}>()

const store = useNuzlolStore()

const run = computed(() => props.dto.run)
const playing = computed(() => run.value.status === 'active' || run.value.status === 'paused')
const editable = computed(() => props.dto.canEdit && playing.value)

const items = computed(() => (store.meta?.shopItems ?? []).map(item => ({
  ...item,
  price: run.value.rules.prices[item.id] ?? item.price,
})))

const owned = (id: string) => run.value.inventory[id] ?? 0
const boughtOut = (item: LoLNuzlolShopItem) => item.id === 'slot' && item.max != null && run.value.slotsBought >= item.max
const eggsFull = computed(() => run.value.eggs.filter(e => e.status === 'incubating').length >= run.value.rules.maxEggs)

const bag = computed(() => items.value.filter(item => !item.instant && !item.egg && owned(item.id) > 0))
/** An egg coupon (a streak bonus) lays that egg without paying. */
const affordable = (item: LoLNuzlolShopItem) => run.value.gold >= item.price || (!!item.egg && owned(item.id) > 0)

// Eggs open the laying dialog: picking parents and the draw happen there.
const laying = ref<LoLNuzlolShopItem | null>(null)
const buy = (item: LoLNuzlolShopItem) => {
  if (item.egg) laying.value = item
  else emit('act', 'buy', { item: item.id })
}

/** Who an item may be used on, as the engine checks it. */
const targetsOf = (item: LoLNuzlolShopItem): LoLNuzlolChampion[] => {
  if (item.target === 'dead') return run.value.champions.filter(c => c.status === 'dead')
  if (item.id === 'obey') return nuzlolTeam(run.value).filter(c => props.dto.championStatus[c.uid]?.resting)
  if (item.target === 'team') return nuzlolTeam(run.value).filter(c => c.status === 'alive')
  return []
}

const chosen = ref<Record<string, string>>({})

const use = (item: LoLNuzlolShopItem) => {
  const target = chosen.value[item.id]
  if (!target) return
  emit('act', 'use', { item: item.id, target })
}

const incubating = computed(() => run.value.eggs.filter(e => e.status === 'incubating'))
const hatched = computed(() => run.value.eggs.filter(e => e.status === 'hatched'))
const hatchedName = (uid: string | null) => {
  const c = uid ? run.value.champions.find(x => x.uid === uid) : undefined
  return c ? nuzlolShortName(c) : '—'
}
const hatchedNames = computed(() => hatched.value.map(e => hatchedName(e.resultUid)).join(', '))
</script>

<template>
  <div class="flex flex-col gap-6">
    <div class="flex flex-wrap items-baseline justify-between gap-3">
      <div>
        <h2 class="type-title m-0 text-ink">Boutique</h2>
        <p class="type-small m-0 text-ink-3">
          {{ run.rules.winGold }} or par victoire, {{ run.rules.lossGold }} par défaite, {{ run.rules.killGold }} par kill.
        </p>
      </div>
      <p class="m-0 flex items-baseline gap-1.5">
        <span class="fig text-[28px] leading-none font-[700] text-ink">{{ run.gold }}</span>
        <span class="text-[13px] text-ink-2">or</span>
      </p>
    </div>

    <UiEmptyState v-if="!run.rules.shopEnabled" title="Boutique désactivée" description="Les règles de cette run ont fermé la boutique." :panel="false" />

    <ul v-else class="m-0 grid list-none gap-3 p-0 sm:grid-cols-2 xl:grid-cols-3">
      <li v-for="item in items" :key="item.id" class="flex flex-col gap-2 rounded-4 border border-line bg-surface p-3.5">
        <div class="flex items-baseline justify-between gap-2">
          <span class="text-[14px] font-[680] text-ink">{{ item.name }}</span>
          <span class="fig text-[15px] font-[680] text-ink">{{ item.price }} <span class="text-[12px] font-normal text-ink-3">or</span></span>
        </div>
        <p class="type-small m-0 flex-1 text-ink-2">{{ item.description }}</p>
        <div class="flex items-center justify-between gap-2">
          <span class="type-small text-ink-3">
            <template v-if="item.egg && owned(item.id)">{{ owned(item.id) }} bon{{ owned(item.id) > 1 ? 's' : '' }} gratuit{{ owned(item.id) > 1 ? 's' : '' }}</template>
            <template v-else-if="!item.instant && owned(item.id)">{{ owned(item.id) }} dans le sac</template>
            <template v-else-if="item.id === 'slot'">{{ run.slotsBought }}/{{ item.max }} achetée{{ run.slotsBought > 1 ? 's' : '' }}</template>
          </span>
          <UiButton
            v-if="editable"
            size="sm"
            :disabled="busy || !affordable(item) || boughtOut(item) || (!!item.egg && eggsFull)"
            :title="item.egg && eggsFull ? 'La couveuse est pleine' : undefined"
            @click="buy(item)"
          >
            {{ item.egg ? 'Pondre' : 'Acheter' }}
          </UiButton>
        </div>
      </li>
    </ul>

    <section v-if="bag.length" class="flex flex-col gap-3">
      <h2 class="type-title m-0 text-ink">Sac</h2>
      <ul class="m-0 flex list-none flex-col gap-2 p-0">
        <li v-for="item in bag" :key="item.id" class="flex flex-wrap items-center gap-3 rounded-4 border border-line px-3.5 py-2.5">
          <span class="min-w-0 flex-1 text-[14px] font-semibold text-ink">{{ item.name }} <span class="type-mono text-ink-3">×{{ owned(item.id) }}</span></span>
          <template v-if="item.id === 'reroll'">
            <span class="type-small text-ink-3">S’utilise sur une roue déjà tournée.</span>
          </template>
          <template v-else-if="editable">
            <select
              v-model="chosen[item.id]"
              :aria-label="`Cible de ${item.name}`"
              class="h-9 min-w-[180px] cursor-pointer rounded-2 border border-line-strong bg-surface px-2 text-[13px] text-ink"
              :disabled="!targetsOf(item).length"
            >
              <option :value="undefined" disabled>{{ targetsOf(item).length ? 'Sur qui ?' : 'Personne pour l’instant' }}</option>
              <option v-for="c in targetsOf(item)" :key="c.uid" :value="c.uid">{{ nuzlolShortName(c) }}</option>
            </select>
            <UiButton size="sm" :disabled="busy || !chosen[item.id]" @click="use(item)">Utiliser</UiButton>
          </template>
        </li>
      </ul>
    </section>

    <section class="flex flex-col gap-3">
      <h2 class="type-title m-0 text-ink">Couveuse <span class="type-mono text-ink-3">{{ incubating.length }}/{{ run.rules.maxEggs }}</span></h2>
      <UiEmptyState v-if="!incubating.length" title="Aucun œuf en couveuse" description="Un œuf mêle deux de tes champions : il fait éclore un champion de leur poste ou de leur région, une fois ses deux défis réussis." :panel="false" />
      <ul v-else class="m-0 grid list-none gap-3 p-0 md:grid-cols-2">
        <li v-for="egg in incubating" :key="egg.id">
          <NuzlolEggCard :egg="egg" :run="run" />
        </li>
      </ul>
      <p v-if="hatchedNames" class="type-small m-0 text-ink-3">
        Éclos : {{ hatchedNames }}
      </p>
    </section>

    <NuzlolEggDialog
      v-if="laying"
      :dto="dto"
      :item="laying"
      :price="laying.price"
      :busy="busy"
      @close="laying = null"
      @act="(action, request) => emit('act', action, request)"
    />
  </div>
</template>
