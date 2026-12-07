<script setup lang="ts">
import { computed } from 'vue'
import { formatClock, formatDayMonth } from '~/utils/date'
import { nuzlolPlainText, nuzlolShortName, nuzlolTeam } from '~/utils/lol-nuzlol'
import type { LoLNuzlolLiveStatusDto, LoLNuzlolRunDto } from '~/lib/types'
import NuzlolMountain from './NuzlolMountain.vue'
import NuzlolPortrait from './NuzlolPortrait.vue'

/**
 * The run at a glance: the mountain, what the next game is worth, the team, the game in progress
 * when the local bridge reads one, and the last lines of the journal.
 */
const props = defineProps<{
  dto: LoLNuzlolRunDto
  live: LoLNuzlolLiveStatusDto | null
}>()

const emit = defineEmits<{
  open: [uid: string]
  tab: [tab: string]
}>()

const run = computed(() => props.dto.run)
const summary = computed(() => props.dto.summary)
const team = computed(() => nuzlolTeam(run.value))
const placement = computed(() => run.value.validGames < run.value.rules.placementGames)
const pendingWheels = computed(() => run.value.wheels.filter(w => w.status === 'ready' || w.status === 'spun').length)
const roundProgress = computed(() => Math.max(0, Math.min(100, (run.value.rounds.progress / Math.max(1, run.value.rules.roundEveryLP)) * 100)))
const liveDrops = computed(() => (props.live?.drops ?? []).map(d => d.name).join(', '))
const nextEvent = computed(() => (run.value.rounds.pending > 0 ? null : run.value.nextEvent))
const capricious = computed(() => team.value.filter(c => props.dto.championStatus[c.uid]?.resting && c.whim))
const recent = computed(() => [...run.value.journal].reverse().slice(0, 8))

const kpis = computed(() => [
  { label: 'Games survécues', value: String(summary.value.survived) },
  { label: 'Bilan', value: `${summary.value.wins} V · ${summary.value.losses} D` },
  { label: 'Elo moyen', value: summary.value.avgElo || '—' },
  { label: 'Pic', value: summary.value.peakElo || '—' },
  { label: 'Champions', value: `${summary.value.alive} en vie · ${summary.value.fallen} tombés` },
  { label: 'Meilleure série', value: String(summary.value.bestStreak) },
])
</script>

<template>
  <div class="grid gap-6 lg:grid-cols-[minmax(0,1fr)_300px]">
    <div class="flex min-w-0 flex-col gap-6">
      <section
        v-if="live"
        aria-live="polite"
        class="flex flex-wrap items-center gap-3 rounded-4 bg-night px-4 py-3 text-on-night"
      >
        <UiStatus variant="live" />
        <span class="min-w-0 flex-1 text-[13.5px]">
          <template v-if="!live.counts">Cette game ne compte pas pour la run{{ live.reason ? ` : ${nuzlolPlainText(live.reason)}` : '' }}.</template>
          <template v-else>
            Game {{ live.capture ? 'de capture' : 'de la run' }} en cours.
            <template v-if="live.event && live.event.kind !== 'capture'"> {{ live.event.label }}{{ live.event.gold ? ` (+${live.event.gold} or)` : '' }}.</template>
            <template v-if="live.whim"> Caprice : build {{ live.whim }} imposé.</template>
            <template v-if="liveDrops"> Drops : {{ liveDrops }}.</template>
          </template>
        </span>
      </section>

      <dl class="m-0 grid grid-cols-2 gap-2 sm:grid-cols-3">
        <div v-for="k in kpis" :key="k.label" class="rounded-4 border border-line bg-surface px-3.5 py-3">
          <dt class="type-label text-ink-3">{{ k.label }}</dt>
          <dd class="fig m-0 mt-1 text-[18px] font-[680] text-ink">{{ k.value }}</dd>
        </div>
      </dl>

      <section class="flex flex-col gap-3 rounded-5 border border-line bg-surface p-4 shadow-card">
        <h2 class="type-title m-0 text-ink">Prochaine game</h2>
        <p v-if="run.rounds.pending > 0" class="type-body m-0 text-ink">
          <b class="font-[680]">Game de capture.</b> Gagne-la et une roue s’ouvre{{ run.rules.captureLoss === 'retry' ? ' ; perdue, la suivante rejoue la capture.' : ' ; perdue, la capture est perdue.' }}
          <span v-if="run.rounds.pending > 1" class="text-ink-2"> ({{ run.rounds.pending }} rounds en attente)</span>
        </p>
        <p v-else-if="placement" class="type-body m-0 text-ink-2">
          Placement : {{ run.validGames }}/{{ run.rules.placementGames }} games. Un round s’ouvre toutes les {{ run.rules.roundEveryWins }} victoire{{ run.rules.roundEveryWins > 1 ? 's' : '' }}.
        </p>
        <div v-else class="flex flex-col gap-1.5">
          <p class="type-body m-0 text-ink-2">
            Prochain round dans <b class="fig font-[680] text-ink">{{ Math.max(0, run.rules.roundEveryLP - run.rounds.progress) }} LP</b>.
          </p>
          <span class="h-1.5 overflow-hidden rounded-full bg-sunken">
            <span class="block h-full rounded-full bg-canopy transition-[width] duration-200 ease-out" :style="{ width: `${roundProgress}%` }" />
          </span>
        </div>
        <div v-if="nextEvent" class="flex flex-wrap items-center gap-2 rounded-3 bg-sunken px-3 py-2.5">
          <Icon :name="nextEvent.kind === 'doubleXp' ? 'lucide:chevrons-up' : 'lucide:target'" class="size-4 shrink-0 text-canopy" aria-hidden="true" />
          <span class="min-w-0 flex-1 text-[13.5px] text-ink">
            <b class="font-[680]">{{ nextEvent.kind === 'doubleXp' ? 'Double XP.' : 'Objectif.' }}</b>
            {{ nextEvent.kind === 'doubleXp' ? 'Une victoire vaut deux niveaux (trois avec le MVP).' : nextEvent.label }}
          </span>
          <span v-if="nextEvent.gold" class="fig inline-flex h-6 items-center rounded-full bg-surface px-2.5 text-[12.5px] font-[680] text-ink">+{{ nextEvent.gold }} or</span>
        </div>
        <p class="type-small m-0 text-ink-3">MVP de la game : un niveau de plus, et +{{ run.rules.mvpGold }} or.</p>
        <p v-for="c in capricious" :key="c.uid" class="type-small m-0 text-ink-2">
          <b class="font-[680] text-ink">{{ nuzlolShortName(c) }}</b> fait un caprice : s’il rejoue tout de suite, build {{ c.whim }} imposé. Joue quelqu’un d’autre pour le calmer.
        </p>
        <UiButton v-if="pendingWheels" size="sm" class="w-fit" @click="emit('tab', 'wheel')">
          <Icon name="lucide:rotate-cw" class="size-4" />
          {{ pendingWheels }} roue{{ pendingWheels > 1 ? 's' : '' }} à tourner
        </UiButton>
      </section>

      <section class="flex flex-col gap-3">
        <div class="flex items-baseline justify-between gap-2">
          <h2 class="type-title m-0 text-ink">Équipe</h2>
          <button type="button" class="cursor-pointer border-0 bg-transparent p-0 text-[13px] font-semibold text-canopy hover:underline" @click="emit('tab', 'team')">Gérer</button>
        </div>
        <ul class="m-0 grid list-none grid-cols-[repeat(auto-fill,minmax(96px,1fr))] gap-3 p-0">
          <li v-for="c in team" :key="c.uid">
            <button type="button" class="w-full cursor-pointer rounded-4 border-0 bg-transparent p-0" @click="emit('open', c.uid)">
              <NuzlolPortrait :champion-id="c.championId" :skin-num="c.skinNum" :name="nuzlolShortName(c)" :shiny="c.shiny" :level="c.level" size="sm" fluid />
            </button>
          </li>
        </ul>
      </section>

      <section class="flex flex-col gap-2">
        <div class="flex items-baseline justify-between gap-2">
          <h2 class="type-title m-0 text-ink">Derniers événements</h2>
          <button type="button" class="cursor-pointer border-0 bg-transparent p-0 text-[13px] font-semibold text-canopy hover:underline" @click="emit('tab', 'journal')">Tout le journal</button>
        </div>
        <ol class="m-0 flex list-none flex-col p-0">
          <li v-for="entry in recent" :key="entry.id" class="grid grid-cols-[92px_minmax(0,1fr)] gap-3 border-b border-line py-2 last:border-b-0">
            <span class="type-mono text-[12px] text-ink-3">{{ formatDayMonth(entry.on) }} {{ formatClock(entry.on) }}</span>
            <span class="text-[13.5px] text-ink">{{ nuzlolPlainText(entry.text) }}</span>
          </li>
        </ol>
      </section>
    </div>

    <aside class="rounded-5 border border-line bg-surface p-4 shadow-card lg:sticky lg:top-24 lg:self-start">
      <h2 class="type-title m-0 mb-2 text-ink">La montagne</h2>
      <NuzlolMountain :rank="run.rank" :peak-abs="run.peakAbs" :start-abs="run.startAbs" :normal="run.mode === 'normal'" />
    </aside>
  </div>
</template>
