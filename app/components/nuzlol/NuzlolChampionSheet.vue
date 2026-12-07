<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useNuzlolVoice } from '~/composables/useNuzlolVoice'
import { useNuzlolStore } from '~/stores/nuzlol'
import { getItemIconUrl } from '~/utils/ddragon'
import { NUZLOL_HOW_LABELS, nuzlolDeathCause, nuzlolEggWait, nuzlolExtraSlots, nuzlolPlainText, nuzlolRuneIcon } from '~/utils/lol-nuzlol'
import { formatDecimal } from '~/utils/number'
import type { LoLNuzlolAction, LoLNuzlolActionRequest, LoLNuzlolChampion, LoLNuzlolRunDto } from '~/lib/types'
import NuzlolKit from './NuzlolKit.vue'
import NuzlolModal from './NuzlolModal.vue'
import NuzlolPortrait from './NuzlolPortrait.vue'

/**
 * A champion's sheet: its record, its imposed build, the extra items and runes its levels unlock,
 * and what its owner may still decide. Every choice is final, as the rules say, and goes through the API.
 */
const props = defineProps<{
  dto: LoLNuzlolRunDto
  champion: LoLNuzlolChampion
  busy?: boolean
}>()

const emit = defineEmits<{
  close: []
  act: [action: LoLNuzlolAction, request: LoLNuzlolActionRequest]
}>()

const store = useNuzlolStore()
const voice = useNuzlolVoice()

const c = computed(() => props.champion)
const run = computed(() => props.dto.run)
const playing = computed(() => run.value.status === 'active' || run.value.status === 'paused')
const editable = computed(() => props.dto.canEdit && playing.value && c.value.status === 'alive')
const inTeam = computed(() => run.value.team.includes(c.value.uid))
const status = computed(() => props.dto.championStatus[c.value.uid])
const eggWait = computed(() => nuzlolEggWait(run.value, c.value))
const version = computed(() => store.meta?.version ?? '')

const nickname = ref(c.value.nickname)
watch(() => c.value.uid, () => { nickname.value = c.value.nickname })

const stats = computed(() => {
  const s = c.value.stats
  const kda = s.deaths ? ((s.kills + s.assists) / s.deaths).toFixed(1) : (s.kills + s.assists ? 'Parfait' : '—')
  return [
    { label: 'Games', value: String(s.games) },
    { label: 'Bilan', value: `${s.wins} V · ${s.losses} D` },
    { label: 'KDA', value: `${s.kills}/${s.deaths}/${s.assists}`, hint: kda },
    { label: 'CS', value: formatDecimal(s.cs) },
    { label: 'Dégâts', value: formatDecimal(s.damage) },
    { label: 'LP', value: `${s.lp > 0 ? '+' : ''}${s.lp}` },
  ]
})

const slots = computed(() => {
  const count = nuzlolExtraSlots(c.value.level)
  return Array.from({ length: count }, (_, i) => c.value.extraItems[i] ?? 0)
})
const finishedItems = computed(() => (store.meta?.items ?? []).filter(i => i.finished).sort((a, b) => a.name.localeCompare(b.name, 'fr')))
const itemName = (id: number) => nuzlolPlainText(store.meta?.items.find(i => i.id === id)?.name ?? `Objet ${id}`)
const pickedItem = ref<Record<number, number>>({})

const keystones = computed(() => (store.meta?.runes ?? []).flatMap(t => t.keystones.map(k => ({ ...k, tree: t.name }))))
const runeOf = (id: number | null) => keystones.value.find(k => k.id === id) ?? null
const newKeystone = ref<number>(0)
const extraKeystone = ref<number>(0)

const levelPerks = computed(() => Object.entries(store.meta?.levelPerks ?? {})
  .map(([level, text]) => ({ level: Number(level), text }))
  .sort((a, b) => a.level - b.level))

// Same as the engine's ObedienceLimitOf: 0 turns obedience off.
const affinityLimit = computed(() => Math.max(0, run.value.rules.obedienceLimit))

// Level 10: the evolution, a skin among the owned ones (or the base skin) and a second life.
const canEvolve = computed(() => editable.value && c.value.level >= run.value.rules.maxLevel && !c.value.preEvolution)
const evolveSkins = computed(() => [{ num: 0, name: 'Skin de base' }, ...(props.dto.ownedSkins?.[c.value.key] ?? [])])
const evolveSkin = ref(0)
watch(() => c.value.uid, () => { evolveSkin.value = 0 })

const act = (action: LoLNuzlolAction, request: LoLNuzlolActionRequest = {}) => emit('act', action, { uid: c.value.uid, ...request })

const rename = () => {
  if (nickname.value.trim() !== c.value.nickname) act('rename', { nickname: nickname.value.trim() })
}
</script>

<template>
  <NuzlolModal @close="emit('close')">
    <template #default="{ titleId }">
      <div class="grid gap-5 p-5 md:grid-cols-[auto_minmax(0,1fr)] md:p-6">
        <button type="button" class="h-fit cursor-pointer border-0 bg-transparent p-0" title="Réécouter sa phrase" @click="voice.play(c.key)">
          <NuzlolPortrait :champion-id="c.championId" :skin-num="c.skinNum" :name="c.name" :sub="c.skinName" :shiny="c.shiny" :level="c.level" :status="c.status" size="lg" />
        </button>

        <div class="flex min-w-0 flex-col gap-4">
          <div class="pr-10">
            <p class="type-label m-0 text-ink-3">{{ NUZLOL_HOW_LABELS[c.obtainedHow] }}{{ c.obtainedGame ? ` · game ${c.obtainedGame}` : '' }}</p>
            <h2 :id="titleId" class="type-d2 m-0 mt-1 text-ink">{{ c.nickname || c.name }}</h2>
            <p class="m-0 mt-0.5 text-[13px] text-ink-2">{{ c.nickname ? `${c.name}, ` : '' }}{{ c.title }}</p>
          </div>

          <div class="flex flex-wrap gap-2">
            <span class="inline-flex h-7 items-center rounded-1 bg-neutral-soft px-2.5 text-[12.5px] font-semibold text-ink">{{ inTeam ? 'Équipe' : 'PC' }}</span>
            <span v-if="status?.resting && c.whim" class="inline-flex h-7 items-center rounded-1 bg-loss-soft px-2.5 text-[12.5px] font-semibold text-loss-ink" title="Affinité au maximum : s’il rejoue tout de suite, ce build est imposé">Capricieux · build {{ c.whim }}</span>
            <span v-if="c.preEvolution" class="inline-flex h-7 items-center rounded-1 bg-canopy-soft px-2.5 text-[12.5px] font-semibold text-ink">Évolué · 2e vie</span>
            <span v-if="c.sad" class="inline-flex h-7 items-center rounded-1 bg-loss-soft px-2.5 text-[12.5px] font-semibold text-loss-ink">Triste</span>
            <span v-if="c.revived" class="inline-flex h-7 items-center rounded-1 bg-neutral-soft px-2.5 text-[12.5px] font-semibold text-ink">Ramené {{ c.revived }}×</span>
            <span v-if="eggWait" class="inline-flex h-7 items-center rounded-1 bg-neutral-soft px-2.5 text-[12.5px] font-semibold text-ink">Parent d’œuf · encore {{ eggWait }} game{{ eggWait > 1 ? 's' : '' }}</span>
          </div>

          <div v-if="c.status === 'alive' && affinityLimit > 0" class="flex flex-col gap-1">
            <div class="flex items-baseline justify-between text-[12.5px]">
              <span class="font-semibold text-ink">Affinité</span>
              <span class="type-mono text-ink-3">{{ c.affinity }} / {{ affinityLimit }}{{ c.idle ? ` · ${c.idle} game${c.idle > 1 ? 's' : ''} sans jouer` : '' }}</span>
            </div>
            <div class="h-1.5 overflow-hidden rounded-full bg-sunken">
              <div class="h-full rounded-full bg-canopy transition-[width] duration-200 ease-out" :style="{ width: `${Math.min(100, (c.affinity / affinityLimit) * 100)}%` }" />
            </div>
            <ul v-if="status?.risks.length" class="m-0 mt-1 flex list-none flex-col gap-1 p-0">
              <li v-for="risk in status.risks" :key="risk.kind" class="text-[12.5px] text-ink-2">
                <b class="font-semibold" :class="risk.level === 'high' ? 'text-loss-ink' : 'text-ink'">{{ risk.short }}</b> — {{ risk.reason }} {{ risk.fix }}
              </li>
            </ul>
          </div>

          <p v-else-if="c.status !== 'alive'" class="m-0 rounded-3 bg-loss-soft p-3 text-[13px] text-loss-ink">
            {{ c.status === 'dead' ? 'Tombé au combat' : 'Parti' }}{{ c.deathGame ? ` à la game ${c.deathGame}` : '' }}{{ c.deathAgainst ? `, face à ${c.deathAgainst.name}` : '' }}{{ c.deathKda ? ` (${c.deathKda})` : '' }}.
            {{ nuzlolDeathCause(c.deathCause) }}
          </p>

          <dl class="m-0 grid grid-cols-3 gap-2 sm:grid-cols-6">
            <div v-for="s in stats" :key="s.label" class="rounded-3 bg-sunken px-2.5 py-2">
              <dt class="type-label text-ink-3">{{ s.label }}</dt>
              <dd class="m-0 mt-1 text-[14px] font-[680] text-ink" :title="s.hint">{{ s.value }}</dd>
            </div>
          </dl>
        </div>
      </div>

      <div class="flex flex-col gap-5 border-t border-line px-5 py-5 md:px-6">
        <section class="flex flex-col gap-2">
          <h3 class="type-title m-0 text-ink">Build imposé</h3>
          <NuzlolKit :kit="c.kit" :archetype="c.build" />
          <div v-if="c.kit2" class="mt-1 flex flex-col gap-1">
            <span class="text-[12.5px] font-semibold text-ink-2">2e build</span>
            <NuzlolKit :kit="c.kit2" />
          </div>
          <p v-if="c.pendingRecord" class="m-0 text-[12.5px] text-ink-2">
            Ta prochaine game avec {{ c.nickname || c.name }} fixe son {{ c.pendingRecord === 'second' ? '2e build (objets et rune de cette game)' : 'nouveau build : ses 6 objets, sans toucher aux runes ni aux objets en plus' }}.
          </p>
        </section>

        <section v-if="slots.length && !c.shiny" class="flex flex-col gap-2">
          <h3 class="type-title m-0 text-ink">Objets en plus <span class="type-mono text-ink-3">{{ slots.filter(Boolean).length }}/{{ slots.length }}</span></h3>
          <p class="m-0 text-[12.5px] text-ink-3">Un par niveau à partir du 2 : autorisé en plus du build, définitif une fois choisi.</p>
          <ul class="m-0 grid list-none gap-2 p-0 sm:grid-cols-2">
            <li v-for="(id, slot) in slots" :key="slot" class="flex items-center gap-2 rounded-3 border border-line px-2.5 py-2">
              <template v-if="id">
                <img v-if="version" :src="getItemIconUrl(id, version)" :alt="itemName(id)" class="size-8 rounded-1">
                <span class="min-w-0 truncate text-[13px] font-semibold text-ink">{{ itemName(id) }}</span>
              </template>
              <template v-else-if="editable && !c.shiny">
                <select
                  v-model.number="pickedItem[slot]"
                  :aria-label="`Objet en plus ${slot + 1}`"
                  class="h-9 min-w-0 flex-1 cursor-pointer rounded-2 border border-line-strong bg-surface px-2 text-[13px] text-ink"
                >
                  <option :value="undefined" disabled>Choisir un objet fini…</option>
                  <option v-for="item in finishedItems" :key="item.id" :value="item.id">{{ item.name }}</option>
                </select>
                <UiButton size="sm" :disabled="!pickedItem[slot] || busy" @click="act('extra-item', { slot, itemId: pickedItem[slot] })">Fixer</UiButton>
              </template>
              <span v-else class="text-[13px] text-ink-3">Case {{ slot + 1 }} libre</span>
            </li>
          </ul>
        </section>

        <section v-if="c.level >= 2" class="flex flex-col gap-2">
          <h3 class="type-title m-0 text-ink">Runes</h3>
          <div class="flex flex-wrap items-center gap-3 text-[13px] text-ink-2">
            <span v-if="runeOf(c.kit.keystone)" class="inline-flex items-center gap-1.5">
              <img :src="nuzlolRuneIcon(runeOf(c.kit.keystone)?.icon)" alt="" class="size-6">
              {{ runeOf(c.kit.keystone)?.name }}
            </span>
            <span v-if="c.extraKeystone && runeOf(c.extraKeystone)" class="inline-flex items-center gap-1.5">
              + <img :src="nuzlolRuneIcon(runeOf(c.extraKeystone)?.icon)" alt="" class="size-6">
              {{ runeOf(c.extraKeystone)?.name }}
            </span>
          </div>
          <div v-if="editable && !c.shiny" class="flex flex-col gap-2">
            <div v-if="!c.perksUsed.runes" class="flex flex-wrap items-center gap-2">
              <select v-model.number="newKeystone" aria-label="Nouvelle rune majeure" class="h-9 min-w-[220px] cursor-pointer rounded-2 border border-line-strong bg-surface px-2 text-[13px] text-ink">
                <option :value="0" disabled>Changer de rune majeure (1 fois)…</option>
                <option v-for="k in keystones" :key="k.id" :value="k.id">{{ k.tree }} · {{ k.name }}</option>
              </select>
              <UiButton size="sm" :disabled="!newKeystone || busy" @click="act('keystone', { keystone: newKeystone })">Changer</UiButton>
            </div>
            <div v-if="c.level >= 3 && !c.extraKeystone" class="flex flex-wrap items-center gap-2">
              <select v-model.number="extraKeystone" aria-label="2e rune majeure" class="h-9 min-w-[220px] cursor-pointer rounded-2 border border-line-strong bg-surface px-2 text-[13px] text-ink">
                <option :value="0" disabled>2e rune majeure autorisée…</option>
                <option v-for="k in keystones" :key="k.id" :value="k.id">{{ k.tree }} · {{ k.name }}</option>
              </select>
              <UiButton size="sm" :disabled="!extraKeystone || busy" @click="act('extra-keystone', { keystone: extraKeystone })">Ajouter</UiButton>
            </div>
          </div>
        </section>

        <section v-if="editable && !c.shiny && (c.level >= 5)" class="flex flex-wrap gap-2">
          <UiButton v-if="!c.perksUsed.build" size="sm" :disabled="busy" @click="act('build-perk', { perk: 'build' })">Changer son build, pas ses runes (niv. 5)</UiButton>
          <UiButton v-if="c.level >= 8 && !c.perksUsed.second" size="sm" :disabled="busy" @click="act('build-perk', { perk: 'second' })">Débloquer un 2e build (niv. 8)</UiButton>
        </section>

        <section v-if="canEvolve" class="flex flex-col gap-3 rounded-4 border border-line p-4">
          <div>
            <h3 class="type-title m-0 text-ink">Évolution</h3>
            <p class="m-0 mt-1 text-[12.5px] text-ink-2">
              Choisis son skin parmi les tiens. Il gagne une 2e vie : à sa prochaine mort, il revient au niveau 1 tel qu’il était avant (skin, build, tout).
            </p>
          </div>
          <ul class="m-0 grid list-none grid-cols-[repeat(auto-fill,minmax(84px,1fr))] gap-2 p-0" role="radiogroup" aria-label="Skin de l’évolution">
            <li v-for="skin in evolveSkins" :key="skin.num">
              <button
                type="button"
                role="radio"
                :aria-checked="evolveSkin === skin.num"
                class="w-full cursor-pointer rounded-4 border-0 bg-transparent p-0"
                @click="evolveSkin = skin.num"
              >
                <NuzlolPortrait :champion-id="c.championId" :skin-num="skin.num" :name="skin.name" size="sm" fluid :selected="evolveSkin === skin.num" />
              </button>
            </li>
          </ul>
          <p v-if="evolveSkins.length === 1" class="m-0 text-[12.5px] text-ink-3">Aucun skin de lui lu dans ta collection : lance le pont NuzLoL pour la lire.</p>
          <UiButton variant="primary" size="sm" class="w-fit" :busy="busy" @click="act('evolve', { skin: evolveSkin })">Faire évoluer</UiButton>
        </section>
        <p v-else-if="c.preEvolution" class="m-0 rounded-3 bg-canopy-soft p-3 text-[13px] text-ink">
          Évolué : à sa prochaine mort, il revient au niveau 1 avec {{ c.preEvolution.skinName }} et son build d’avant.
        </p>

        <section class="flex flex-col gap-2">
          <h3 class="type-title m-0 text-ink">Paliers</h3>
          <ol class="m-0 grid list-none gap-1 p-0">
            <li
              v-for="perk in levelPerks"
              :key="perk.level"
              class="grid grid-cols-[28px_minmax(0,1fr)] items-baseline gap-2 text-[13px]"
              :class="perk.level <= c.level ? 'text-ink' : 'text-ink-3'"
            >
              <span class="inline-flex h-6 w-6 items-center justify-center rounded-full font-mono text-[11px] font-semibold" :class="perk.level <= c.level ? 'bg-canopy text-paper' : 'bg-sunken'">{{ perk.level }}</span>
              <span>{{ perk.text }}</span>
            </li>
          </ol>
          <p v-if="c.shiny" class="m-0 text-[12.5px] text-violet-ink">Shiny : il joue ce qu’il veut, objets et runes libres.</p>
        </section>

        <p v-if="c.status === 'alive' && !inTeam && run.rules.pcLeaveAfter" class="m-0 rounded-3 bg-sunken px-3 py-2 text-[12.5px] text-ink-2">
          Au PC, son affinité est figée. Pas joué depuis {{ c.pcIdle }} game{{ c.pcIdle > 1 ? 's' : '' }} : au bout de {{ run.rules.pcLeaveAfter }}, il part à la suivante.
        </p>

        <section v-if="editable" class="flex flex-wrap items-end gap-2 border-t border-line pt-4">
          <!-- As in Pokémon: a nickname is given on arrival (in its reveal or popup) or on evolving; the sheet only offers the latter. -->
          <template v-if="c.renameOpen && c.preEvolution">
            <label class="flex min-w-[200px] flex-1 flex-col gap-1">
              <span class="text-[12.5px] font-semibold text-ink">Nouveau surnom · une seule fois, à son évolution</span>
              <input v-model="nickname" maxlength="24" class="h-9 rounded-2 border border-line-strong bg-surface px-3 text-[14px] text-ink outline-none focus-visible:border-canopy" @keydown.enter.prevent="rename">
            </label>
            <UiButton size="sm" :disabled="busy || nickname.trim() === c.nickname" @click="rename">Donner ce surnom</UiButton>
          </template>
          <UiButton size="sm" :disabled="busy" @click="act('move', { to: inTeam ? 'pc' : 'team' })">
            {{ inTeam ? 'Ranger au PC' : 'Mettre dans l’équipe' }}
          </UiButton>
        </section>
      </div>
    </template>
  </NuzlolModal>
</template>
