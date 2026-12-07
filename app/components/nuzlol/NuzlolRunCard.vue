<script setup lang="ts">
import { computed } from 'vue'
import { NUZLOL_MODE_LABELS, NUZLOL_STATUS_LABELS, nuzlolShortName } from '~/utils/lol-nuzlol'
import { tierTint } from '~/utils/lol-tier'
import type { LoLNuzlolRunCardDto } from '~/lib/types'
import NuzlolPortrait from './NuzlolPortrait.vue'

/**
 * A run in a list: the crew leaderboard, a player's runs, the memorial. Its team while it lives, its
 * most played champions once it is over.
 */
const props = withDefaults(defineProps<{
  run: LoLNuzlolRunCardDto
  position?: number | null
  showPlayer?: boolean
  mine?: boolean
}>(), {
  position: null,
  showPlayer: true,
  mine: false,
})

const config = useRuntimeConfig()

const live = computed(() => props.run.status === 'active' || props.run.status === 'paused' || props.run.status === 'starter')
const avatarUrl = computed(() => (props.run.player.profilePictureUrl ? `${config.public.gameOnApiUrl}/player/${props.run.player.id}/pp` : null))
const tier = computed(() => props.run.rank?.tier ?? null)
const champions = computed(() => props.run.team.slice(0, 6))
</script>

<template>
  <NuxtLink
    :to="`/nuzlol/run/${run.id}`"
    class="group grid grid-cols-[minmax(0,1fr)] gap-3 rounded-5 border border-line bg-surface p-4 text-ink no-underline shadow-card transition-[border-color] duration-[120ms] ease-out hover:border-line-strong focus-visible:outline-2 focus-visible:outline-offset-2"
  >
    <div class="flex min-w-0 items-center gap-3">
      <span v-if="position != null" class="fig inline-flex size-8 shrink-0 items-center justify-center rounded-full bg-sunken text-[15px] font-[700] text-ink">{{ position }}</span>
      <span v-if="showPlayer" class="inline-flex size-9 shrink-0 items-center justify-center overflow-hidden rounded-full bg-sunken text-[13px] font-semibold text-ink-2">
        <img v-if="avatarUrl" :src="avatarUrl" alt="" class="size-full object-cover">
        <template v-else>{{ run.player.nickname.charAt(0).toUpperCase() }}</template>
      </span>
      <span class="flex min-w-0 flex-1 flex-col">
        <span class="flex min-w-0 items-center gap-2">
          <span class="truncate text-[15px] font-[680]">{{ showPlayer ? run.player.nickname : `Run #${run.number}` }}</span>
          <UiStatus v-if="mine" variant="me" />
        </span>
        <span class="type-small truncate text-ink-3">
          {{ showPlayer ? `Run #${run.number} · ` : '' }}{{ NUZLOL_MODE_LABELS[run.mode] }} · {{ NUZLOL_STATUS_LABELS[run.status] }}
        </span>
      </span>
      <span class="flex shrink-0 flex-col items-end">
        <span class="fig text-[22px] leading-none font-[700]">{{ run.summary.survived }}</span>
        <span class="type-small text-ink-3">game{{ run.summary.survived > 1 ? 's' : '' }} survécue{{ run.summary.survived > 1 ? 's' : '' }}</span>
      </span>
    </div>

    <div class="flex flex-wrap items-center gap-x-4 gap-y-1 text-[12.5px] text-ink-2">
      <span class="inline-flex items-center gap-1.5" :style="{ '--tier': tierTint(tier) ?? undefined }">
        <span class="size-2.5 rounded-full bg-[var(--tier,var(--tier-none))]" />
        {{ run.summary.avgElo || 'Rang inconnu' }} <span class="text-ink-3">en moyenne</span>
      </span>
      <span>{{ run.summary.wins }} V · {{ run.summary.losses }} D</span>
      <span>{{ run.summary.alive }} en vie · {{ run.summary.fallen }} tombé{{ run.summary.fallen > 1 ? 's' : '' }}</span>
      <span v-if="run.summary.shinies" class="text-violet-ink">{{ run.summary.shinies }} shiny</span>
    </div>

    <div v-if="champions.length" class="flex gap-1.5 overflow-hidden" :aria-label="live ? 'Équipe' : 'Champions les plus joués'">
      <NuzlolPortrait
        v-for="c in champions"
        :key="c.uid"
        :champion-id="c.championId"
        :skin-num="c.skinNum"
        :name="nuzlolShortName(c)"
        :shiny="c.shiny"
        :level="c.level"
        :status="c.status"
        size="sm"
      />
    </div>
  </NuxtLink>
</template>
