<template>
  <img
    class="illustration"
    :src="src"
    :width="width"
    :alt="alt"
    :aria-hidden="alt ? undefined : 'true'"
    loading="lazy"
    decoding="async"
  />
</template>

<script lang="ts">
import { defineComponent, computed } from 'vue'

// Illustrations unDraw (undraw.co, licence libre pour un usage commercial),
// recolorées en sarcelle (#14b8a6) et servies depuis public/img/undraw/.
export default defineComponent({
  name: 'Illustration',
  props: {
    name: { type: String, required: true },
    width: { type: Number, default: 320 },
    // vide = décoratif (masqué aux lecteurs d'écran)
    alt: { type: String, default: '' }
  },
  setup (props) {
    const src = computed(() => `${process.env.BASE_URL}img/undraw/${props.name}.svg`)
    return { src }
  }
})
</script>
