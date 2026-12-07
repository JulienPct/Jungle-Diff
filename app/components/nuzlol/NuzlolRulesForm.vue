<script setup lang="ts">
import { computed } from 'vue'
import { useNuzlolStore } from '~/stores/nuzlol'
import type { LoLNuzlolRules } from '~/lib/types'

/**
 * The run's rules. The API sanitises whatever it receives (bounds, queues from the mode), so the
 * form only offers the knobs and their ranges; it never decides a rule itself.
 */
const props = withDefaults(defineProps<{
  modelValue: LoLNuzlolRules
  disabled?: boolean
  normal?: boolean
}>(), {
  disabled: false,
  normal: false,
})

const emit = defineEmits<{
  'update:modelValue': [rules: LoLNuzlolRules]
}>()

const store = useNuzlolStore()

type NumberKey = {
  [K in keyof LoLNuzlolRules]: LoLNuzlolRules[K] extends number ? K : never
}[keyof LoLNuzlolRules]
type BooleanKey = {
  [K in keyof LoLNuzlolRules]: LoLNuzlolRules[K] extends boolean ? K : never
}[keyof LoLNuzlolRules]

interface NumberField { key: NumberKey, label: string, hint?: string, min: number, max: number, step?: number, suffix?: string }
interface Group { title: string, numbers: NumberField[], switches: { key: BooleanKey, label: string }[] }

const GROUPS: Group[] = [
  {
    title: 'Captures',
    numbers: [
      { key: 'placementGames', label: 'Games de placement', hint: 'Elles ouvrent un round à la victoire, pas aux LP.', min: 0, max: 30 },
      { key: 'roundEveryWins', label: 'Round toutes les … victoires', hint: 'Pendant le placement.', min: 1, max: 10 },
      { key: 'roundEveryLP', label: 'Round tous les … LP', min: 10, max: 1000, step: 10, suffix: 'LP' },
      { key: 'killDropChance', label: 'Chance de drop par kill', min: 0, max: 100, step: 0.5, suffix: '%' },
      { key: 'shinyOdds', label: 'Shiny : 1 chance sur', hint: '0 désactive les shiny.', min: 0, max: 100000 },
    ],
    switches: [
      { key: 'firstGameIsCapture', label: 'La 1re game est une game de capture' },
      { key: 'dropOnDefeat', label: 'Les drops comptent même en défaite' },
    ],
  },
  {
    title: 'Équipe et morts',
    numbers: [
      { key: 'teamSize', label: 'Places dans l’équipe', min: 1, max: 10 },
      { key: 'teamChangeEvery', label: 'Un changement d’équipe toutes les … games', hint: 'Victoires et défaites comptent.', min: 1, max: 50 },
      { key: 'maxLevel', label: 'Niveau maximum', hint: 'Il ouvre l’évolution.', min: 1, max: 10 },
      { key: 'doubleXpChance', label: 'Chance qu’une game soit en double XP', hint: 'Sinon, la game porte un objectif payé en or.', min: 0, max: 100, suffix: '%' },
      { key: 'maxEggs', label: 'Œufs en couveuse', min: 1, max: 6 },
      { key: 'eggCooldown', label: 'Parents d’œuf : attente en games', hint: 'Avant qu’un parent puisse donner un autre œuf.', min: 0, max: 50 },
    ],
    switches: [
      { key: 'defeatKills', label: 'Une défaite tue le champion joué' },
      { key: 'checkBuild', label: 'Vérifier le build imposé' },
      { key: 'streakBonus', label: 'Bonus de série de victoires' },
    ],
  },
  {
    title: 'Affinité',
    numbers: [
      { key: 'obedienceLimit', label: 'Seuil de caprice', hint: 'Affinité à laquelle il n’écoute plus : rejoué tout de suite, il impose un autre build. 0 désactive.', min: 0, max: 30 },
      { key: 'affinityStart', label: 'Affinité de départ', min: 0, max: 10 },
      { key: 'affinityShiny', label: 'Affinité d’un shiny', min: 0, max: 10 },
      { key: 'neglectAfter', label: 'Triste après … games sans jouer', hint: '0 désactive.', min: 0, max: 50 },
      { key: 'leaveAfter', label: 'Peut partir après … games sans jouer', hint: '0 désactive.', min: 0, max: 50 },
      { key: 'leaveChance', label: 'Chance qu’il parte', min: 0, max: 100, suffix: '%' },
      { key: 'pcLeaveAfter', label: 'Quitte le PC après … games sans jouer', hint: 'Il part à la game suivante. 0 désactive.', min: 0, max: 100 },
    ],
    switches: [],
  },
  {
    title: 'Boutique',
    numbers: [
      { key: 'winGold', label: 'Or par victoire', min: 0, max: 5000 },
      { key: 'lossGold', label: 'Or par défaite', min: 0, max: 5000 },
      { key: 'killGold', label: 'Or par kill', min: 0, max: 1000 },
      { key: 'mvpGold', label: 'Or bonus pour le MVP', min: 0, max: 1000 },
    ],
    switches: [{ key: 'shopEnabled', label: 'Boutique activée' }],
  },
]

const CAPTURE_LOSS = [
  { value: 'lost', label: 'La capture est perdue' },
  { value: 'retry', label: 'La prochaine game rejoue la capture' },
]
const BUILD_PENALTY = [
  { value: 'noReward', label: 'Pas de récompense' },
  { value: 'none', label: 'Simple avertissement' },
]
const NORMAL_POINTS = [
  { value: 'mmr', label: 'MMR estimé' },
  { value: 'flat', label: '±15 par game' },
]

const rules = computed(() => props.modelValue)
const shopItems = computed(() => store.meta?.shopItems ?? [])

const set = <K extends keyof LoLNuzlolRules>(key: K, value: LoLNuzlolRules[K]) => {
  emit('update:modelValue', { ...props.modelValue, [key]: value })
}

const setNumber = (field: NumberField, raw: string) => {
  const value = Number(raw)
  if (!Number.isFinite(value)) return
  set(field.key, Math.min(field.max, Math.max(field.min, value)))
}

const setPrice = (id: string, raw: string) => {
  const value = Number(raw)
  if (!Number.isFinite(value)) return
  emit('update:modelValue', { ...props.modelValue, prices: { ...props.modelValue.prices, [id]: Math.max(0, Math.round(value)) } })
}
</script>

<template>
  <fieldset :disabled="disabled" class="m-0 flex min-w-0 flex-col gap-6 border-0 p-0">
    <section v-for="group in GROUPS" :key="group.title" class="flex flex-col gap-3">
      <h3 class="type-label m-0 text-ink-3">{{ group.title }}</h3>
      <div class="grid gap-3 sm:grid-cols-2">
        <label v-for="field in group.numbers" :key="field.key" class="flex flex-col gap-1">
          <span class="text-[13px] font-semibold text-ink">{{ field.label }}</span>
          <span class="relative">
            <input
              type="number"
              :min="field.min"
              :max="field.max"
              :step="field.step ?? 1"
              :value="rules[field.key]"
              class="h-9 w-full rounded-2 border border-line-strong bg-surface px-3 text-[14px] text-ink outline-none focus-visible:border-canopy disabled:opacity-60"
              :class="field.suffix ? 'pr-10' : ''"
              @change="setNumber(field, ($event.target as HTMLInputElement).value)"
            >
            <span v-if="field.suffix" class="pointer-events-none absolute top-1/2 right-3 -translate-y-1/2 text-[12px] text-ink-3">{{ field.suffix }}</span>
          </span>
          <span v-if="field.hint" class="text-[12px] text-ink-3">{{ field.hint }}</span>
        </label>
      </div>
      <div v-if="group.switches.length" class="flex flex-col gap-2.5">
        <UiSwitch
          v-for="toggle in group.switches"
          :key="toggle.key"
          :model-value="rules[toggle.key]"
          :label="toggle.label"
          :disabled="disabled"
          @update:model-value="set(toggle.key, $event)"
        />
      </div>
    </section>

    <section class="flex flex-col gap-3">
      <h3 class="type-label m-0 text-ink-3">Sanctions</h3>
      <div class="grid gap-3 sm:grid-cols-2">
        <label class="flex flex-col gap-1">
          <span class="text-[13px] font-semibold text-ink">Game de capture perdue</span>
          <select :value="rules.captureLoss" class="h-9 cursor-pointer rounded-2 border border-line-strong bg-surface px-2 text-[13px] text-ink" @change="set('captureLoss', ($event.target as HTMLSelectElement).value)">
            <option v-for="o in CAPTURE_LOSS" :key="o.value" :value="o.value">{{ o.label }}</option>
          </select>
        </label>
        <label class="flex flex-col gap-1">
          <span class="text-[13px] font-semibold text-ink">Build non respecté</span>
          <select :value="rules.buildPenalty" class="h-9 cursor-pointer rounded-2 border border-line-strong bg-surface px-2 text-[13px] text-ink" @change="set('buildPenalty', ($event.target as HTMLSelectElement).value)">
            <option v-for="o in BUILD_PENALTY" :key="o.value" :value="o.value">{{ o.label }}</option>
          </select>
        </label>
        <label v-if="normal" class="flex flex-col gap-1">
          <span class="text-[13px] font-semibold text-ink">Points en normale</span>
          <select :value="rules.normalPoints" class="h-9 cursor-pointer rounded-2 border border-line-strong bg-surface px-2 text-[13px] text-ink" @change="set('normalPoints', ($event.target as HTMLSelectElement).value)">
            <option v-for="o in NORMAL_POINTS" :key="o.value" :value="o.value">{{ o.label }}</option>
          </select>
        </label>
      </div>
    </section>

    <section v-if="rules.shopEnabled && shopItems.length" class="flex flex-col gap-3">
      <h3 class="type-label m-0 text-ink-3">Prix de la boutique</h3>
      <div class="grid gap-3 sm:grid-cols-3">
        <label v-for="item in shopItems" :key="item.id" class="flex flex-col gap-1">
          <span class="text-[13px] font-semibold text-ink">{{ item.name }}</span>
          <input
            type="number"
            min="0"
            step="10"
            :value="rules.prices[item.id] ?? item.price"
            class="h-9 rounded-2 border border-line-strong bg-surface px-3 text-[14px] text-ink outline-none focus-visible:border-canopy disabled:opacity-60"
            @change="setPrice(item.id, ($event.target as HTMLInputElement).value)"
          >
        </label>
      </div>
    </section>
  </fieldset>
</template>
