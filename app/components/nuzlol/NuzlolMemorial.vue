<script setup lang="ts">
import { computed, ref } from 'vue'
import { useNuzlolStore } from '~/stores/nuzlol'
import { getChampionIconUrl } from '~/utils/ddragon'
import { nuzlolAbsLp, nuzlolLoadingArt, nuzlolShortName } from '~/utils/lol-nuzlol'
import type { LoLNuzlolAction, LoLNuzlolActionRequest, LoLNuzlolChampion, LoLNuzlolChampionRef, LoLNuzlolRunDto } from '~/lib/types'

/**
 * The run's memorial, as the standalone NuzLoL draws it: the run's toll in a band, the last fallen
 * champion on a large headstone, every other one on a small stone beside it. A stone picks the large
 * one. A revive from the bag brings a dead champion back from here.
 */
const props = defineProps<{
  dto: LoLNuzlolRunDto
  busy?: boolean
}>()

const emit = defineEmits<{
  open: [uid: string]
  act: [action: LoLNuzlolAction, request: LoLNuzlolActionRequest]
}>()

const store = useNuzlolStore()
const run = computed(() => props.dto.run)
const version = computed(() => store.meta?.version ?? '')

const time = (iso: string | null) => (iso ? new Date(iso).getTime() : 0)
const fallen = computed(() => run.value.champions
  .filter(c => c.status !== 'alive')
  .slice()
  .sort((a, b) => time(b.diedOn) - time(a.diedOn)))
const valid = computed(() => run.value.games.filter(g => g.valid))
const deaths = computed(() => fallen.value.filter(c => c.status === 'dead').length)

/** LP over the run: from the rank before its first ranked game to now, else the sum of the known deltas. */
const lpNet = computed(() => {
  const first = run.value.games.find(g => g.absAfter != null)
  const now = nuzlolAbsLp(run.value.rank)
  if (first?.absAfter != null && now != null) return now - (first.absAfter - (first.lpDelta ?? 0))
  return valid.value.reduce((sum, g) => sum + (g.lpDelta ?? 0), 0)
})

/** The enemy champion that sent the most of the run's champions to the memorial. */
const nemesis = computed(() => {
  const count = new Map<string, { ref: LoLNuzlolChampionRef, n: number }>()
  for (const c of fallen.value) {
    if (!c.deathAgainst) continue
    const entry = count.get(c.deathAgainst.key) ?? { ref: c.deathAgainst, n: 0 }
    entry.n++
    count.set(c.deathAgainst.key, entry)
  }
  return [...count.values()].sort((a, b) => b.n - a.n)[0] ?? null
})

const picked = ref<string | null>(null)
const selected = computed(() => fallen.value.find(c => c.uid === picked.value) ?? fallen.value[0] ?? null)
const isLast = computed(() => !!selected.value && selected.value.uid === fallen.value[0]?.uid)

const iconOf = (ref: LoLNuzlolChampionRef) => {
  const id = ref.id ?? store.meta?.champions.find(c => c.key === ref.key)?.id
  return id && version.value ? getChampionIconUrl(id, version.value) : ''
}

const EPITAPHS = [
  (k: string) => `s’est fait gap par ${k}`,
  (k: string) => `n’a pas survécu à ${k}`,
  (k: string) => `est tombé face à ${k}`,
  (k: string) => `a croisé ${k} une fois de trop`,
]
/** One line per stone, picked from the uid so it never changes between two readings. */
const epitaph = (c: LoLNuzlolChampion) => {
  if (c.status === 'gone') return 'est parti, lassé d’attendre son tour'
  const killer = c.deathAgainst?.name
  if (!killer) return 'est tombé au combat'
  const i = [...c.uid].reduce((sum, ch) => sum + ch.charCodeAt(0), 0) % EPITAPHS.length
  return EPITAPHS[i]?.(killer) ?? 'est tombé au combat'
}

/** Day of the run (1 = the day it started) on which the champion fell. */
const dayOf = (c: LoLNuzlolChampion) => {
  const start = time(run.value.startedOn)
  const end = time(c.diedOn)
  return start && end ? Math.floor((end - start) / 86400000) + 1 : null
}

const kicker = computed(() => {
  const c = selected.value
  if (!c) return ''
  if (isLast.value) return c.status === 'gone' ? 'Dernier départ' : 'Dernier tombé'
  return c.status === 'gone' ? 'Parti' : 'Tombé'
})
const where = computed(() => {
  const c = selected.value
  if (!c) return ''
  const day = dayOf(c)
  return [`Run #${run.value.number}`, day ? `Jour ${day}` : null, c.deathGame ? `Game ${c.deathGame}` : null].filter(Boolean).join(' · ')
})

const signed = (n: number) => (n > 0 ? `+${n}` : `${n}`)
const revives = computed(() => run.value.inventory.revive ?? 0)
const canRevive = computed(() => props.dto.canEdit
  && (run.value.status === 'active' || run.value.status === 'paused')
  && revives.value > 0
  && selected.value?.status === 'dead')

const onArtError = (event: Event, c: LoLNuzlolChampion) => {
  const img = event.target as HTMLImageElement
  const base = nuzlolLoadingArt(c.championId, 0)
  if (img.src !== base) img.src = base
  else img.classList.add('invisible')
}
</script>

<template>
  <div class="flex flex-col gap-6">
    <dl class="m-0 flex flex-wrap border-y border-line">
      <div class="flex flex-col gap-0.5 border-r border-line py-3 pr-6 mr-6">
        <dt class="type-label text-ink-3">Tombés</dt>
        <dd class="fig m-0 text-[28px] leading-none font-[680] text-loss-ink">{{ fallen.length }}</dd>
      </div>
      <div class="flex flex-col gap-0.5 border-r border-line py-3 pr-6 mr-6">
        <dt class="type-label text-ink-3">Games jouées</dt>
        <dd class="fig m-0 text-[28px] leading-none font-[680] text-ink">{{ valid.length }}</dd>
      </div>
      <div class="flex flex-col gap-0.5 border-r border-line py-3 pr-6 mr-6">
        <dt class="type-label text-ink-3">LP gagnés</dt>
        <dd class="fig m-0 text-[28px] leading-none font-[680]" :class="lpNet >= 0 ? 'text-win-ink' : 'text-loss-ink'">{{ signed(lpNet) }}</dd>
      </div>
      <div class="flex flex-col gap-0.5 border-r border-line py-3 pr-6 mr-6">
        <dt class="type-label text-ink-3">Games / mort</dt>
        <dd class="fig m-0 text-[28px] leading-none font-[680] text-ink">{{ deaths ? (valid.length / deaths).toFixed(1).replace('.', ',') : '—' }}</dd>
      </div>
      <div class="flex flex-col gap-0.5 py-3">
        <dt class="type-label text-ink-3">Bourreau</dt>
        <dd class="m-0 flex items-center gap-2 text-[20px] leading-none font-[680] text-ink">
          <template v-if="nemesis">
            <img v-if="iconOf(nemesis.ref)" :src="iconOf(nemesis.ref)" :alt="nemesis.ref.name" class="size-7 rounded-full">
            {{ nemesis.ref.name }}
            <span class="type-mono text-[13px] text-loss-ink">×{{ nemesis.n }}</span>
          </template>
          <template v-else>—</template>
        </dd>
      </div>
    </dl>

    <div v-if="!selected" class="flex flex-col gap-1 rounded-5 bg-surface p-6 shadow-card">
      <h2 class="type-title m-0 text-ink">Personne n’est tombé.</h2>
      <p class="type-body m-0 text-ink-2">Pour l’instant. Une défaite suffit à remplir cette page.</p>
    </div>

    <div v-else class="grid gap-8 md:grid-cols-[minmax(280px,380px)_1fr] md:items-start">
      <div class="flex flex-col">
        <!-- The headstone: an arch of grey art over a night plate. -->
        <div class="relative h-[clamp(460px,62vh,640px)] overflow-hidden rounded-t-[190px] rounded-b-2 border-[6px] border-line-strong bg-night shadow-card" data-photo>
          <img
            :key="`${selected.uid}-${selected.skinNum}`"
            :src="nuzlolLoadingArt(selected.championId, selected.skinNum)"
            :alt="selected.name"
            class="absolute inset-0 size-full object-cover grayscale brightness-90"
            @error="onArtError($event, selected)"
          >
          <div class="absolute inset-x-3 bottom-3 flex flex-col gap-1 rounded-2 bg-night/90 px-3.5 py-3 text-on-night">
            <div class="flex items-baseline justify-between gap-3">
              <span class="type-label text-on-night-loss">{{ kicker }}</span>
              <span class="type-mono text-[11px] text-on-night-2">{{ where }}</span>
            </div>
            <strong class="font-wide text-[30px] leading-none font-[750] uppercase">{{ selected.name }}</strong>
            <span class="type-label text-on-night-2">{{ selected.nickname ? `${selected.nickname} · ` : '' }}Niv. {{ selected.level }}</span>
            <em class="text-[13px] text-on-night-2">{{ epitaph(selected) }}{{ selected.deathKda ? ` — ${selected.deathKda}` : '' }}</em>
            <div class="mt-1.5 flex flex-wrap items-end gap-x-5 gap-y-2 border-t border-on-night-line pt-2">
              <div class="flex flex-col">
                <span class="type-label text-on-night-2">Games</span>
                <b class="fig text-[18px] font-[680]">{{ selected.stats.games }}</b>
              </div>
              <div class="flex flex-col">
                <span class="type-label text-on-night-2">LP gagnés</span>
                <b class="fig text-[18px] font-[680]" :class="selected.stats.lp >= 0 ? 'text-on-night-win' : 'text-on-night-loss'">{{ signed(selected.stats.lp) }}</b>
              </div>
              <div class="flex flex-col">
                <span class="type-label text-on-night-2">KDA final</span>
                <b class="fig text-[18px] font-[680]">{{ selected.deathKda ? selected.deathKda.replaceAll('/', ' / ') : '—' }}</b>
              </div>
              <div v-if="selected.deathAgainst" class="ml-auto flex items-center gap-2">
                <img v-if="iconOf(selected.deathAgainst)" :src="iconOf(selected.deathAgainst)" :alt="selected.deathAgainst.name" class="size-8 rounded-full">
                <span class="flex flex-col">
                  <span class="type-label text-on-night-2">Tué par</span>
                  <b class="text-[13px] font-[700]">{{ selected.deathAgainst.name }}</b>
                </span>
              </div>
            </div>
          </div>
        </div>
        <div class="-mx-2.5 h-3.5 rounded-1 bg-line-strong shadow-card" aria-hidden="true" />
        <div class="mt-4 flex flex-wrap gap-2">
          <UiButton variant="secondary" size="sm" @click="emit('open', selected.uid)">Voir sa fiche</UiButton>
          <UiButton v-if="canRevive" variant="primary" size="sm" :busy="busy" @click="emit('act', 'use', { item: 'revive', target: selected.uid })">
            Ramener · Rappel ({{ revives }})
          </UiButton>
        </div>
      </div>

      <section class="flex flex-col gap-3">
        <h2 class="m-0 flex items-baseline gap-2 border-b border-line pb-2.5 text-ink">
          <span class="type-title">{{ fallen.length }} champion{{ fallen.length > 1 ? 's' : '' }} tombé{{ fallen.length > 1 ? 's' : '' }}</span>
          <span class="type-small text-ink-3">en {{ valid.length }} games</span>
        </h2>
        <ul class="m-0 flex list-none flex-wrap gap-3.5 p-0">
          <li v-for="c in fallen" :key="c.uid">
            <button
              type="button"
              class="relative block aspect-[2/3] w-[clamp(96px,8vw,132px)] cursor-pointer overflow-hidden rounded-t-[66px] rounded-b-1 border-[3px] bg-night p-0 text-center"
              :class="[c.uid === selected.uid ? 'border-loss' : 'border-line-strong', c.status === 'gone' ? 'border-dashed' : '']"
              :aria-pressed="c.uid === selected.uid"
              :title="`${nuzlolShortName(c)} · ${epitaph(c)}`"
              data-photo
              @click="picked = c.uid"
            >
              <img
                :src="nuzlolLoadingArt(c.championId, c.skinNum)"
                :alt="c.name"
                loading="lazy"
                class="absolute inset-0 size-full object-cover grayscale brightness-90"
                @error="onArtError($event, c)"
              >
              <span class="absolute inset-x-1 bottom-1 flex flex-col rounded-1 bg-night/90 px-1 py-1 text-on-night">
                <b class="truncate text-[12px] leading-none font-[750] uppercase">{{ c.name }}</b>
                <small class="truncate text-[10px] text-on-night-2">Niv. {{ c.level }} · {{ c.status === 'gone' ? 'parti' : c.deathAgainst?.name ?? 'défaite' }}</small>
              </span>
            </button>
          </li>
        </ul>
      </section>
    </div>
  </div>
</template>
