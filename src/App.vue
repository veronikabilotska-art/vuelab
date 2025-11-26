<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div id="app">
    <header>
      <nav>
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/about">About</RouterLink>
        <RouterLink to="/contact">Contact</RouterLink>
      </nav>
    </header>

    <main>
      <RouterView />
    </main>
  </div>
</template>

<style scoped>
header {
  background-color: #f0f0f0;
  padding: 20px;
  text-align: center;
}

nav {
  display: flex;
  justify-content: center;
  gap: 20px;
}

nav a {
  text-decoration: none;
  color: #42b983;
  font-weight: bold;
  padding: 10px 15px;
  border-radius: 5px;
}

nav a:hover {
  background-color: #42b983;
  color: white;
}

nav a.router-link-active {
  background-color: #42b983;
  color: white;
}

main {
  padding: 20px;
}
</style>