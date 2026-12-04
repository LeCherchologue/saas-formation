<template>
  <div id="app" class="app-root">
    <app-navbar v-if="!isBare" />
    <main class="main-body" :class="{ 'lms-mode': isBare }">
      <router-view />
    </main>
    <app-footer v-if="!isBare" />
  </div>
</template>

<script lang="ts">
import { defineComponent, computed } from 'vue'
import { useRoute } from 'vue-router'
import AppNavbar from './components/layout/AppNavbar.vue'
import AppFooter from './components/layout/AppFooter.vue'

export default defineComponent({
  name: 'App',
  components: {
    AppNavbar,
    AppFooter
  },
  setup() {
    const route = useRoute()

    // Pages plein écran, sans barre de navigation ni pied de page :
    // le lecteur de formation et les pages de connexion / inscription.
    const isBare = computed(() => route.path.startsWith('/learn/') || route.meta.layout === 'bare')

    return {
      isBare
    }
  }
})
</script>

<style lang="scss">
@import './assets/styles/main.scss';

.app-root {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.main-body {
  flex: 1;

  &.lms-mode {
    display: flex;
    flex-direction: column;
  }
}
</style>
