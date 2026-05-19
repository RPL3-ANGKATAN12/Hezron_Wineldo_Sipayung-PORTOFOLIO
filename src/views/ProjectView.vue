<template>
  <section class="projects">
    <h1>My Projects</h1>

    <div class="project-container">
      <div class="project-card">
        <img
          src="https://picsum.photos/500/300?random=1"
          alt="Project"
        />

        <div class="content">
          <h2>Website Aspirasi Sekolah</h2>

          <p>
            Sistem aspirasi digital menggunakan Laravel dan MySQL
            dengan fitur login, CRUD, dan dashboard admin.
          </p>

          <button>View Project</button>
        </div>
      </div>

      <div class="project-card">
        <img
          src="https://picsum.photos/500/300?random=2"
          alt="Project"
        />

        <div class="content">
          <h2>Website Wisata Switzerland</h2>

          <p>
            Landing page wisata modern dengan animasi interaktif
            dan popup gallery menggunakan Vue.js.
          </p>

          <button>View Project</button>
        </div>
      </div>

      <div class="project-card">
        <img
          src="https://picsum.photos/500/300?random=3"
          alt="Project"
        />

        <div class="content">
          <h2>Sistem Penggajian</h2>

          <p>
            Aplikasi penggajian karyawan dengan fitur bonus,
            export data, dan manajemen karyawan.
          </p>

          <a
  href="http://localhost/aspirasi/index.php"
  target="_blank"
  class="project-btn"
>
  View Project
</a>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.projects {
  min-height: 100vh;
  padding: 120px 80px;
  background: #0f172a;
  color: white;
}

.projects h1 {
  text-align: center;
  font-size: 50px;
  margin-bottom: 50px;
  color: #38bdf8;
}

.project-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 30px;
}

.project-card {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 20px;
  overflow: hidden;

  transition: 0.3s;
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.project-card:hover {
  transform: translateY(-10px);
}

.project-card img {
  width: 100%;
  height: 220px;
  object-fit: cover;
}

.content {
  padding: 25px;
}

.content h2 {
  margin-bottom: 15px;
  color: #38bdf8;
}

.content p {
  color: #cbd5e1;
  line-height: 1.7;
  margin-bottom: 20px;
}

.content button {
  padding: 12px 24px;
  border: none;
  border-radius: 10px;

  background: #38bdf8;
  color: #0f172a;

  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

.content button:hover {
  transform: scale(1.05);
}

@media (max-width: 900px) {
  .projects {
    padding: 120px 20px;
  }

  .projects h1 {
    font-size: 38px;
  }
}
</style>