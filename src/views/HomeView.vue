<script setup>

</script>

<template>
  <div class="home">
    <div class="hero">
      <h1>Bienvenido a Nexus</h1>
      <p class="subtitle">Mucho más que una librería. Tu espacio de cultura, trabajo y café.</p>
    </div>

    <div class="content-grid">
      
      <div class="row">
        <div class="col-text">
          <h2>Un espacio multifuncional</h2>
          <p>
            En Nexus fusionamos lo mejor de tres mundos. Disfruta de nuestra amplia colección literaria, 
            relájate en nuestra cafetería de especialidad o concéntrate en nuestros espacios de coworking diseñados para tu productividad.
          </p>
          <p>
            Ubicados en el corazón de la ciudad universitaria, ofrecemos un ambiente tranquilo y estimulante.
          </p>
        </div>
        <div class="col-img">
          <img src="@/assets/img/LIBRERIA-NEXUS.png" alt="Interior Librería">
        </div>
      </div>

      <div class="row reverse">
        <div class="col-img">
          <img src="@/assets/img/ZONA-COWORKING.png" alt="Coworking">
        </div>
        <div class="col-text">
          <h2>Reserva tu espacio</h2>
          <p>
            ¿Necesitas un lugar para estudiar o trabajar? Contamos con mesas individuales, salas de reuniones y conexión de alta velocidad.
          </p>
          <p>
            Consulta nuestra disponibilidad en tiempo real y gestiona tus reservas fácilmente desde nuestra web.
          </p>
          <RouterLink to="/espacios" class="cta-button boton-2">Ver Espacios Disponibles</RouterLink>
        </div>
      </div>

    </div>
  </div>
</template>

<style scoped>

.hero {
  text-align: center;
  padding: 3rem 0;
  background-color: #f4f4f4;
  margin-bottom: 2rem;
  border-radius: 8px;
}

.hero h1 {
  font-size: 2.5rem;
  color: #2c3e50;
}

.subtitle {
  font-size: 1.2rem;
  color: #666;
}

.content-grid {
  display: flex;
  flex-direction: column;
  gap: 4rem;
}

.row {
  display: flex;
  align-items: center;
  gap: 2rem;
}


@media (max-width: 768px) {
  .row {
    flex-direction: column;
  }
}

.col-text {
  flex: 1;
}

.col-img {
  flex: 1;
}

.col-img img {
  width: 100%;
  height: 400px;
  object-fit: cover;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.cta-button {
  display: inline-block;
  margin-top: 1rem;
  padding: 10px 20px;
  background-color: var(--nexus-btn);
  color: white;
  text-decoration: none;
  border-radius: 4px;
  font-weight: bold;
}

.cta-button:hover {
  background-color: var(--nexus-accent);
}
</style>