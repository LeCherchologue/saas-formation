<template>
  <div class="header-wrapper">
    <!-- Main Nav -->
    <header class="main-header" :class="{ scrolled: isScrolled }">
      <div class="container nav-inner">
        <!-- Debugger Logo -->
        <router-link to="/" class="brand-logo">
          <!-- The </> logo (dark brackets + mint slash, matching the brand mark) -->
          <div class="logo-icon">
            <svg viewBox="0 0 56 40" fill="none" xmlns="http://www.w3.org/2000/svg">
              <!-- Left bracket < -->
              <path d="M14 8L4 20L14 32" stroke="#134e4a" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
              <!-- Right bracket > -->
              <path d="M42 8L52 20L42 32" stroke="#134e4a" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
              <!-- Mint slash / -->
              <path d="M32 6L24 34" stroke="#14b8a6" stroke-width="4" stroke-linecap="round"/>
            </svg>
          </div>
          <div class="logo-text-block">
            <span class="logo-name">Debugger</span>
            <span class="logo-tagline">SaaS de Formation</span>
          </div>
        </router-link>

        <!-- Search -->
        <div class="nav-search" :class="{ focused: searchFocused }">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="search-icon">
            <circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/>
          </svg>
          <input
            type="text"
            placeholder="Rechercher (IA, Cybersécurité, Growth...)"
            v-model="search"
            @focus="searchFocused = true"
            @blur="searchFocused = false"
            @keyup.enter="handleSearch"
          />
          <button v-if="search" class="clear-search-btn" @click="search = ''">
            <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
              <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
            </svg>
          </button>
        </div>

        <!-- Nav Links -->
        <nav class="nav-links" :class="{ open: mobileOpen }">
          <router-link to="/courses" class="nav-link" @click="mobileOpen = false">
            <!-- Book open icon -->
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/>
            </svg>
            Catalogue
          </router-link>
          <router-link to="/plans" class="nav-link" @click="mobileOpen = false">
            <!-- Zap icon -->
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/>
            </svg>
            Tarifs
          </router-link>
          <router-link v-if="isAdmin" to="/admin" class="nav-link" @click="mobileOpen = false">
            <!-- Shield check icon -->
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/><polyline points="9 12 11 14 15 10"/>
            </svg>
            Vérifier les diplômes
          </router-link>

          <div class="mobile-dash-link">
            <template v-if="user">
              <router-link :to="spaceLink" class="btn btn-primary btn-sm" @click="mobileOpen = false">{{ spaceLabel }}</router-link>
              <button class="btn btn-secondary btn-sm" @click="logout">Déconnexion</button>
            </template>
            <template v-else>
              <router-link to="/connexion" class="btn btn-secondary btn-sm" @click="mobileOpen = false">Se connecter</router-link>
              <router-link to="/inscription" class="btn btn-primary btn-sm" @click="mobileOpen = false">Créer un compte</router-link>
            </template>
          </div>
        </nav>

        <!-- Actions -->
        <div class="nav-actions">
          <template v-if="user">
            <router-link :to="spaceLink" class="btn btn-primary btn-sm desktop-only">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M22 10v6M2 10l10-5 10 5-10 5z"/><path d="M6 12v5c3 3 9 3 12 0v-5"/>
              </svg>
              {{ spaceLabel }}
            </router-link>
            <button class="icon-btn desktop-only" :title="'Se déconnecter (' + user.email + ')'" aria-label="Se déconnecter" @click="logout">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>
            </button>
          </template>
          <template v-else>
            <router-link to="/connexion" class="nav-link desktop-only">Se connecter</router-link>
            <router-link to="/inscription" class="btn btn-primary btn-sm desktop-only">Créer un compte</router-link>
          </template>
          <button class="mobile-menu-btn" @click="mobileOpen = !mobileOpen" aria-label="Menu">
            <svg v-if="!mobileOpen" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="18" x2="21" y2="18"/>
            </svg>
            <svg v-else width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
            </svg>
          </button>
        </div>
      </div>
    </header>
  </div>
</template>

<script lang="ts">
import { defineComponent, ref, computed, onMounted, onUnmounted } from 'vue'
import { useStore } from 'vuex'
import { useRouter, useRoute } from 'vue-router'

export default defineComponent({
  name: 'AppNavbar',
  setup() {
    const store = useStore()
    const router = useRouter()
    const route = useRoute()

    const isScrolled = ref(false)
    const mobileOpen = ref(false)
    const search = ref('')
    const searchFocused = ref(false)

    const user = computed(() => store.state.user)
    const isAdmin = computed(() => store.getters.isAdmin)
    const spaceLink = computed(() => isAdmin.value ? '/admin' : '/espace')
    const spaceLabel = computed(() => isAdmin.value ? 'Administration' : `Mon espace (${store.state.myCourses.length})`)
    const logout = () => {
      store.dispatch('logout')
      mobileOpen.value = false
      router.push('/')
    }

    const onScroll = () => { isScrolled.value = window.scrollY > 20 }
    onMounted(() => window.addEventListener('scroll', onScroll))
    onUnmounted(() => window.removeEventListener('scroll', onScroll))

    const handleSearch = () => {
      if (!search.value.trim()) return
      store.commit('SET_SEARCH_QUERY', search.value)
      router.push({ path: '/courses', query: { q: search.value } })
      mobileOpen.value = false
    }

    return { isScrolled, mobileOpen, search, searchFocused, user, isAdmin, spaceLink, spaceLabel, logout, handleSearch }
  }
})
</script>

<style scoped lang="scss">
.icon-btn {
  width: 40px; height: 40px; border-radius: 12px; display: inline-flex; align-items: center; justify-content: center;
  color: var(--color-text-secondary); background: var(--color-surface-3); box-shadow: var(--shadow-sm);
  &:hover { color: var(--color-primary-ink); }
}
.mobile-dash-link { display: flex; gap: 0.5rem; flex-wrap: wrap; }
.header-wrapper {
  position: sticky;
  top: 0;
  z-index: 1000;
  width: 100%;
}







/* Main header */
.main-header {
  background-color: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
  transition: all 0.25s ease;

  &.scrolled {
    background-color: rgba(255, 255, 255, 0.92);
    backdrop-filter: blur(20px);
    border-bottom-color: var(--color-border-medium);
    box-shadow: var(--shadow-md);
  }
}

.nav-inner {
  display: flex;
  align-items: center;
  height: 68px;
  gap: 1.5rem;
}

/* Brand logo */
.brand-logo {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  flex-shrink: 0;
}

.logo-icon {
  width: 44px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo-text-block {
  display: flex;
  flex-direction: column;
  line-height: 1.1;

  .logo-name {
    font-family: var(--font-heading);
    font-size: 1.35rem;
    font-weight: 800;
    color: var(--color-text);
    letter-spacing: -0.02em;
  }

  .logo-tagline {
    font-size: 0.62rem;
    font-family: var(--font-mono);
    text-transform: uppercase;
    letter-spacing: 0.14em;
    color: var(--color-primary-ink);
    font-weight: 600;
  }
}

/* Search bar */
.nav-search {
  flex: 1;
  max-width: 380px;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background-color: var(--color-surface-2);
  border: var(--border-w) solid var(--color-border);
  border-radius: var(--radius-full);
  padding: 0.4rem 1rem;
  transition: all 0.2s ease;

  &.focused {
    border-color: var(--color-primary);
    box-shadow: 0 0 0 3px var(--color-primary-glow);
  }

  .search-icon { color: var(--color-text-muted); flex-shrink: 0; }

  input {
    flex: 1;
    background: transparent;
    border: none;
    outline: none;
    font-size: 0.88rem;
    color: var(--color-text);

    &::placeholder { color: var(--color-text-muted); }
  }

  .clear-search-btn {
    color: var(--color-text-muted);
    display: flex;
    align-items: center;
    cursor: pointer;
    &:hover { color: var(--color-text); }
  }
}

/* Nav links */
.nav-links {
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.nav-link {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.45rem 0.85rem;
  border-radius: var(--radius-md);
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--color-text-secondary);
  transition: all 0.2s ease;
  svg { stroke: currentColor; }

  &:hover {
    background-color: var(--color-surface-2);
    color: var(--color-text);
  }

  &.router-link-active {
    color: var(--color-primary-ink);
    background-color: var(--color-primary-light);
  }
}

/* Actions */
.nav-actions {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex-shrink: 0;
}

.mobile-dash-link {
  display: none;
}

.mobile-menu-btn {
  display: none;
  align-items: center;
  justify-content: center;
  color: var(--color-text);
  width: 36px;
  height: 36px;
  border-radius: var(--radius-md);
  background-color: var(--color-surface-2);
  border: var(--border-w) solid var(--color-border);
}

/* =====================================================================
   THÈME CLAY — barre de navigation flottante
   ===================================================================== */
.main-header {
  background-color: transparent;
  border-bottom: none;
  padding: 0.25rem 0 0.5rem;
  &.scrolled {
    background-color: transparent;
    backdrop-filter: none;
    box-shadow: none;
  }
}
.nav-inner {
  height: 64px;
  padding: 0 0.75rem 0 1.1rem;
  background-color: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(14px);
  border: 1px solid var(--color-border);
  border-radius: 22px;
  box-shadow: var(--shadow-md);
}
.logo-name { font-family: var(--font-heading); font-weight: 900; }
.nav-search {
  background-color: var(--color-surface-3);
  border: 2px solid transparent;
  box-shadow: var(--shadow-pressed);
  &.focused {
    background-color: var(--color-surface);
    border-color: var(--color-primary);
    box-shadow: 0 0 0 4px var(--color-primary-glow);
  }
}
.nav-link {
  min-height: 40px;
  font-family: var(--font-heading);
  font-weight: 800;
  border-radius: 14px;
  transition: background-color 0.2s ease, color 0.2s ease, transform 0.25s var(--ease-bounce);
  &:hover { background-color: var(--color-surface-3); transform: translateY(-1px); }
  &.router-link-active {
    background-color: var(--pastel-mint);
    box-shadow: none;
  }
}
.mobile-menu-btn {
  border: 1px solid var(--color-border);
  border-radius: 14px;
  box-shadow: var(--shadow-sm);
}

@media (max-width: 1020px) {
  .nav-search { max-width: 240px; }
}

@media (max-width: 820px) {
  .desktop-only { display: none; }
  .mobile-menu-btn { display: flex; }
  .nav-search { display: none; }

  .nav-links {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    position: fixed;
    top: 84px;
    left: 0;
    width: 100%;
    background-color: var(--color-surface);
    border-top: 1px solid var(--color-border);
    padding: 1.5rem;
    gap: 0.75rem;
    transform: translateX(-100%);
    opacity: 0;
    pointer-events: none;
    transition: all 0.3s ease;
    box-shadow: var(--shadow-lg);

    &.open {
      transform: translateX(0);
      opacity: 1;
      pointer-events: auto;
    }
  }

  .nav-link {
    font-size: 1rem;
    width: 100%;
    padding: 0.75rem 1rem;
  }

  .mobile-dash-link {
    display: block;
    width: 100%;
    margin-top: 0.5rem;
    padding-top: 0.75rem;
    border-top: 1px solid var(--color-border);
  }
}
</style>
