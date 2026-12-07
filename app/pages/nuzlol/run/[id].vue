<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useRoute } from '#app'
import { useGameOnLol } from '~/composables/useGameOnLol'
import { useNuzlolBridge } from '~/composables/useNuzlolBridge'
import { useNuzlolVoice } from '~/composables/useNuzlolVoice'
import { useAuthStore } from '~/stores/auth'
import { useNuzlolStore } from '~/stores/nuzlol'
import { errorStatusCode, isAbortError } from '~/lib/types/error'
import { timeAgo } from '~/utils/date'
import { NUZLOL_MODE_LABELS, NUZLOL_STATUS_LABELS, nuzlolChampion, nuzlolHeroChampion, nuzlolPlainText, nuzlolSplashArt } from '~/utils/lol-nuzlol'
import type { UiSegmentedOption } from '~/components/ui/Segmented.vue'
import type { LoLNuzlolAction, LoLNuzlolActionRequest, LoLNuzlolActionResultDto, LoLNuzlolRules, LoLNuzlolRunDto } from '~/lib/types'
import NuzlolAdventure from '~/components/nuzlol/NuzlolAdventure.vue'
import NuzlolChampionSheet from '~/components/nuzlol/NuzlolChampionSheet.vue'
import NuzlolJournal from '~/components/nuzlol/NuzlolJournal.vue'
import NuzlolMemorial from '~/components/nuzlol/NuzlolMemorial.vue'
import NuzlolRulesForm from '~/components/nuzlol/NuzlolRulesForm.vue'
import NuzlolShop from '~/components/nuzlol/NuzlolShop.vue'
import NuzlolStarterReveal from '~/components/nuzlol/NuzlolStarterReveal.vue'
import NuzlolTeam from '~/components/nuzlol/NuzlolTeam.vue'
import NuzlolToasts from '~/components/nuzlol/NuzlolToasts.vue'
import NuzlolUnlock from '~/components/nuzlol/NuzlolUnlock.vue'
import NuzlolWheel from '~/components/nuzlol/NuzlolWheel.vue'

/**
 * A run. Read after mount, since what the viewer may do (`canEdit`) depends on the session. The
 * owner's page also drives the local bridge: a game that ends asks the API to sync at once, which
 * the background job would otherwise do within a few minutes.
 */
const route = useRoute()
const api = useGameOnLol()
const store = useNuzlolStore()
const voice = useNuzlolVoice()
const auth = useAuthStore()

const runId = computed(() => Number(route.params.id))
const dto = ref<LoLNuzlolRunDto | null>(null)
const loading = ref(true)
const notFound = ref(false)
const loadError = ref<string | null>(null)
const busy = ref(false)
const syncing = ref(false)
const openUid = ref<string | null>(null)
const now = ref(0)

type Tab = 'adventure' | 'team' | 'wheel' | 'memorial' | 'shop' | 'journal' | 'rules'
const tab = ref<Tab>('adventure')

const requests = new AbortController()
let poll: ReturnType<typeof setInterval> | null = null
let clock: ReturnType<typeof setInterval> | null = null

const run = computed(() => dto.value?.run ?? null)
const live = computed(() => run.value?.status === 'active' || run.value?.status === 'paused')
// Rules are an admin setting: the API refuses the action to anyone else.
const rulesEditable = computed(() => !!dto.value?.canEdit && live.value && auth.isAdmin)
const bridgeEnabled = computed(() => !!dto.value?.canEdit && (live.value || run.value?.status === 'starter'))

const load = async (quiet = false) => {
  if (!quiet) loading.value = true
  loadError.value = null
  try {
    const answer = await api.getNuzlolRun(runId.value, requests.signal)
    if (!answer?.run) {
      notFound.value = true
      return
    }
    dto.value = answer
  } catch (error) {
    if (isAbortError(error)) return
    if (errorStatusCode(error) === 404) {
      notFound.value = true
      return
    }
    if (!quiet) {
      console.error('[nuzlol] Run indisponible:', error)
      loadError.value = 'La run n’a pas pu être lue.'
    }
  } finally {
    loading.value = false
  }
}

const apply = (result: LoLNuzlolActionResultDto, quietToasts = false) => {
  dto.value = result.run
  if (result.toasts.length && !quietToasts) store.push(result.toasts)
}

const refuse = (error: unknown, fallback: string) => {
  if (isAbortError(error)) return
  const status = errorStatusCode(error)
  const text = status >= 400 && status < 500 && error instanceof Error ? error.message : fallback
  store.push([{ kind: 'warn', title: 'Action refusée', text, icon: null }])
}

const act = async (action: LoLNuzlolAction, request: LoLNuzlolActionRequest = {}) => {
  if (busy.value) return
  busy.value = true
  try {
    // A laid egg reveals its parents in its own dialog, after the strip: its toast would give them away.
    const egg = action === 'buy' && !!request.item?.startsWith('egg_')
    apply(await api.actOnNuzlolRun(runId.value, action, request, requests.signal), egg)
  } catch (error) {
    refuse(error, 'L’API n’a pas répondu. Réessaie dans un instant.')
  } finally {
    busy.value = false
  }
}

const sync = async (refresh: boolean) => {
  if (syncing.value) return
  syncing.value = true
  try {
    apply(await api.syncNuzlolRun(runId.value, refresh, requests.signal))
  } catch (error) {
    refuse(error, 'La synchronisation a échoué.')
  } finally {
    syncing.value = false
  }
}

const bridge = useNuzlolBridge(bridgeEnabled, () => { void sync(true) })

onMounted(async () => {
  now.value = Date.now()
  clock = setInterval(() => { now.value = Date.now() }, 30000)
  // The background job applies games every few minutes; a quiet re-read keeps an open page current.
  poll = setInterval(() => {
    if (!document.hidden && !busy.value && !syncing.value && dto.value) void load(true)
  }, 60000)
  void store.fetchMeta(requests.signal).catch((error) => {
    if (!isAbortError(error)) console.error('[nuzlol] Données du patch indisponibles:', error)
  })
  await load()
})

onBeforeUnmount(() => {
  if (poll) clearInterval(poll)
  if (clock) clearInterval(clock)
  requests.abort()
})

watch(runId, () => {
  dto.value = null
  notFound.value = false
  void load()
})

const hero = computed(() => (dto.value ? nuzlolHeroChampion(dto.value) : undefined))
const heroArt = computed(() => (hero.value ? nuzlolSplashArt(hero.value.championId, hero.value.skinNum) : ''))
const openChampion = computed(() => (run.value ? nuzlolChampion(run.value, openUid.value) : undefined))
const ownedKeys = computed(() => run.value?.champions.map(c => c.key) ?? [])
const rerolls = computed(() => run.value?.inventory.reroll ?? 0)
const openWheels = computed(() => run.value?.wheels.filter(w => w.status === 'ready' || w.status === 'spun') ?? [])
const closedWheels = computed(() => (run.value?.wheels.filter(w => w.status === 'done' || w.status === 'released') ?? []).slice().reverse())
const syncedAgo = computed(() => (dto.value?.lastSyncOn && now.value ? timeAgo(dto.value.lastSyncOn, now.value) : null))
const wheelChampionName = (uid: string | null) => (run.value && uid ? nuzlolChampion(run.value, uid)?.name ?? '' : '')

const fallenCount = computed(() => run.value?.champions.filter(c => c.status !== 'alive').length ?? 0)

const TABS = computed<UiSegmentedOption<Tab>[]>(() => [
  { value: 'adventure', label: 'Aventure' },
  { value: 'team', label: 'Équipe' },
  { value: 'wheel', label: openWheels.value.length ? `Roue · ${openWheels.value.length}` : 'Roue' },
  { value: 'memorial', label: fallenCount.value ? `Mémorial · ${fallenCount.value}` : 'Mémorial' },
  { value: 'shop', label: 'Boutique' },
  { value: 'journal', label: 'Journal' },
  { value: 'rules', label: 'Règles' },
])

const setTab = (value: string) => {
  if (TABS.value.some(t => t.value === value)) tab.value = value as Tab
}

// The rules tab edits a copy; the run's own rules only change once the API accepts them.
const draftRules = ref<LoLNuzlolRules | null>(null)
watch(() => run.value?.rules, (rules) => {
  draftRules.value = rules ? { ...rules, prices: { ...rules.prices } } : null
}, { immediate: true })
const rulesChanged = computed(() => !!draftRules.value && !!run.value && JSON.stringify(draftRules.value) !== JSON.stringify(run.value.rules))

const abandon = () => {
  if (window.confirm('Abandonner la run ? Elle rejoint le mémorial et ne pourra plus avancer.')) void act('abandon')
}

const releaseWheel = (wheelId: string) => {
  if (window.confirm('Relâcher ce champion ? La capture est perdue.')) void act('wheel-release', { wheelId })
}

const VOICE_LABELS = { voices: 'Son activé', muted: 'Son coupé' } as const

useSeoMeta({
  title: () => (dto.value ? `NuzLoL · ${dto.value.player.nickname} · run #${dto.value.run.number}` : 'NuzLoL'),
  description: 'Une run NuzLoL du crew : équipe, captures, morts et montée au classement.',
})
</script>

<template>
  <div class="flex flex-col">
    <NuzlolToasts />
    <NuzlolUnlock :run="dto?.run ?? null" :editable="!!dto?.canEdit" @name="(uid, nickname) => act('rename', { uid, nickname })" />

    <div v-if="loading" class="mx-auto flex w-full max-w-[1200px] flex-col gap-4 px-4 py-8 md:px-6" aria-busy="true">
      <UiSkeleton class="h-56 w-full rounded-5" />
      <UiSkeleton class="h-10 w-80" />
      <UiSkeleton class="h-72 w-full rounded-5" />
    </div>

    <div v-else-if="notFound" class="mx-auto w-full max-w-[720px] px-4 py-12">
      <UiEmptyState title="Run introuvable" description="Elle n’existe pas, ou plus." />
      <UiButton to="/nuzlol" class="mt-3">Retour à NuzLoL</UiButton>
    </div>

    <div v-else-if="loadError || !dto || !run" class="mx-auto w-full max-w-[720px] px-4 py-12">
      <UiErrorState title="Run indisponible" :description="loadError ?? undefined" retry-label="Réessayer" @retry="load()" />
    </div>

    <template v-else>
      <section class="relative overflow-hidden bg-night text-on-night">
        <div
          v-if="heroArt"
          aria-hidden="true"
          data-photo
          class="absolute inset-0 bg-night-2 bg-cover bg-no-repeat bg-[position:right_22%] after:absolute after:inset-0 after:bg-scrim-side after:content-['']"
          :style="{ backgroundImage: `url(${heroArt})` }"
        />
        <div class="relative mx-auto flex w-full max-w-[1200px] flex-col gap-4 px-4 py-8 md:px-6 md:py-10">
          <NuxtLink to="/nuzlol" class="inline-flex w-fit items-center gap-1 text-[13px] font-semibold text-on-night-2 no-underline hover:text-on-night">
            <Icon name="lucide:arrow-left" class="size-3.5" />
            NuzLoL
          </NuxtLink>
          <div class="flex flex-col gap-1">
            <p class="type-label m-0 text-on-night-2">
              Run #{{ run.number }} · {{ NUZLOL_MODE_LABELS[run.mode] }} · {{ NUZLOL_STATUS_LABELS[run.status] }}
            </p>
            <h1 class="type-d1 m-0 text-on-night">{{ dto.player.nickname }}</h1>
            <p class="m-0 text-[14px] text-on-night-2">
              {{ dto.summary.survived }} game{{ dto.summary.survived > 1 ? 's' : '' }} survécue{{ dto.summary.survived > 1 ? 's' : '' }}
              · {{ dto.summary.avgElo || 'rang inconnu' }} en moyenne
              <template v-if="hero"> · dernier joué : {{ hero.nickname || hero.name }}</template>
            </p>
          </div>

          <div v-if="dto.canEdit" class="flex flex-wrap items-center gap-2">
            <UiButton v-if="live" variant="night" size="sm" :busy="syncing" @click="sync(true)">
              <Icon name="lucide:refresh-cw" class="size-4" />
              Synchroniser
            </UiButton>
            <UiButton v-if="run.status === 'active'" variant="night" size="sm" :disabled="busy" @click="act('pause')">Pause</UiButton>
            <UiButton v-else-if="run.status === 'paused'" variant="night" size="sm" :disabled="busy" @click="act('resume')">Reprendre</UiButton>
            <UiButton v-if="dto.canUndo" variant="night" size="sm" :disabled="busy" @click="act('undo')">
              <Icon name="lucide:undo-2" class="size-4" />
              Annuler la dernière étape
            </UiButton>
            <UiButton v-if="live || run.status === 'starter'" variant="night" size="sm" :disabled="busy" @click="abandon">Abandonner</UiButton>
            <button
              type="button"
              class="ml-auto inline-flex h-8 cursor-pointer items-center gap-1.5 rounded-2 border-0 bg-night/80 px-2.5 text-[12.5px] font-semibold text-on-night-2 hover:text-on-night"
              :aria-pressed="voice.mode.value === 'voices'"
              @click="voice.setMode(voice.mode.value === 'voices' ? 'muted' : 'voices')"
            >
              <Icon :name="voice.mode.value === 'voices' ? 'lucide:volume-2' : 'lucide:volume-x'" class="size-4" />
              {{ VOICE_LABELS[voice.mode.value] }}
            </button>
          </div>

          <p class="m-0 flex flex-wrap gap-x-3 gap-y-1 text-[12.5px] text-on-night-2">
            <span v-if="syncedAgo">Synchro {{ syncedAgo }}</span>
            <span v-if="dto.syncMessage">{{ nuzlolPlainText(dto.syncMessage) }}</span>
            <span v-if="dto.canEdit">
              Pont local :
              <template v-if="!bridge.available.value">non lancé</template>
              <template v-else-if="bridge.status.value?.client !== 'connected'">client LoL fermé</template>
              <template v-else>connecté{{ bridge.status.value?.summoner?.riotId ? ` (${bridge.status.value.summoner.riotId})` : '' }}</template>
            </span>
          </p>
        </div>
      </section>

      <div class="mx-auto flex w-full max-w-[1200px] flex-col gap-6 px-4 py-6 md:px-6 md:py-8">
        <NuzlolStarterReveal
          v-if="run.status === 'starter'"
          :options="run.starterOptions"
          :can-edit="dto.canEdit"
          :busy="busy"
          @choose="(index, nickname) => act('starter', { index, nickname })"
        />

        <template v-else>
          <div class="overflow-x-auto">
            <UiSegmented :model-value="tab" :options="TABS" aria-label="Sections de la run" @update:model-value="setTab" />
          </div>

          <NuzlolAdventure v-if="tab === 'adventure'" :dto="dto" :live="bridge.live.value" @open="openUid = $event" @tab="setTab" />

          <NuzlolTeam v-else-if="tab === 'team'" :dto="dto" :busy="busy" @open="openUid = $event" @act="act" />

          <div v-else-if="tab === 'wheel'" class="flex flex-col gap-5">
            <UiEmptyState
              v-if="!openWheels.length"
              title="Aucune roue à tourner"
              description="Gagne une game de capture pour en ouvrir une. Les drops arrivent, eux, directement dans la run."
              :panel="false"
            />
            <NuzlolWheel
              v-for="wheel in openWheels"
              :key="wheel.id"
              :wheel="wheel"
              :owned-keys="ownedKeys"
              :skins="dto.ownedSkins ?? {}"
              :can-edit="dto.canEdit && live"
              :rerolls="rerolls"
              :busy="busy"
              @spin="(reroll) => act('wheel-spin', { wheelId: wheel.id, reroll })"
              @confirm="(nickname) => act('wheel-confirm', { wheelId: wheel.id, nickname })"
              @release="releaseWheel(wheel.id)"
            />
            <section v-if="closedWheels.length" class="flex flex-col gap-2">
              <h2 class="type-title m-0 text-ink">Captures passées</h2>
              <ul class="m-0 flex list-none flex-col p-0">
                <li v-for="wheel in closedWheels" :key="wheel.id" class="flex justify-between gap-3 border-b border-line py-2 text-[13.5px] last:border-b-0">
                  <span class="text-ink">Game {{ wheel.gameNo }} · {{ wheel.status === 'done' ? wheelChampionName(wheel.resultUid) || 'capturé' : 'relâché' }}</span>
                  <span class="type-mono text-ink-3">{{ wheel.rerolls ? `${wheel.rerolls} relance${wheel.rerolls > 1 ? 's' : ''}` : '' }}</span>
                </li>
              </ul>
            </section>
          </div>

          <NuzlolMemorial v-else-if="tab === 'memorial'" :dto="dto" :busy="busy" @open="openUid = $event" @act="act" />

          <NuzlolShop v-else-if="tab === 'shop'" :dto="dto" :busy="busy" @act="act" />

          <NuzlolJournal v-else-if="tab === 'journal'" :dto="dto" />

          <section v-else-if="tab === 'rules' && draftRules" class="flex flex-col gap-4">
            <p class="type-small m-0 text-ink-3">
              {{ rulesEditable ? 'Les règles s’appliquent aux games à venir.' : dto.canEdit && live ? 'Règles de la run. Seuls les admins du crew peuvent les modifier.' : 'Règles de la run.' }}
            </p>
            <NuzlolRulesForm v-model="draftRules" :disabled="!rulesEditable" :normal="run.mode === 'normal'" />
            <div v-if="rulesEditable" class="flex gap-2">
              <UiButton variant="primary" :disabled="!rulesChanged" :busy="busy" @click="act('rules', { rules: draftRules })">Enregistrer les règles</UiButton>
              <UiButton variant="quiet" :disabled="!rulesChanged" @click="draftRules = { ...run.rules, prices: { ...run.rules.prices } }">Annuler</UiButton>
            </div>
          </section>
        </template>
      </div>

      <NuzlolChampionSheet
        v-if="openChampion"
        :dto="dto"
        :champion="openChampion"
        :busy="busy"
        @close="openUid = null"
        @act="act"
      />
    </template>
  </div>
</template>
