<script setup lang="ts">
import { RouterLink, RouterView } from "vue-router";
</script>

<template>
  <div class="app">
    <!-- Navbar -->
    <header class="navbar">
      <div class="logo">
        <img src="@/assets/logo.svg" alt="Logo" />
        <h2>Hezlonn</h2>
      </div>

      <nav class="menu">
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/project">Projects</RouterLink>
        <RouterLink to="/contact">Contact</RouterLink>
      </nav>
    </header>

    <!-- Page -->
    <RouterView />
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Poppins", sans-serif;
}

.app {
  min-height: 100vh;
  background: #0f172a;
  color: white;
}

/* NAVBAR */
.navbar {
  width: 100%;
  height: 80px;
  padding: 0 80px;

  display: flex;
  justify-content: space-between;
  align-items: center;

  position: fixed;
  top: 0;
  z-index: 1000;

  background: rgba(15, 23, 42, 0.7);
  backdrop-filter: blur(10px);

  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo img {
  width: 45px;
}

.logo h2 {
  color: #38bdf8;
}

.menu {
  display: flex;
  gap: 30px;
}

.menu a {
  text-decoration: none;
  color: white;
  font-weight: 500;
  transition: 0.3s;
  position: relative;
}

.menu a:hover {
  color: #38bdf8;
}

.menu a::after {
  content: "";
  width: 0%;
  height: 2px;
  background: #38bdf8;
  position: absolute;
  left: 0;
  bottom: -5px;
  transition: 0.3s;
}

.menu a:hover::after {
  width: 100%;
}

/* RESPONSIVE */
@media (max-width: 900px) {
  .navbar {
    padding: 0 20px;
  }

  .menu {
    gap: 15px;
  }
}
</style>