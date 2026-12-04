<template>
  <app-icon class="icon-3d" :name="flatName" :size="iconSize" :aria-label="alt || undefined" />
</template>

<script lang="ts">
import { defineComponent, computed } from 'vue'
import AppIcon from '../layout/AppIcon.vue'

// Le site est passé au style plat d'unDraw : les anciennes icônes 3D sont rendues
// par des icônes en trait. Le nom du composant est conservé pour ne pas toucher aux pages.
const FLAT: Record<string, string> = {
  bag: 'briefcase',
  bulb: 'lightbulb',
  calendar: 'clock',
  chart: 'bar-chart',
  clock: 'clock',
  'color-palette': 'palette',
  computer: 'code',
  leaf: 'leaf',
  'magic-trick': 'sparkles',
  medal: 'award',
  megaphone: 'trending-up',
  notebook: 'book-open',
  rocket: 'rocket',
  shield: 'shield-check',
  star: 'star',
  target: 'target',
  trophy: 'trophy'
}

export default defineComponent({
  name: 'Icon3d',
  components: { AppIcon },
  props: {
    name: { type: String, required: true },
    // taille de la boîte prévue pour l'ancienne image : l'icône en trait est plus petite
    size: { type: Number, default: 40 },
    alt: { type: String, default: '' }
  },
  setup (props) {
    const flatName = computed(() => FLAT[props.name] || 'sparkles')
    const iconSize = computed(() => Math.max(16, Math.round(props.size * 0.55)))
    return { flatName, iconSize }
  }
})
</script>
