<script setup>
import { ref, computed } from 'vue'


const espacios = ref([
  {
    id: 1,
    nombre: 'Sala "Inspiración"',
    descripcion: 'Espacio abierto con luz natural, ideal para trabajo individual.',
    planta: 1,
    capacidad: 1,
    precio: 15,
    imagen: new URL('@/assets/img/SALA-INSPIRACION.jpg', import.meta.url).href
  },
  {
    id: 2,
    nombre: 'Sala de Juntas "Nexus"',
    descripcion: 'Sala privada con proyector y pizarra. Perfecta para equipos.',
    planta: 2,
    capacidad: 6,
    precio: 50,
    imagen: new URL('@/assets/img/SALA-JUNTAS.jpg', import.meta.url).href
  },
  {
    id: 3,
    nombre: 'Escritorio "Foco"',
    descripcion: 'Mesa individual en zona silenciosa.',
    planta: 1,
    capacidad: 1,
    precio: 10,
    imagen: new URL('@/assets/img/ESCRITORIO-FOCO.jpg', import.meta.url).href
  },
  {
    id: 4,
    nombre: 'Aula de Formación',
    descripcion: 'Espacio amplio para talleres y cursos.',
    planta: 2,
    capacidad: 20,
    precio: 100,
    imagen: new URL('@/assets/img/AULA-FORMACIÓN.png', import.meta.url).href
  }
])


const filtroPlanta = ref('todas')
const filtroCapacidad = ref(1)


const espaciosFiltrados = computed(() => {
  return espacios.value.filter(espacio => {
    
    const pasaPlanta = filtroPlanta.value === 'todas' || espacio.planta === parseInt(filtroPlanta.value)
    
    const pasaCapacidad = espacio.capacidad >= filtroCapacidad.value
    
    return pasaPlanta && pasaCapacidad
  })
})
</script>

<template>
  <div class="espacios-container">
    <h2>Nuestros Espacios</h2>
    <p>Encuentra el lugar perfecto para trabajar hoy.</p>

    <div class="filtros">
      <div class="grupo-filtro">
        <label for="planta">Filtrar por Planta:</label>
        <select id="planta" v-model="filtroPlanta">
          <option value="todas">Todas las plantas</option>
          <option value="1">Planta 1 (Zona Silenciosa)</option>
          <option value="2">Planta 2 (Zona Grupal)</option>
        </select>
      </div>

      <div class="grupo-filtro">
        <label for="capacidad">Capacidad Mínima: {{ filtroCapacidad }} personas</label>
        <input 
          type="range" 
          id="capacidad" 
          min="1" 
          max="20" 
          v-model="filtroCapacidad"
        >
      </div>
    </div>

    <div class="grid-espacios">
      <div 
        v-for="espacio in espaciosFiltrados" 
        :key="espacio.id" 
        class="card"
      >
        <img :src="espacio.imagen" :alt="espacio.nombre">
        <div class="card-body">
          <h3>{{ espacio.nombre }}</h3>
          <p class="desc">{{ espacio.descripcion }}</p>
          <div class="detalles">
            <span>📍 Planta {{ espacio.planta }}</span>
            <span>👥 Cap. {{ espacio.capacidad }}</span>
          </div>
          <p class="precio">{{ espacio.precio }}€ / día</p>
          
          <RouterLink to="/checkout" class="btn-reservar">Reservar</RouterLink>
        </div>
      </div>
    </div>
    
    <p v-if="espaciosFiltrados.length === 0" class="no-results">
      No hay espacios que coincidan con tu búsqueda.
    </p>
  </div>
</template>

<style scoped>
.espacios-container {
  padding-top: 1rem;
}


.filtros {
  background-color: var(--nexus-card);
  padding: 1.5rem 2rem; 
  border-radius: 8px;
  margin-bottom: 2rem;
  border: 1px solid var(--nexus-btn);
  
  
  display: flex;
  justify-content: flex-start; 
  align-items: center;        
  gap: 4rem;                  
  flex-wrap: wrap;
}

.grupo-filtro {
  display: flex;
  align-items: center; 
  gap: 1rem;      

}

label {
  color: var(--nexus-text);
  font-weight: bold;
  white-space: nowrap; 
}

select {
  padding: 8px 12px;
  border-radius: 6px;
  background-color: var(--nexus-bg);
  color: var(--nexus-text);
  border: 1px solid var(--nexus-accent);
  cursor: pointer;
  font-family: var(--nexus-font);
  font-size: 0.95rem;
}

input[type="range"] {
  accent-color: var(--nexus-accent); 
  cursor: pointer;
  vertical-align: middle;
}







label {
  color: var(--nexus-accent);
  font-weight: bold;
}

select, input[type="range"] {
  margin-top: 5px;
  padding: 5px;
  border-radius: 4px;
  background-color: var(--nexus-bg);
  color: var(--nexus-text);
  border: 1px solid var(--nexus-accent);
}

.grid-espacios {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 2rem;
}

.card {
  background-color: var(--nexus-card); 
  border: 1px solid var(--nexus-btn);
  border-radius: 12px;
  overflow: hidden;
  transition: transform 0.3s, box-shadow 0.3s;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.4);
  border-color: var(--nexus-accent);
}

.card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
  opacity: 0.9; 
}

.card-body {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

h3 {
  margin: 0;
  color: var(--nexus-text);
}

.desc {
  color: #B0B5B9; 
  font-size: 0.95rem;
}

.detalles {
  display: flex;
  justify-content: space-between;
  font-size: 0.9rem;
  color: var(--nexus-accent);
}

.precio {
  font-size: 1.2rem;
  font-weight: bold;
  color: var(--nexus-text);
}

.btn-reservar {
  text-align: center;
  background-color: var(--nexus-btn); 
  color: white;
  padding: 0.8rem;
  text-decoration: none;
  border-radius: 6px;
  margin-top: auto;
  transition: background-color 0.2s;
}

.btn-reservar:hover {
  background-color: var(--nexus-accent);
}

.no-results {
  text-align: center;
  font-size: 1.2rem;
  color: var(--nexus-accent);
  margin-top: 2rem;
}
</style>