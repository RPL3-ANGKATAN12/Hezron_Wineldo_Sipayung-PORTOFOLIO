<template>
  <section class="contact">
    <div class="contact-container">
      <!-- LEFT -->
      <div class="contact-info">
        <p class="tag">CONTACT ME</p>

        <h1>Let's Work Together</h1>

        <p class="desc">
          Jika kamu tertarik membuat website modern, responsive,
          atau ingin bekerja sama dalam project web development,
          silahkan hubungi saya melalui form atau sosial media di bawah.
        </p>

        <div class="info-list">
          <div class="info-item">
            <span>📧</span>
            <p>hezlonn@example.com</p>
          </div>

          <div class="info-item">
            <span>📱</span>
            <p>+62 812-3456-7890</p>
          </div>

          <div class="info-item">
            <span>📍</span>
            <p>Batam, Indonesia</p>
          </div>
        </div>

        <!-- SOCIAL -->
        <div class="socials">
          <a href="#">Instagram</a>
          <a href="#">GitHub</a>
          <a href="#">LinkedIn</a>
        </div>
      </div>

      <!-- RIGHT -->
      <div class="contact-form">
        <form>
          <div class="input-group">
            <input type="text" placeholder="Your Name" />
          </div>

          <div class="input-group">
            <input type="email" placeholder="Your Email" />
          </div>

          <div class="input-group">
            <textarea
              rows="6"
              placeholder="Write your message..."
            ></textarea>
          </div>

          <button type="submit">
            Send Message
          </button>
        </form>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact {
  min-height: 100vh;
  padding: 120px 80px;
  background: #0f172a;
  color: white;

  display: flex;
  align-items: center;
  justify-content: center;
}

.contact-container {
  width: 100%;
  max-width: 1200px;

  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 50px;
}

/* LEFT */
.contact-info {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.tag {
  color: #38bdf8;
  font-weight: 600;
  margin-bottom: 15px;
  letter-spacing: 2px;
}

.contact-info h1 {
  font-size: 55px;
  margin-bottom: 20px;
}

.desc {
  color: #cbd5e1;
  line-height: 1.8;
  margin-bottom: 30px;
}

.info-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-bottom: 35px;
}

.info-item {
  display: flex;
  align-items: center;
  gap: 15px;

  background: rgba(255, 255, 255, 0.05);
  padding: 18px;
  border-radius: 15px;
  transition: 0.3s;
}

.info-item:hover {
  background: rgba(56, 189, 248, 0.1);
}

.info-item span {
  font-size: 22px;
}

/* SOCIAL */
.socials {
  display: flex;
  gap: 20px;
}

.socials a {
  text-decoration: none;
  color: #38bdf8;
  font-weight: 600;
  transition: 0.3s;
}

.socials a:hover {
  color: white;
}

/* RIGHT */
.contact-form {
  background: rgba(255, 255, 255, 0.05);
  padding: 40px;
  border-radius: 25px;

  border: 1px solid rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(10px);
}

.input-group {
  margin-bottom: 20px;
}

.input-group input,
.input-group textarea {
  width: 100%;
  padding: 16px;

  border: none;
  outline: none;

  border-radius: 12px;

  background: rgba(255, 255, 255, 0.08);
  color: white;

  font-size: 15px;
}

.input-group input::placeholder,
.input-group textarea::placeholder {
  color: #94a3b8;
}

button {
  width: 100%;
  padding: 16px;

  border: none;
  border-radius: 12px;

  background: #38bdf8;
  color: #0f172a;

  font-size: 16px;
  font-weight: bold;

  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 20px rgba(56, 189, 248, 0.4);
}

/* RESPONSIVE */
@media (max-width: 900px) {
  .contact {
    padding: 120px 20px 50px;
  }

  .contact-container {
    grid-template-columns: 1fr;
  }

  .contact-info {
    text-align: center;
  }

  .contact-info h1 {
    font-size: 40px;
  }

  .socials {
    justify-content: center;
  }
}
</style>