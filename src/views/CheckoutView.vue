<script setup>
import { ref } from 'vue'


const datos = ref({
  nombre: '',
  email: '',
  tarjeta: ''
})


const procesando = ref(false)
const completado = ref(false)


const procesarPago = () => {
  if (!datos.value.nombre || !datos.value.email) return // Validación simple
  
  procesando.value = true
  

  setTimeout(() => {
    procesando.value = false
    completado.value = true
  }, 2000)
}
</script>

<template>
  <div class="checkout-container">
    
    <div v-if="!completado" class="form-section">
      <h2>Finalizar Reserva</h2>
      <p class="inc">Completa tus datos para asegurar tu espacio en Nexus.</p>

      <div class="layout-grid">
        <form @submit.prevent="procesarPago" class="payment-form">
          <div class="form-group">
            <label>Nombre Completo</label>
            <input v-model="datos.nombre" type="text" placeholder="Ej: Ana García" required>
          </div>

          <div class="form-group">
            <label>Correo Electrónico</label>
            <input v-model="datos.email" type="email" placeholder="ana@ejemplo.com" required>
          </div>

          <div class="form-group">
            <label>Número de Tarjeta </label>
            <input v-model="datos.tarjeta" type="text" placeholder="**** **** **** ****">
          </div>

          <button type="submit" class="btn-pagar" :disabled="procesando">
            {{ procesando ? 'Procesando...' : 'Confirmar y Pagar' }}
          </button>
        </form>

        <div class="resumen-card">
          <h3>Resumen del Pedido</h3>
          <div class="item">
            <span>Reserva de Espacio</span>
            <span>25.00€</span>
          </div>
          <div class="item">
            <span>Servicio de Café</span>
            <span>3.50€</span>
          </div>
          <hr>
          <div class="total">
            <span>Total</span>
            <span>28.50€</span>
          </div>
        </div>
      </div>
    </div>

    <div v-else class="success-message">
      <div class="icon-check">✅</div>
      <h2>¡Reserva Confirmada!</h2>
      <p>Gracias, <strong>{{ datos.nombre }}</strong>.</p>
      <p>Hemos enviado los detalles de acceso a: {{ datos.email }}</p>
      <a href="/" class="btn-volver">Volver al Inicio</a>
    </div>

  </div>
</template>


<style scoped>
.checkout-container {
  padding-top: 1rem;
  max-width: 900px;
  margin: 0 auto;
}

.layout-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 3rem;
  margin-top: 2rem;
}

@media (max-width: 768px) {
  .layout-grid {
    grid-template-columns: 1fr;
  }
}

.form-group {
  margin-bottom: 1.5rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: bold;
  
}

input {
  width: 100%;
  padding: 12px;
  background-color: var(--nexus-bg);
  border: 1px solid var(--nexus-btn);
  color: var(--nexus-text-h2);
  border-radius: 6px;
  font-size: 1rem;
}

input:focus {
  outline: none;
  border-color: var(--nexus-accent);
}

.btn-pagar {
  width: 100%;
  padding: 14px;
  background-color: var(--nexus-btn);
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 1.1rem;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.3s;
}

.btn-pagar:hover {
  background-color: var(--nexus-accent);
}

.btn-pagar:disabled {
  background-color: #555;
  cursor: not-allowed;
}


.resumen-card {
  background: var(--nexus-card);
  padding: 1.5rem;
  border-radius: 12px;
  height: fit-content;
  border: 1px solid var(--nexus-btn);
}

.item, .total {
  display: flex;
  justify-content: space-between;
  margin-bottom: 1rem;
}

.total {
  font-weight: bold;
  font-size: 1.2rem;
  color: var(--nexus-text);
  margin-top: 1rem;
  border-top: 1px solid var(--nexus-btn);
  padding-top: 1rem;
}

.inc{
  color: var(--nexus-text-h2);
}

.success-message {
  text-align: center;
  padding: 4rem 2rem;
  background: var(--nexus-card);
  border-radius: 12px;
  border: 1px solid var(--nexus-btn);
  color: var(--nexus-text);
}

.success-message h2, p {
  color: var(--nexus-text);
}

.icon-check {
  font-size: 4rem;
  margin-bottom: 1rem;
}

.btn-volver {
  display: inline-block;
  margin-top: 2rem;
  color: var(--nexus-text-h2);
  background-color: var(--nexus-bg);
  text-decoration: none;
  font-weight: bold;
  border: 1px solid var(--nexus-accent);
  padding: 10px 20px;
  border-radius: 6px;
}

.btn-volver:hover {
  background-color: var(--nexus-accent);
  color: var(--nexus-bg);
}
</style>