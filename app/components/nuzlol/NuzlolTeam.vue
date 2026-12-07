<script setup lang="ts">
import { computed, ref } from 'vue'
import { nuzlolPc, nuzlolShortName, nuzlolTeam } from '~/utils/lol-nuzlol'
import type { LoLNuzlolAction, LoLNuzlolActionRequest, LoLNuzlolChampion, LoLNuzlolRunDto } from '~/lib/types'
import NuzlolPortrait from './NuzlolPortrait.vue'

/**
 * The team and the PC. A card opens the champion's sheet; a swap trades a team member for a PC one
 * and spends a team change, which the API counts.
 */
const props = defineProps<{
  dto: LoLNuzlolRunDto
  busy?: boolean
}>()

const emit = defineEmits<{
  open: [uid: string]
  act: [action: LoLNuzlolAction, request: LoLNuzlolActionRequest]
}>()

const run = computed(() => props.dto.run)
const team = computed(() => nuzlolTeam(run.value))
const pc = computed(() => nuzlolPc(run.value))
const pcAlive = computed(() => pc.value.filter(c => c.status === 'alive'))
const fallen = computed(() => run.value.champions.filter(c => c.status !== 'alive'))
const freeSlots = computed(() => Math.max(0, props.dto.teamSize - team.value.length))
const canSwap = computed(() => props.dto.canEdit && props.dto.canEditTeam && run.value.teamChanges > 0 && team.value.length > 0 && pcAlive.value.length > 0)

const swapping = ref(false)
const out = ref<string | null>(null)
const into = ref<string | null>(null)

const startSwap = () => {
  swapping.value = true
  out.value = null
  into.value = null
}

const pick = (c: LoLNuzlolChampion, side: 'team' | 'pc') => {
  if (!swapping.value) {
    emit('open', c.uid)
    return
  }
  if (c.status !== 'alive') return
  if (side === 'team') out.value = out.value === c.uid ? null : c.uid
  else into.value = into.value === c.uid ? null : c.uid
}

const confirmSwap = () => {
  if (!out.value || !into.value) return
  emit('act', 'swap', { out: out.value, in: into.value })
  swapping.value = false
}

const restingOf = (uid: string) => props.dto.championStatus[uid]?.resting ?? false
const riskOf = (uid: string) => props.dto.championStatus[uid]?.risks.some(r => r.level === 'high') ?? false
</script>

<template>
  <div class="flex flex-col gap-6">
    <section class="flex flex-col gap-3">
      <header class="flex flex-wrap items-center justify-between gap-3">
        <div>
          <h2 class="type-title m-0 text-ink">Équipe <span class="type-mono text-ink-3">{{ team.length }}/{{ dto.teamSize }}</span></h2>
          <p class="type-small m-0 text-ink-3">
            {{ run.teamChanges }} changement{{ run.teamChanges > 1 ? 's' : '' }} d’équipe disponible{{ run.teamChanges > 1 ? 's' : '' }} · 1 toutes les {{ run.rules.teamChangeEvery }} games
          </p>
        </div>
        <div v-if="dto.canEdit" class="flex gap-2">
          <template v-if="swapping">
            <UiButton size="sm" variant="primary" :disabled="!out || !into || busy" :busy="busy" @click="confirmSwap">Échanger</UiButton>
            <UiButton size="sm" variant="quiet" @click="swapping = false">Annuler</UiButton>
          </template>
          <UiButton v-else-if="canSwap" size="sm" @click="startSwap">
            <Icon name="lucide:arrow-left-right" class="size-4" />
            Changer l’équipe
          </UiButton>
        </div>
      </header>
      <p v-if="swapping" class="type-small m-0 rounded-3 bg-sunken px-3 py-2 text-ink-2">
        Choisis qui sort de l’équipe, puis qui entre depuis le PC.
      </p>
      <ul class="m-0 grid list-none grid-cols-[repeat(auto-fill,minmax(120px,1fr))] gap-3 p-0">
        <li v-for="c in team" :key="c.uid" class="flex flex-col gap-1.5">
          <button
            type="button"
            class="cursor-pointer rounded-4 border-0 bg-transparent p-0 text-left"
            :aria-pressed="swapping ? out === c.uid : undefined"
            @click="pick(c, 'team')"
          >
            <NuzlolPortrait
              :champion-id="c.championId"
              :skin-num="c.skinNum"
              :name="nuzlolShortName(c)"
              :sub="c.nickname ? c.name : c.skinName"
              :shiny="c.shiny"
              :level="c.level"
              :status="c.status"
              :selected="swapping && out === c.uid"
              fluid
            />
          </button>
          <span v-if="restingOf(c.uid)" class="type-small text-loss-ink">Caprice{{ c.whim ? ` · ${c.whim}` : '' }}</span>
          <span v-else-if="c.preEvolution" class="type-small text-ink-2">Évolué · 2e vie</span>
          <span v-else-if="riskOf(c.uid)" class="type-small text-loss-ink">Risque de départ</span>
          <span v-else-if="c.sad" class="type-small text-loss-ink">Triste</span>
        </li>
        <li v-for="n in freeSlots" :key="`free-${n}`" class="flex aspect-[308/560] items-center justify-center rounded-4 border border-dashed border-line-strong text-[12px] text-ink-3">
          Place libre
        </li>
      </ul>
    </section>

    <section class="flex flex-col gap-3">
      <h2 class="type-title m-0 text-ink">PC <span class="type-mono text-ink-3">{{ pcAlive.length }}</span></h2>
      <UiEmptyState v-if="!pcAlive.length" title="Le PC est vide" description="Les champions capturés quand l’équipe est pleine arrivent ici." :panel="false" />
      <ul v-else class="m-0 grid list-none grid-cols-[repeat(auto-fill,minmax(96px,1fr))] gap-3 p-0">
        <li v-for="c in pcAlive" :key="c.uid">
          <button
            type="button"
            class="w-full cursor-pointer rounded-4 border-0 bg-transparent p-0 text-left"
            :aria-pressed="swapping ? into === c.uid : undefined"
            @click="pick(c, 'pc')"
          >
            <NuzlolPortrait
              :champion-id="c.championId"
              :skin-num="c.skinNum"
              :name="nuzlolShortName(c)"
              :shiny="c.shiny"
              :level="c.level"
              size="sm"
              :selected="swapping && into === c.uid"
              fluid
            />
          </button>
        </li>
      </ul>
    </section>

    <section v-if="fallen.length" class="flex flex-col gap-3">
      <h2 class="type-title m-0 text-ink">Tombés <span class="type-mono text-ink-3">{{ fallen.length }}</span></h2>
      <ul class="m-0 grid list-none grid-cols-[repeat(auto-fill,minmax(96px,1fr))] gap-3 p-0">
        <li v-for="c in fallen" :key="c.uid">
          <button type="button" class="w-full cursor-pointer rounded-4 border-0 bg-transparent p-0 text-left" @click="emit('open', c.uid)">
            <NuzlolPortrait
              :champion-id="c.championId"
              :skin-num="c.skinNum"
              :name="nuzlolShortName(c)"
              :shiny="c.shiny"
              :level="c.level"
              :status="c.status"
              size="sm"
              fluid
            />
          </button>
        </li>
      </ul>
    </section>
  </div>
</template>
