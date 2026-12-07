<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { useAsyncData } from '#app'
import { useGameOnLol } from '~/composables/useGameOnLol'
import { useAuthStore } from '~/stores/auth'
import { useNuzlolStore } from '~/stores/nuzlol'
import { errorStatusCode, isAbortError } from '~/lib/types/error'
import { NUZLOL_MODE_LABELS } from '~/utils/lol-nuzlol'
import type { UiSegmentedOption } from '~/components/ui/Segmented.vue'
import type { LoLNuzlolMeDto, LoLNuzlolMode, LoLNuzlolRules } from '~/lib/types'
import NuzlolRulesForm from '~/components/nuzlol/NuzlolRulesForm.vue'
import NuzlolRunCard from '~/components/nuzlol/NuzlolRunCard.vue'

/**
 * NuzLoL's hub: the crew leaderboard (anonymous upstream, so server-rendered), and for a signed-in
 * member their current run or the form that starts one, then their past runs. Everything that
 * depends on the viewer is read after mount.
 */
const api = useGameOnLol()
const auth = useAuthStore()
const store = useNuzlolStore()

const requests = new AbortController()
const me = ref<LoLNuzlolMeDto | null>(null)
const meLoading = ref(true)
const meError = ref<string | null>(null)

const mode = ref<LoLNuzlolMode>('solo')
const rules = ref<LoLNuzlolRules | null>(null)
const showRules = ref(false)
const creating = ref(false)
const createError = ref<string | null>(null)

const MODES: UiSegmentedOption<LoLNuzlolMode>[] = (['solo', 'flex', 'normal'] as const).map(value => ({ value, label: NUZLOL_MODE_LABELS[value] }))

const loadMe = async () => {
  meLoading.value = true
  meError.value = null
  try {
    await auth.initAuth()
    if (!auth.isAuthenticated) {
      me.value = null
      return
    }
    const [answer] = await Promise.all([api.getNuzlolMe(requests.signal), store.fetchMeta(requests.signal)])
    me.value = answer
    rules.value = { ...answer.defaultRules, prices: { ...answer.defaultRules.prices } }
  } catch (error) {
    if (isAbortError(error)) return
    console.error('[nuzlol] Profil NuzLoL indisponible:', error)
    meError.value = 'Ton profil NuzLoL n’a pas pu être lu.'
  } finally {
    meLoading.value = false
  }
}

onMounted(loadMe)
onBeforeUnmount(() => requests.abort())

const { data: leaderboard, status: leaderboardStatus, refresh: refreshLeaderboard } = await useAsyncData(
  'nuzlol-leaderboard',
  () => api.getNuzlolLeaderboard(),
  { default: () => [] },
)

useSeoMeta({
  title: 'NuzLoL',
  description: 'Le Nuzlocke de League of Legends du crew : un starter, des captures, et chaque défaite coûte un champion.',
})

const activeRun = computed(() => me.value?.runs.find(r => r.id === me.value?.activeRunId) ?? null)
const pastRuns = computed(() => (me.value?.runs ?? []).filter(r => r.id !== me.value?.activeRunId))

const create = async () => {
  if (!rules.value || creating.value) return
  if (activeRun.value && !window.confirm('Commencer une nouvelle run archive la run en cours. Continuer ?')) return
  creating.value = true
  createError.value = null
  try {
    // Only an admin's rules are sent; the API ignores anyone else's anyway.
    const dto = await api.createNuzlolRun(auth.isAdmin ? { mode: mode.value, rules: rules.value } : { mode: mode.value }, requests.signal)
    await navigateTo(`/nuzlol/run/${dto.run.id}`)
  } catch (error) {
    if (isAbortError(error)) return
    const status = errorStatusCode(error)
    createError.value = status === 409 || status === 503 || status === 400
      ? (error instanceof Error ? error.message : 'La run n’a pas pu être créée.')
      : 'La run n’a pas pu être créée. Réessaie dans un instant.'
  } finally {
    creating.value = false
  }
}
</script>

<template>
  <div class="mx-auto flex w-full max-w-[1200px] flex-col gap-8 px-4 py-6 md:px-6 md:py-8">
    <header class="flex flex-col gap-2">
      <p class="type-label m-0 text-ink-3">Nuzlocke · League of Legends</p>
      <h1 class="type-d1 m-0 text-ink">NuzLoL</h1>
      <p class="type-body m-0 max-w-[68ch] text-ink-2">
        Un starter tiré au sort, des champions à capturer en gagnant, et chaque défaite coûte le champion joué.
        Tes vraies games font avancer la run : JungleDiff les lit après chaque partie.
      </p>
    </header>

    <ClientOnly>
      <section v-if="meLoading" class="flex flex-col gap-3" aria-busy="true">
        <UiSkeleton class="h-6 w-48" />
        <UiSkeleton class="h-32 w-full rounded-5" />
      </section>

      <UiErrorState v-else-if="meError" title="Profil indisponible" :description="meError" retry-label="Réessayer" @retry="loadMe" />

      <section v-else-if="!auth.isAuthenticated" class="flex flex-wrap items-center justify-between gap-4 rounded-5 border border-line bg-surface p-5 shadow-card">
        <div>
          <h2 class="type-title m-0 text-ink">Lance ta run</h2>
          <p class="type-body m-0 mt-1 text-ink-2">Connecte-toi avec ton compte du crew pour démarrer une run. Celles des autres se lisent sans compte.</p>
        </div>
        <UiButton variant="primary" @click="auth.login()">Se connecter</UiButton>
      </section>

      <section v-else-if="me && !me.hasRiotAccount" class="rounded-5 border border-line bg-surface p-5 shadow-card">
        <h2 class="type-title m-0 text-ink">Il manque ton Riot ID</h2>
        <p class="type-body m-0 mt-1 text-ink-2">NuzLoL lit tes games depuis ton compte Riot : renseigne ton Riot ID dans tes paramètres.</p>
        <UiButton to="/settings" class="mt-3">Mes paramètres</UiButton>
      </section>

      <template v-else-if="me">
        <section v-if="activeRun" class="flex flex-col gap-3">
          <h2 class="type-d3 m-0 text-ink">Ta run en cours</h2>
          <NuzlolRunCard :run="activeRun" :show-player="false" />
        </section>

        <section class="flex flex-col gap-4 rounded-5 border border-line bg-surface p-5 shadow-card">
          <div class="flex flex-wrap items-end justify-between gap-3">
            <div>
              <h2 class="type-title m-0 text-ink">{{ activeRun ? 'Repartir de zéro' : 'Nouvelle run' }}</h2>
              <p class="type-small m-0 mt-1 text-ink-3">
                Seules les games de la file choisie comptent. En normale, le rang est virtuel (MMR estimé).
              </p>
            </div>
            <UiSegmented v-model="mode" :options="MODES" aria-label="File de la run" />
          </div>

          <button
            type="button"
            class="w-fit cursor-pointer border-0 bg-transparent p-0 text-[13px] font-semibold text-canopy hover:underline"
            :aria-expanded="showRules"
            @click="showRules = !showRules"
          >
            {{ showRules ? 'Masquer les règles' : auth.isAdmin ? 'Ajuster les règles' : 'Voir les règles' }}
          </button>
          <p v-if="showRules && !auth.isAdmin" class="type-small m-0 text-ink-3">Les règles sont réglées par les admins du crew.</p>
          <NuzlolRulesForm v-if="showRules && rules" v-model="rules" :disabled="!auth.isAdmin" :normal="mode === 'normal'" />

          <p v-if="createError" role="alert" class="m-0 text-[13px] text-loss-ink">{{ createError }}</p>
          <div class="flex flex-wrap items-center gap-3">
            <UiButton variant="primary" :busy="creating" :disabled="!rules" @click="create">
              <Icon name="lucide:mountain" class="size-4" />
              Tirer mes starters
            </UiButton>
            <span v-if="me.ownedSkins != null" class="type-small text-ink-3">{{ me.ownedSkins }} skins lus depuis ton client LoL</span>
            <span v-else class="type-small text-ink-3">Skins : lance le pont NuzLoL pour jouer avec les tiens</span>
          </div>
        </section>

        <section v-if="pastRuns.length" class="flex flex-col gap-3">
          <h2 class="type-d3 m-0 text-ink">Mémorial</h2>
          <div class="grid gap-3 md:grid-cols-2">
            <NuzlolRunCard v-for="run in pastRuns" :key="run.id" :run="run" :show-player="false" />
          </div>
        </section>
      </template>

      <template #fallback>
        <UiSkeleton class="h-32 w-full rounded-5" />
      </template>
    </ClientOnly>

    <section class="flex flex-col gap-3" aria-labelledby="nz-ladder-title">
      <div class="flex items-baseline justify-between gap-3">
        <h2 id="nz-ladder-title" class="type-d3 m-0 text-ink">Classement du crew</h2>
        <span class="type-small text-ink-3">Meilleure run de chacun : games survécues, puis elo moyen</span>
      </div>
      <UiErrorState
        v-if="leaderboardStatus === 'error'"
        title="Classement indisponible"
        description="L’API n’a pas répondu."
        retry-label="Réessayer"
        @retry="refreshLeaderboard()"
      />
      <UiEmptyState v-else-if="leaderboardStatus === 'success' && !leaderboard.length" title="Personne n’a encore lancé de run" description="Le premier à partir pose le premier drapeau." />
      <div v-else class="grid gap-3 md:grid-cols-2">
        <NuzlolRunCard
          v-for="entry in leaderboard"
          :key="entry.player.id"
          :run="entry.bestRun"
          :position="entry.position"
          :mine="!!me && entry.player.id === me.playerId"
        />
      </div>
    </section>
  </div>
</template>
