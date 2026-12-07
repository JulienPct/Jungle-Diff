<script setup lang="ts">
import { computed, ref } from 'vue'
import { useNuzlolStore } from '~/stores/nuzlol'
import { getChampionIconUrl } from '~/utils/ddragon'
import { formatClock, formatDayMonth } from '~/utils/date'
import { NUZLOL_MODE_LABELS, nuzlolPlainText } from '~/utils/lol-nuzlol'
import { formatSigned } from '~/utils/number'
import { formatQueueShort } from '~/lib/utils/lol'
import { tierLabel } from '~/utils/lol-tier'
import type { LoLNuzlolGameRecord, LoLNuzlolMateDto, LoLNuzlolRunDto } from '~/lib/types'

/**
 * The run's memory: every game the API applied (valid or not, and why), then the journal the
 * engine writes as it goes. Newest first.
 */
const props = defineProps<{
  dto: LoLNuzlolRunDto
}>()

const store = useNuzlolStore()

type View = 'games' | 'journal'
const view = ref<View>('games')
const VIEWS = [
  { value: 'games' as const, label: 'Games' },
  { value: 'journal' as const, label: 'Journal' },
]

const FILTERS = [
  { value: 'all', label: 'Tout' },
  { value: 'capture', label: 'Captures' },
  { value: 'death', label: 'Morts' },
  { value: 'level', label: 'Niveaux' },
  { value: 'objective', label: 'Objectifs' },
  { value: 'round', label: 'Rounds' },
  { value: 'build', label: 'Builds' },
] as const
const filter = ref<typeof FILTERS[number]['value']>('all')

const version = computed(() => store.meta?.version ?? '')
const games = computed(() => [...props.dto.run.games].reverse().map(g => ({
  g,
  notes: nuzlolPlainText(notes(g).join(' · ')),
  mates: (g.matchId && props.dto.mates?.[g.matchId]) || [],
})))

/** How a mate's game went, for them. */
const mateResult = (m: LoLNuzlolMateDto) => {
  if (!m.valid) return 'ne comptait pas pour sa run'
  if (m.died) return 'mort au combat'
  return m.win ? 'victoire' : 'défaite'
}
const mateRank = (m: LoLNuzlolMateDto) => (m.rank?.tier ? tierLabel({ tier: m.rank.tier, rank: m.rank.division }) : 'Non classé')
const journal = computed(() => {
  const all = [...props.dto.run.journal].reverse()
  if (filter.value === 'all') return all
  if (filter.value === 'capture') return all.filter(e => e.type === 'capture' || e.type === 'drop' || e.type === 'egg')
  if (filter.value === 'level') return all.filter(e => e.type === 'level' || e.type === 'evolve' || e.type === 'devolve')
  if (filter.value === 'death') return all.filter(e => e.type === 'death' || e.type === 'devolve')
  return all.filter(e => e.type === filter.value)
})

const resultLabel = (g: LoLNuzlolGameRecord) => {
  if (!g.valid) return 'Hors run'
  return g.win ? 'Victoire' : 'Défaite'
}

/** What the game changed in the run, in a few words each. */
const notes = (g: LoLNuzlolGameRecord): string[] => {
  const out: string[] = []
  if (!g.valid && g.invalidReason) out.push(g.invalidReason)
  if (g.placement) out.push('Placement')
  if (g.mvp) out.push('MVP')
  if (g.event?.kind === 'doubleXp') out.push('Double XP')
  if (g.event?.kind === 'objective') out.push(g.event.done ? `Objectif réussi (+${g.event.gold} or)` : 'Objectif raté')
  if (g.capture) out.push(g.captureResult ?? 'Game de capture')
  if (g.whim) out.push(`Caprice : build ${g.whim}`)
  if (g.devolved) out.push('Évolution perdue, retour niveau 1')
  if (g.died) out.push(g.killer ? `Mort (${g.killer.name})` : 'Mort')
  if (g.levelUp) out.push(g.xp > 1 ? `Niveau ${g.levelUp} (+${g.xp})` : `Niveau ${g.levelUp}`)
  for (const d of g.drops) out.push(`Drop : ${d.name}`)
  if (g.rankUp) out.push(g.rankUp)
  if (g.buildCheck && !g.buildCheck.ok) out.push(g.whim ? 'Caprice non respecté' : 'Build non respecté')
  if (g.streakBonus) out.push(g.streakBonus)
  if (g.gold) out.push(`+${g.gold} or`)
  return out
}
</script>

<template>
  <div class="flex flex-col gap-4">
    <div class="flex flex-wrap items-center justify-between gap-3">
      <UiSegmented v-model="view" :options="VIEWS" aria-label="Afficher" />
      <div v-if="view === 'journal'" class="flex flex-wrap gap-1.5">
        <UiPlayerChip v-for="f in FILTERS" :key="f.value" :label="f.label" :active="filter === f.value" @click="filter = f.value" />
      </div>
    </div>

    <template v-if="view === 'games'">
      <UiEmptyState v-if="!games.length" title="Aucune game pour l’instant" description="Les games jouées dans la file de la run apparaissent ici après la synchronisation." :panel="false" />
      <ol v-else class="m-0 flex list-none flex-col gap-2 p-0">
        <li
          v-for="{ g, notes: summary, mates } in games"
          :key="g.gameId"
          class="grid grid-cols-[40px_minmax(0,1fr)_auto] items-center gap-x-3 gap-y-2 rounded-4 border border-line bg-surface px-3 py-2.5"
          :class="g.valid ? '' : 'opacity-70'"
        >
          <img v-if="g.championId && version" :src="getChampionIconUrl(g.championId, version)" :alt="g.championName" class="size-10 rounded-2">
          <span v-else class="size-10 rounded-2 bg-sunken" />
          <span class="flex min-w-0 flex-col gap-0.5">
            <span class="flex min-w-0 flex-wrap items-baseline gap-x-2">
              <span class="text-[14px] font-[680] text-ink">{{ g.championName }}</span>
              <span v-if="mates.length" class="inline-flex h-5 items-center gap-1 self-center rounded-full bg-sunken px-2 text-[11.5px] font-[650] text-ink-2">
                <Icon name="lucide:users" class="size-3" aria-hidden="true" />À {{ mates.length + 1 }} nuzlockers
              </span>
              <span class="type-mono text-[12px] text-ink-3">#{{ g.no }} · {{ formatQueueShort(g.queueId) }} · {{ formatDayMonth(g.endedOn) }} {{ formatClock(g.endedOn) }}</span>
            </span>
            <span class="type-small truncate text-ink-2">
              <b class="font-semibold" :class="!g.valid ? 'text-ink-3' : g.win ? 'text-win-ink' : 'text-loss-ink'">{{ resultLabel(g) }}</b>
              · {{ g.kills }}/{{ g.deaths }}/{{ g.assists }}
              <template v-if="summary"> · {{ summary }}</template>
            </span>
          </span>
          <span class="flex flex-col items-end gap-1">
            <span
              v-if="g.lpDelta != null"
              class="fig inline-flex h-6 items-center rounded-full px-2 text-[13px] font-[680]"
              :class="g.lpDelta > 0 ? 'bg-win-soft text-win-ink' : g.lpDelta < 0 ? 'bg-loss-soft text-loss-ink' : 'bg-neutral-soft text-ink-2'"
            >{{ formatSigned(g.lpDelta) }} LP</span>
            <NuxtLink v-if="g.matchId" :to="`/game/${g.matchId}/${dto.player.id}`" class="type-small text-canopy">Partie</NuxtLink>
          </span>
          <ul v-if="mates.length" class="col-span-3 m-0 flex list-none flex-col gap-1.5 border-t border-line p-0 pt-2" :aria-label="`Joué avec ${mates.length} autre${mates.length > 1 ? 's' : ''} run${mates.length > 1 ? 's' : ''}`">
            <li v-for="m in mates" :key="m.runId" class="flex flex-wrap items-center gap-x-3 gap-y-1.5 rounded-3 bg-sunken px-2.5 py-2">
              <img v-if="m.championId && version" :src="getChampionIconUrl(m.championId, version)" :alt="m.championName" class="size-7 rounded-full">
              <span class="flex min-w-0 flex-col">
                <span class="text-[13px] text-ink">
                  <b class="font-[680]">{{ m.player.nickname }}</b>
                  <span class="text-ink-3"> · {{ m.ally ? 'avec toi' : 'en face' }} · {{ m.championName }}, {{ mateResult(m) }}</span>
                </span>
                <span class="type-mono text-[11.5px] text-ink-3">Run #{{ m.number }} · {{ NUZLOL_MODE_LABELS[m.mode] ?? m.mode }} · {{ mateRank(m) }}</span>
              </span>
              <span class="ml-auto flex items-center gap-1" :aria-label="`Équipe de ${m.player.nickname} aujourd’hui`">
                <template v-for="c in m.team" :key="c.championId + c.nickname">
                  <img
                    v-if="version"
                    :src="getChampionIconUrl(c.championId, version)"
                    :alt="c.nickname || c.name"
                    :title="`${c.nickname || c.name} · niv. ${c.level}${c.shiny ? ' · shiny' : ''}`"
                    class="size-6 rounded-full"
                    :class="c.shiny ? 'ring-2 ring-violet-ink' : ''"
                  >
                </template>
              </span>
              <NuxtLink :to="`/nuzlol/run/${m.runId}`" class="type-small text-canopy">Voir sa run</NuxtLink>
            </li>
          </ul>
        </li>
      </ol>
    </template>

    <template v-else>
      <UiEmptyState v-if="!journal.length" title="Rien à raconter ici" :panel="false" />
      <ol v-else class="m-0 flex list-none flex-col p-0">
        <li v-for="entry in journal" :key="entry.id" class="grid grid-cols-[92px_minmax(0,1fr)] gap-3 border-b border-line py-2 last:border-b-0">
          <span class="type-mono text-[12px] text-ink-3">{{ formatDayMonth(entry.on) }} {{ formatClock(entry.on) }}</span>
          <span class="text-[13.5px] text-ink">
            {{ nuzlolPlainText(entry.text) }}<span v-if="entry.gameNo" class="type-mono text-ink-3"> · game {{ entry.gameNo }}</span>
          </span>
        </li>
      </ol>
    </template>
  </div>
</template>
