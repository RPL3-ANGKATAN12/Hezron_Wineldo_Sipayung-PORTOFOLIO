<template>
  <section class="hero">
    <div class="hero-text">
      <p class="hello">👋 Hello, I'm</p>

      <h1>Hezron Wineldo</h1>

      <h2>Frontend Developer & UI Designer</h2>

      <p class="desc">
        Saya membuat website modern, responsive, dan interaktif
        menggunakan Vue.js, Laravel, dan teknologi web terbaru.
      </p>

      <div class="buttons">
        <RouterLink to="/project" class="btn primary">
          View Projects
        </RouterLink>

        <RouterLink to="/contact" class="btn secondary">
          Contact Me
        </RouterLink>
      </div>
    </div>

    <div class="hero-image">
      <img
        src="https://cdn-icons-png.flaticon.com/512/3135/3135715.png"
        alt="Profile"
      />
    </div>
  </section>

  <!-- SKILLS -->
  <section class="skills">
    <h2>My Skills</h2>

    <div class="skill-cards">
      <div class="card">
        <h3>Vue.js</h3>
        <p>Membangun website interaktif dan modern.</p>
      </div>

      <div class="card">
        <h3>Laravel</h3>
        <p>Backend powerful dengan sistem autentikasi.</p>
      </div>

      <div class="card">
        <h3>UI/UX Design</h3>
        <p>Desain clean, modern, dan user friendly.</p>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { RouterLink } from "vue-router";
</script>

<style scoped>
.hero {
  min-height: 100vh;
  padding: 120px 80px 50px;

  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 50px;

  background: #0f172a;
  color: white;
}

.hero-text {
  flex: 1;
}

.hello {
  color: #38bdf8;
  margin-bottom: 10px;
  font-size: 20px;
}

.hero-text h1 {
  font-size: 65px;
  margin-bottom: 10px;
}

.hero-text h2 {
  font-size: 32px;
  color: #94a3b8;
  margin-bottom: 20px;
}

.desc {
  max-width: 600px;
  line-height: 1.8;
  color: #cbd5e1;
  margin-bottom: 30px;
}

.buttons {
  display: flex;
  gap: 20px;
}

.btn {
  padding: 14px 28px;
  border-radius: 12px;
  text-decoration: none;
  font-weight: 600;
  transition: 0.3s;
}

.primary {
  background: #38bdf8;
  color: #0f172a;
}

.primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 20px rgba(56, 189, 248, 0.4);
}

.secondary {
  border: 2px solid #38bdf8;
  color: #38bdf8;
}

.secondary:hover {
  background: #38bdf8;
  color: #0f172a;
}

.hero-image {
  flex: 1;
  display: flex;
  justify-content: center;
}

.hero-image img {
  width: 350px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.05);
  padding: 20px;
  box-shadow: 0 0 40px rgba(56, 189, 248, 0.4);
}

/* SKILLS */
.skills {
  padding: 80px;
  background: #111827;
  color: white;
  text-align: center;
}

.skills h2 {
  font-size: 40px;
  margin-bottom: 50px;
  color: #38bdf8;
}

.skill-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 25px;
}

.card {
  background: rgba(255, 255, 255, 0.05);
  padding: 30px;
  border-radius: 20px;
  transition: 0.3s;
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.card:hover {
  transform: translateY(-10px);
  background: rgba(56, 189, 248, 0.1);
}

.card h3 {
  margin-bottom: 15px;
  color: #38bdf8;
}

@media (max-width: 900px) {
  .hero {
    flex-direction: column-reverse;
    text-align: center;
    padding: 120px 20px 50px;
  }

  .hero-text h1 {
    font-size: 45px;
  }

  .hero-text h2 {
    font-size: 24px;
  }

  .buttons {
    justify-content: center;
  }

  .hero-image img {
    width: 250px;
  }

  .skills {
    padding: 50px 20px;
  }
}
</style>