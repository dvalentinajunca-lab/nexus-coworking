<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header>
    <div class="wrapper">
      <RouterLink to="/" class="logo">
        Nexus
      </RouterLink>
      
      <nav>
        <RouterLink to="/">Inicio</RouterLink>
        <RouterLink to="/espacios">Espacios</RouterLink>
        <RouterLink to="/checkout">Checkout</RouterLink>
      </nav>
    </div>
  </header>

  <main>
    <RouterView />
  </main>
</template>

<style scoped>
header {
  background-color: var(--nexus-card);
  padding: 1rem 0;
  margin-bottom: 2rem;
  box-shadow: 0 4px 6px rgba(0,0,0,0.3);
  border-bottom: 1px solid var(--nexus-btn);
}

.wrapper {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
  
  display: flex;             
  justify-content: space-between; 
  align-items: center;      
}

.logo {
  color: var(--nexus-text);
  font-weight: bold;
  font-size: 1.5rem;
  letter-spacing: 1px;
  text-decoration: none; 
}

nav {
  display: flex;
  gap: 30px; 
}

nav a {
  color: var(--nexus-text);
  font-size: 1rem;
  font-weight: 500;
  text-transform: uppercase; 
  letter-spacing: 0.5px;
}

nav a:hover, nav a.router-link-active {
  color: var(--nexus-accent);
}

main {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
  padding-bottom: 3rem;
}
</style>