<template>
  <div class="auth">
    <!-- Panneau illustré (grand écran) -->
    <aside class="auth-side" aria-hidden="true">
      <router-link to="/" class="brand" tabindex="-1">
        <svg viewBox="0 0 56 40" width="40" height="29" fill="none">
          <path d="M14 8L4 20L14 32" stroke="#134e4a" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
          <path d="M42 8L52 20L42 32" stroke="#134e4a" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
          <path d="M32 6L24 34" stroke="#14b8a6" stroke-width="4" stroke-linecap="round"/>
        </svg>
        <span>Debugger</span>
      </router-link>

      <div class="side-body">
        <illustration :name="isRegister ? 'join' : 'enter-password'" :width="380" />
        <h2>{{ isRegister ? 'Apprenez gratuitement, à votre rythme' : 'Reprenez là où vous vous êtes arrêté' }}</h2>
        <ul class="side-facts">
          <li><app-icon name="check" :size="16" /> Toutes les formations en accès libre</li>
          <li><app-icon name="check" :size="16" /> Leçons, quiz et exercices, étape par étape</li>
          <li><app-icon name="check" :size="16" /> Certificat officiel à 5 100 FCFA en fin de parcours</li>
        </ul>
      </div>
    </aside>

    <!-- Formulaire -->
    <main class="auth-main">
      <div class="auth-top">
        <router-link to="/" class="back"><app-icon name="arrow-left" :size="16" /> Retour au site</router-link>
      </div>

      <div class="auth-box">
        <h1>{{ isRegister ? 'Créer un compte' : 'Connexion' }}</h1>
        <p class="lead">
          {{ isRegister ? 'Quelques informations suffisent pour commencer.' : 'Connectez-vous pour accéder à votre espace de formation.' }}
        </p>

        <p v-if="apiError" class="alert" role="alert">
          <app-icon name="alert-triangle" :size="16" /> {{ apiError }}
        </p>

        <form novalidate @submit.prevent="submit">
          <div v-if="isRegister" class="row-2">
            <div class="field" :class="{ invalid: show('prenom') }">
              <label for="prenom">Prénom</label>
              <input id="prenom" v-model.trim="form.prenom" autocomplete="given-name"
                     :aria-invalid="show('prenom')" :aria-describedby="show('prenom') ? 'prenom-err' : undefined"
                     @blur="touch('prenom')" />
              <p v-if="show('prenom')" id="prenom-err" class="err">{{ errors.prenom }}</p>
            </div>
            <div class="field" :class="{ invalid: show('nom') }">
              <label for="nom">Nom</label>
              <input id="nom" v-model.trim="form.nom" autocomplete="family-name"
                     :aria-invalid="show('nom')" :aria-describedby="show('nom') ? 'nom-err' : undefined"
                     @blur="touch('nom')" />
              <p v-if="show('nom')" id="nom-err" class="err">{{ errors.nom }}</p>
            </div>
          </div>

          <div class="field" :class="{ invalid: show('email') }">
            <label for="email">Adresse email</label>
            <input id="email" v-model.trim="form.email" type="email" inputmode="email" autocomplete="email"
                   placeholder="vous@exemple.com"
                   :aria-invalid="show('email')" :aria-describedby="show('email') ? 'email-err' : undefined"
                   @blur="touch('email')" />
            <p v-if="show('email')" id="email-err" class="err">{{ errors.email }}</p>
          </div>

          <div class="field" :class="{ invalid: show('password') }">
            <label for="password">Mot de passe</label>
            <div class="pwd">
              <input id="password" v-model="form.password" :type="showPwd ? 'text' : 'password'"
                     :autocomplete="isRegister ? 'new-password' : 'current-password'"
                     :aria-invalid="show('password')"
                     :aria-describedby="isRegister ? 'pwd-help' : (show('password') ? 'pwd-err' : undefined)"
                     @blur="touch('password')" />
              <button type="button" class="pwd-toggle" :aria-pressed="showPwd"
                      :aria-label="showPwd ? 'Masquer le mot de passe' : 'Afficher le mot de passe'"
                      @click="showPwd = !showPwd">
                <app-icon :name="showPwd ? 'eye' : 'lock'" :size="16" />
                <span>{{ showPwd ? 'Masquer' : 'Afficher' }}</span>
              </button>
            </div>
            <p v-if="show('password')" id="pwd-err" class="err">{{ errors.password }}</p>
            <div v-if="isRegister" id="pwd-help" class="strength" :class="'s' + strength">
              <span class="bars" aria-hidden="true"><i></i><i></i><i></i></span>
              <span>{{ strengthLabel }}</span>
            </div>
          </div>

          <div v-if="isRegister" class="field" :class="{ invalid: show('confirm') }">
            <label for="confirm">Confirmer le mot de passe</label>
            <input id="confirm" v-model="form.confirm" :type="showPwd ? 'text' : 'password'" autocomplete="new-password"
                   :aria-invalid="show('confirm')" :aria-describedby="show('confirm') ? 'confirm-err' : undefined"
                   @blur="touch('confirm')" />
            <p v-if="show('confirm')" id="confirm-err" class="err">{{ errors.confirm }}</p>
          </div>

          <button type="submit" class="btn btn-primary btn-lg btn-block" :disabled="loading">
            {{ loading ? 'Patientez…' : (isRegister ? 'Créer mon compte' : 'Se connecter') }}
          </button>
        </form>

        <p class="switch">
          <template v-if="isRegister">
            Déjà inscrit ? <router-link :to="{ name: 'login', query: route.query }">Se connecter</router-link>
          </template>
          <template v-else>
            Pas encore de compte ? <router-link :to="{ name: 'register', query: route.query }">Créer un compte gratuitement</router-link>
          </template>
        </p>
      </div>
    </main>
  </div>
</template>

<script lang="ts">
import { defineComponent, reactive, ref, computed, watch } from 'vue'
import { useStore } from 'vuex'
import { useRoute, useRouter } from 'vue-router'
import AppIcon from '../components/layout/AppIcon.vue'
import Illustration from '../components/ui/Illustration.vue'

type Field = 'prenom' | 'nom' | 'email' | 'password' | 'confirm'

export default defineComponent({
  name: 'LoginView',
  components: { AppIcon, Illustration },
  setup () {
    const store = useStore()
    const route = useRoute()
    const router = useRouter()

    const isRegister = computed(() => route.name === 'register')
    const form = reactive({ prenom: '', nom: '', email: '', password: '', confirm: '' })
    const touched = reactive<Record<Field, boolean>>({ prenom: false, nom: false, email: false, password: false, confirm: false })
    const submitted = ref(false)
    const showPwd = ref(false)
    const loading = ref(false)
    const apiError = ref('')

    // On repart d'un formulaire propre quand on passe de connexion à inscription
    watch(isRegister, () => {
      submitted.value = false
      apiError.value = ''
      ;(Object.keys(touched) as Field[]).forEach(k => { touched[k] = false })
    })

    const strength = computed(() => {
      const p = form.password
      if (!p) return 0
      let s = p.length >= 8 ? 1 : 0
      if (s && /[A-Z]/.test(p) && /[a-z]/.test(p)) s++
      if (s && /[0-9\W]/.test(p) && p.length >= 10) s++
      return s
    })
    const strengthLabel = computed(() => ['8 caractères minimum', 'Mot de passe correct', 'Bon mot de passe', 'Mot de passe solide'][strength.value])

    const errors = computed(() => {
      const e: Partial<Record<Field, string>> = {}
      if (isRegister.value) {
        if (!form.prenom) e.prenom = 'Indiquez votre prénom.'
        if (!form.nom) e.nom = 'Indiquez votre nom.'
      }
      if (!form.email) e.email = 'Indiquez votre adresse email.'
      else if (!/^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(form.email)) e.email = 'Adresse email invalide (ex. vous@exemple.com).'
      if (!form.password) e.password = 'Saisissez votre mot de passe.'
      else if (isRegister.value && form.password.length < 8) e.password = 'Le mot de passe doit contenir au moins 8 caractères.'
      if (isRegister.value && form.confirm !== form.password) e.confirm = 'Les deux mots de passe ne correspondent pas.'
      return e
    })

    const touch = (f: Field) => { touched[f] = true }
    const show = (f: Field) => !!errors.value[f] && (touched[f] || submitted.value)

    const submit = async () => {
      submitted.value = true
      apiError.value = ''
      const first = (['prenom', 'nom', 'email', 'password', 'confirm'] as Field[]).find(f => errors.value[f])
      if (first) {
        const el = document.getElementById(first)
        if (el) el.focus()
        return
      }
      loading.value = true
      try {
        if (isRegister.value) {
          await store.dispatch('register', { prenom: form.prenom, nom: form.nom, email: form.email, password: form.password })
        } else {
          await store.dispatch('login', { email: form.email, password: form.password })
        }
        const redirect = typeof route.query.redirect === 'string' && route.query.redirect.startsWith('/') ? route.query.redirect : ''
        router.replace(redirect || (store.getters.isAdmin ? '/admin' : '/espace'))
      } catch (e: any) {
        apiError.value = e.status === 401 ? 'Email ou mot de passe incorrect.' : e.message
      } finally {
        loading.value = false
      }
    }

    return { route, isRegister, form, errors, show, touch, showPwd, loading, apiError, submit, strength, strengthLabel }
  }
})
</script>

<style scoped lang="scss">
.auth {
  min-height: 100vh;
  display: grid;
  grid-template-columns: minmax(380px, 1fr) minmax(0, 1.1fr);
  background: var(--color-surface);
}

/* Panneau illustré */
.auth-side {
  display: flex;
  flex-direction: column;
  padding: 2rem 3rem;
  background: #e8f6f3;
}
.brand {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  font-family: var(--font-heading);
  font-weight: 900;
  font-size: 1.3rem;
}
.side-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  max-width: 440px;
  margin: 0 auto;
  .illustration { width: 100%; max-width: 380px; margin: 0 auto 2.5rem; }
  h2 { font-size: 1.6rem; margin-bottom: 1rem; text-wrap: balance; }
}
.side-facts {
  list-style: none;
  display: grid;
  gap: 0.6rem;
  li { display: flex; align-items: center; gap: 0.6rem; color: var(--color-text-secondary); font-weight: 500; }
  .app-icon { color: var(--color-primary-ink); }
}

/* Formulaire */
.auth-main {
  display: flex;
  flex-direction: column;
  padding: 2rem 1.5rem;
}
.auth-top { display: flex; justify-content: flex-end; }
.back {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  min-height: 44px;
  font-weight: 600;
  color: var(--color-text-secondary);
  &:hover { color: var(--color-primary-ink); }
}
.auth-box {
  flex: 1;
  width: 100%;
  max-width: 420px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 2rem 0;
  h1 { font-size: 2rem; margin-bottom: 0.4rem; }
}
.lead { color: var(--color-text-secondary); margin-bottom: 1.75rem; }

form { display: grid; gap: 1.1rem; }
.row-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }

.field {
  display: grid;
  gap: 0.4rem;
  label { font-weight: 600; font-size: 0.92rem; }
  input {
    width: 100%;
    min-height: 48px;
    padding: 0 0.95rem;
    font-size: 1rem;
    color: var(--color-text);
    background: var(--color-surface);
    border: 1px solid #c9d8d5;
    border-radius: var(--radius-md);
    transition: border-color 0.15s ease, box-shadow 0.15s ease;
    &::placeholder { color: #8aa19d; }
    &:hover { border-color: #9fb7b3; }
    &:focus { outline: none; border-color: var(--color-primary-dark); box-shadow: 0 0 0 3px var(--color-primary-glow); }
  }
  &.invalid input { border-color: #dc2626; &:focus { box-shadow: 0 0 0 3px rgba(220, 38, 38, 0.15); } }
}
.err { color: #b91c1c; font-size: 0.85rem; font-weight: 500; }

.pwd {
  position: relative;
  input { padding-right: 7rem; }
}
.pwd-toggle {
  position: absolute;
  top: 50%;
  right: 6px;
  transform: translateY(-50%);
  min-height: 36px;
  padding: 0 0.7rem;
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  border-radius: var(--radius-sm);
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--color-text-secondary);
  &:hover { background: var(--color-surface-3); color: var(--color-text); }
}

.strength {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-size: 0.82rem;
  color: var(--color-text-muted);
  .bars { display: inline-flex; gap: 4px; }
  i { width: 28px; height: 4px; border-radius: 2px; background: var(--color-border); }
  &.s1 i:nth-child(-n+1), &.s2 i:nth-child(-n+2), &.s3 i:nth-child(-n+3) { background: var(--color-primary); }
}

.alert {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1.25rem;
  padding: 0.75rem 1rem;
  border-radius: var(--radius-md);
  background: #fef2f2;
  color: #991b1b;
  font-weight: 600;
  font-size: 0.92rem;
}

.btn-block { margin-top: 0.4rem; }

.switch {
  margin-top: 1.5rem;
  text-align: center;
  color: var(--color-text-secondary);
  a { color: var(--color-primary-ink); font-weight: 700; text-decoration: underline; text-underline-offset: 3px; }
}

@media (max-width: 900px) {
  .auth { grid-template-columns: 1fr; }
  .auth-side { display: none; }
}
@media (max-width: 480px) {
  .row-2 { grid-template-columns: 1fr; }
  .auth-box h1 { font-size: 1.7rem; }
}
</style>
