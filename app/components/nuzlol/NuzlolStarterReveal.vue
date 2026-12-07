<script setup lang="ts">
import { computed, ref } from 'vue'
import { useNuzlolVoice } from '~/composables/useNuzlolVoice'
import type { LoLNuzlolStarterOption } from '~/lib/types'
import NuzlolKit from './NuzlolKit.vue'
import NuzlolPortrait from './NuzlolPortrait.vue'

/**
 * The three starters, dealt face down and revealed one at a time, each with its voice line. The
 * draw itself happened on the API when the run was created: revealing only turns the cards.
 */
const props = defineProps<{
  options: LoLNuzlolStarterOption[]
  canEdit: boolean
  busy?: boolean
}>()

const emit = defineEmits<{
  choose: [index: number, nickname: string]
}>()

const voice = useNuzlolVoice()
const revealed = ref(props.canEdit ? 0 : props.options.length)
const picked = ref<number | null>(null)
const nickname = ref('')

const allRevealed = computed(() => revealed.value >= props.options.length)

const revealNext = () => {
  const option = props.options[revealed.value]
  if (!option) return
  revealed.value++
  voice.play(option.key)
}

const pick = (index: number) => {
  if (!props.canEdit || !allRevealed.value) return
  picked.value = index
  voice.play(props.options[index]?.key)
}

const confirm = () => {
  if (picked.value == null) return
  emit('choose', picked.value, nickname.value.trim())
}
</script>

<template>
  <section aria-labelledby="nz-starter-title" class="flex flex-col gap-5">
    <div class="flex flex-wrap items-end justify-between gap-3">
      <div>
        <p class="type-label m-0 text-ink-3">Début de l’aventure</p>
        <h2 id="nz-starter-title" class="type-d2 m-0 mt-1 text-ink">Choisis ton starter</h2>
        <p class="type-body m-0 mt-1 max-w-[60ch] text-ink-2">
          Trois champions tirés au sort. Celui que tu prends est le seul jouable au départ : les autres se gagnent en capturant.
        </p>
      </div>
      <UiButton v-if="canEdit && !allRevealed" variant="primary" @click="revealNext">
        <Icon name="lucide:eye" class="size-4" />
        Révéler le {{ revealed === 0 ? '1er' : `${revealed + 1}e` }}
      </UiButton>
    </div>

    <div class="grid gap-4 md:grid-cols-3">
      <article
        v-for="(option, index) in options"
        :key="option.key"
        class="relative flex min-w-0 flex-col gap-3 rounded-5 border bg-surface p-4 shadow-card transition-[border-color] duration-[120ms] ease-out"
        :class="picked === index ? 'border-canopy' : 'border-line'"
      >
        <template v-if="index < revealed">
          <button
            type="button"
            class="nz-turn flex cursor-pointer items-start gap-4 rounded-3 border-0 bg-transparent p-0 text-left text-ink disabled:cursor-default"
            :disabled="!canEdit || !allRevealed"
            :aria-pressed="picked === index"
            @click="pick(index)"
          >
            <NuzlolPortrait :champion-id="option.championId" :skin-num="option.skinNum" :name="option.name" :shiny="option.shiny" size="md" :selected="picked === index" />
            <span class="flex min-w-0 flex-col gap-1.5 pt-1">
              <span class="type-d3 text-ink">{{ option.name }}</span>
              <span class="text-[13px] text-ink-2">{{ option.title }}</span>
              <span class="text-[12px] text-ink-3">{{ option.skinPending ? 'Skin tiré dès que le client LoL est lu' : option.skinName }}</span>
            </span>
          </button>
          <NuzlolKit :kit="option.kit" :archetype="option.build" />
          <button
            type="button"
            class="inline-flex w-fit cursor-pointer items-center gap-1.5 rounded-1 border-0 bg-transparent p-0 text-[12.5px] font-semibold text-canopy hover:underline"
            @click="voice.play(option.key)"
          >
            <Icon name="lucide:volume-2" class="size-3.5" />
            Réécouter
          </button>
        </template>
        <div v-else class="flex min-h-[230px] flex-col items-center justify-center gap-2 rounded-3 bg-night text-on-night-2">
          <img src="~/assets/img/JungleDiff_Logo.png" alt="" class="size-12 object-contain opacity-60">
          <span class="text-[13px] font-semibold">Carte {{ index + 1 }}</span>
        </div>
      </article>
    </div>

    <form
      v-if="canEdit && allRevealed"
      class="flex flex-wrap items-end gap-3 rounded-5 bg-sunken p-4"
      @submit.prevent="confirm"
    >
      <label class="flex min-w-[220px] flex-1 flex-col gap-1.5">
        <span class="text-[13px] font-semibold text-ink">Surnom (facultatif)</span>
        <input
          v-model="nickname"
          maxlength="24"
          placeholder="Comme dans un Nuzlocke"
          class="h-10 rounded-2 border border-line-strong bg-surface px-3 text-[14px] text-ink outline-none focus-visible:border-canopy"
        >
      </label>
      <UiButton type="submit" variant="primary" :disabled="picked == null" :busy="busy">
        {{ picked == null ? 'Clique un starter' : `Partir avec ${options[picked]?.name}` }}
      </UiButton>
    </form>
  </section>
</template>

<style scoped>
.nz-turn {
  animation: nz-turn var(--d-3) var(--ease-out) both;
}

@keyframes nz-turn {
  from { opacity: 0; }
  to { opacity: 1; }
}
</style>
