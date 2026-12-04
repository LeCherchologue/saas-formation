<template>
  <div class="modal-backdrop" @click.self="close" @keydown.esc="close">
    <div ref="dialog" class="modal clay animate-fade-in" role="dialog" aria-modal="true" aria-labelledby="pay-title" tabindex="-1">
      <button class="close-btn" aria-label="Fermer" @click="close"><app-icon name="x" :size="18" /></button>

      <!-- Paiement réussi -->
      <div v-if="step === 'paid'" class="success">
        <illustration name="action-successful" :width="200" class="success-illu" />
        <h2 id="pay-title">Paiement confirmé</h2>
        <p>Votre certificat <strong>{{ certification.numero }}</strong> est disponible.</p>
        <p class="ref" v-if="reference">Référence de transaction : <code>{{ reference }}</code></p>
        <router-link :to="'/certificat/' + certification.numero" class="btn btn-primary btn-lg btn-block" @click="close">
          Voir mon certificat
        </router-link>
      </div>

      <!-- Attente de la confirmation sur le téléphone (Airtel Money) -->
      <div v-else-if="step === 'waiting'" class="waiting" aria-live="polite">
        <illustration name="mobile-pay" :width="170" class="pay-illu" />
        <h2 id="pay-title">Confirmez sur votre téléphone</h2>
        <p>Une demande de paiement de <strong>{{ priceLabel }}</strong> a été envoyée au <strong>{{ phone }}</strong>.
          Validez-la avec votre code secret Airtel Money.</p>
        <div class="spinner-row">
          <span class="spinner" aria-hidden="true"></span>
          <span>{{ timedOut ? 'Toujours pas de confirmation.' : 'En attente de votre validation…' }}</span>
        </div>
        <p v-if="error" class="form-error" role="alert">{{ error }}</p>
        <button class="btn btn-primary btn-block" :disabled="checking" @click="checkNow">
          {{ checking ? 'Vérification…' : "J'ai validé, vérifier maintenant" }}
        </button>
        <button class="btn btn-secondary btn-block cancel" @click="backToForm">Changer de numéro ou de moyen de paiement</button>
      </div>

      <!-- Choix du moyen de paiement -->
      <form v-else @submit.prevent="pay">
        <illustration name="mobile-pay" :width="150" class="pay-illu" />
        <span class="badge badge-yellow">Certification</span>
        <h2 id="pay-title">Obtenir mon certificat</h2>
        <p class="lead">Vous avez terminé toute la formation. Réglez la certification pour accéder à votre certificat officiel.</p>

        <div class="amount">
          <span>Montant</span>
          <strong>{{ priceLabel }}</strong>
        </div>

        <fieldset class="methods">
          <legend>Moyen de paiement</legend>
          <label v-for="m in methods" :key="m.id" class="method" :class="[m.id, { selected: method === m.id }]">
            <input type="radio" name="methode" :value="m.id" v-model="method" />
            <span class="method-logo" aria-hidden="true">{{ m.short }}</span>
            <span class="method-text" :class="{ off: m.maintenance }">
              <strong>{{ m.label }}</strong>
              <small>{{ m.hint }}</small>
            </span>
          </label>
        </fieldset>

        <div v-if="!inMaintenance" class="field">
          <label for="tel">Numéro {{ methodLabel }}</label>
          <input id="tel" v-model.trim="phone" type="tel" inputmode="tel" autocomplete="tel" class="clay-input"
                 placeholder="Ex : 074 12 34 56" aria-describedby="tel-help" />
          <small id="tel-help">Vous recevrez une demande de confirmation sur ce numéro.</small>
        </div>
        <p v-else class="maintenance" role="status">
          <app-icon name="alert-triangle" :size="16" />
          <span><strong>{{ methodLabel }} est en cours de maintenance.</strong> Ce moyen de paiement est momentanément indisponible : utilisez Airtel Money.</span>
        </p>

        <p v-if="error" class="form-error" role="alert">{{ error }}</p>

        <button type="submit" class="btn btn-accent btn-lg btn-block" :disabled="loading || inMaintenance">
          {{ loading ? 'Envoi de la demande…' : `Payer ${priceLabel}` }}
        </button>
      </form>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent, ref, computed, onMounted, onBeforeUnmount, PropType } from 'vue'
import AppIcon from '../layout/AppIcon.vue'
import Illustration from '../ui/Illustration.vue'
import { paymentApi, PaymentStatus } from '../../api'
import { Certification, PaymentMethod } from '../../api/types'
import { formatPrice } from '../../utils/format'

// Moov Money et Visa : en maintenance (aucune passerelle branchée), seul Airtel Money est actif.
const METHODS: { id: PaymentMethod; label: string; short: string; hint: string; maintenance?: boolean }[] = [
  { id: 'airtel_money', label: 'Airtel Money', short: 'A', hint: 'Paiement mobile' },
  { id: 'moov_money', label: 'Moov Money', short: 'M', hint: 'En maintenance', maintenance: true },
  { id: 'visa', label: 'Carte Visa', short: 'VISA', hint: 'En maintenance', maintenance: true }
]

const POLL_MS = 4000          // intervalle entre deux vérifications
const POLL_MAX_MS = 3 * 60000 // au-delà, on arrête de vérifier automatiquement

export default defineComponent({
  name: 'PaymentModal',
  components: { Illustration, AppIcon },
  props: {
    certification: { type: Object as PropType<Certification>, required: true }
  },
  emits: ['close', 'paid'],
  setup (props, { emit }) {
    const dialog = ref<HTMLElement | null>(null)
    const method = ref<PaymentMethod>('airtel_money')
    const phone = ref('')
    const step = ref<'form' | 'waiting' | 'paid'>('form')
    const loading = ref(false)
    const checking = ref(false)
    const timedOut = ref(false)
    const error = ref('')
    const reference = ref('')
    let paymentId: number | null = null
    let timer: number | undefined
    let startedAt = 0

    const inMaintenance = computed(() => !!(METHODS.find(m => m.id === method.value) || {}).maintenance)
    const methodLabel = computed(() => (METHODS.find(m => m.id === method.value) || METHODS[0]).label)
    const priceLabel = computed(() => formatPrice(props.certification.price, props.certification.currency))

    onMounted(() => { if (dialog.value) dialog.value.focus() })
    const stopPolling = () => { if (timer) window.clearTimeout(timer); timer = undefined }
    onBeforeUnmount(stopPolling)

    const close = () => { stopPolling(); emit('close') }

    const handle = (p: PaymentStatus): boolean => {
      reference.value = p.reference_transaction
      if (p.statut === 'valide') {
        stopPolling()
        step.value = 'paid'
        emit('paid', props.certification.numero)
        return true
      }
      if (p.statut === 'echoue') {
        stopPolling()
        step.value = 'form'
        error.value = 'Le paiement a été refusé ou a expiré sur votre téléphone. Vous pouvez réessayer.'
        return true
      }
      return false
    }

    const poll = async () => {
      if (paymentId === null) return
      try {
        if (handle(await paymentApi.verify(paymentId))) return
      } catch (e: any) {
        error.value = e.message
      }
      if (Date.now() - startedAt < POLL_MAX_MS) timer = window.setTimeout(poll, POLL_MS)
      else timedOut.value = true
    }

    const checkNow = async () => {
      if (paymentId === null) return
      checking.value = true
      error.value = ''
      try {
        if (!handle(await paymentApi.verify(paymentId))) error.value = 'Pas encore de confirmation. Validez la demande sur votre téléphone puis réessayez.'
      } catch (e: any) {
        error.value = e.message
      } finally {
        checking.value = false
      }
    }

    const backToForm = () => { stopPolling(); step.value = 'form'; error.value = '' }

    const pay = async () => {
      error.value = ''
      if (inMaintenance.value) return
      if (!/^\+?[0-9]{8,15}$/.test(phone.value.replace(/\s/g, ''))) {
        error.value = 'Saisissez un numéro de téléphone valide (ex. 074 12 34 56).'
        return
      }
      loading.value = true
      try {
        const p = await paymentApi.initiate(props.certification.id, method.value, phone.value)
        paymentId = p.id
        reference.value = p.reference_transaction
        if (method.value === 'airtel_money') {
          // la demande est partie sur le téléphone : on attend la validation du client
          step.value = 'waiting'
          timedOut.value = false
          startedAt = Date.now()
          timer = window.setTimeout(poll, POLL_MS)
        } else {
          handle(await paymentApi.verify(p.id))
        }
      } catch (e: any) {
        error.value = e.message
      } finally {
        loading.value = false
      }
    }

    return {
      dialog, methods: METHODS, method, phone, step, loading, checking, timedOut, error, reference,
      inMaintenance, methodLabel, priceLabel, close, pay, checkNow, backToForm
    }
  }
})
</script>

<style scoped lang="scss">
.waiting {
  text-align: center;
  display: grid;
  gap: 0.9rem;
  justify-items: center;
  p { color: var(--color-text-secondary); }
  .btn-block { width: 100%; }
}
.spinner-row { display: flex; align-items: center; gap: 0.6rem; font-weight: 600; color: var(--color-primary-ink); }
.spinner {
  width: 20px; height: 20px; border-radius: 50%;
  border: 3px solid var(--color-primary-light); border-top-color: var(--color-primary);
  animation: spin 0.8s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
@media (prefers-reduced-motion: reduce) { .spinner { animation-duration: 2s; } }

.pay-illu { width: 150px; margin-bottom: 1rem; }
.success-illu { width: 200px; margin: 0 auto 1rem; }
.modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 2000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
  background: rgba(4, 47, 46, 0.45);
  backdrop-filter: blur(4px);
}
.modal {
  position: relative;
  width: 100%;
  max-width: 480px;
  max-height: calc(100vh - 2rem);
  overflow-y: auto;
  padding: 2rem;
  border-width: 4px;
  box-shadow: var(--shadow-xl);
  &:focus { outline: none; }
  h2 { font-size: 1.5rem; margin: 0.75rem 0 0.5rem; }
}
.close-btn {
  position: absolute;
  top: 1rem;
  right: 1rem;
  width: 40px;
  height: 40px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--color-surface-3);
  box-shadow: var(--shadow-sm);
}
.lead { color: var(--color-text-secondary); }
.amount {
  margin: 1.25rem 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.25rem;
  border-radius: var(--radius-md);
  background: var(--pastel-butter);
  box-shadow: none;
  strong { font-family: var(--font-heading); font-weight: 900; font-size: 1.6rem; }
}
.methods {
  border: none;
  display: grid;
  gap: 0.6rem;
  legend { font-weight: 800; margin-bottom: 0.5rem; }
}
.method {
  display: flex;
  align-items: center;
  gap: 0.9rem;
  min-height: 60px;
  padding: 0.6rem 1rem;
  border-radius: var(--radius-md);
  border: 3px solid transparent;
  background: var(--color-surface-3);
  box-shadow: var(--shadow-pressed);
  cursor: pointer;
  transition: border-color 0.2s ease, background-color 0.2s ease, transform 0.2s var(--ease-bounce);
  input { position: absolute; opacity: 0; pointer-events: none; }
  &:focus-within { outline: 3px solid var(--color-primary-ink); outline-offset: 2px; }
  &.selected { background: var(--color-surface); border-color: var(--color-primary); box-shadow: var(--shadow-sm); transform: translateY(-1px); }
  .method-text { display: grid; small { color: var(--color-text-muted); } &.off small { color: #a16207; font-weight: 600; } }
}
.method-logo {
  min-width: 52px;
  height: 36px;
  padding: 0 0.5rem;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-heading);
  font-weight: 900;
  color: #fff;
  box-shadow: none;
}
.airtel_money .method-logo { background: #dc2626; }
.moov_money .method-logo { background: #1d4ed8; }
.visa .method-logo { background: #1a1f71; font-style: italic; font-size: 0.85rem; }

.field {
  margin-top: 1rem;
  display: grid;
  gap: 0.35rem;
  label { font-weight: 700; }
  input { min-height: 48px; padding: 0 1rem; font-size: 1rem; }
  small { color: var(--color-text-muted); }
}
.maintenance {
  margin: 1rem 0;
  display: flex;
  gap: 0.6rem;
  align-items: flex-start;
  padding: 0.75rem 0.9rem;
  border-radius: var(--radius-sm);
  background: var(--pastel-butter);
  color: #854d0e;
  font-size: 0.9rem;
  .app-icon { margin-top: 0.15rem; flex-shrink: 0; }
}
.form-error {
  background: #fee2e2;
  color: #991b1b;
  border-radius: var(--radius-sm);
  padding: 0.6rem 0.9rem;
  font-weight: 600;
  margin-bottom: 1rem;
}
.success {
  text-align: center;
  p { color: var(--color-text-secondary); margin-bottom: 0.5rem; }
  .ref { font-size: 0.85rem; margin-bottom: 1.5rem; }
}
.success-ico {
  display: inline-flex;
  width: 104px;
  height: 104px;
  align-items: center;
  justify-content: center;
  border-radius: 30px;
  background: var(--pastel-butter);
  box-shadow: var(--shadow-md);
}
</style>
