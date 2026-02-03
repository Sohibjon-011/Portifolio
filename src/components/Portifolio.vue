<template>
  <div class="portfolio-wrapper">
    <div ref="cursor" class="cursor"></div>
    <div ref="cursorFollower" class="cursor-follower"></div>

    <div class="bg-grid"></div>
    <div class="gradient-orb orb-1"></div>
    <div class="gradient-orb orb-2"></div>

    <header>
      <div class="logo">&lt;DEV/&gt;</div>
      <nav>
        <a href="#projects" @click.prevent="scrollTo('#projects')">Loyihalar</a>
        <a href="#skills" @click.prevent="scrollTo('#skills')">Ko'nikmalar</a>
        <a href="#contact" @click.prevent="scrollTo('#contact')">Aloqa</a>
      </nav>
    </header>

    <div class="container">
      <section class="hero">
        <div class="hero-label">// FULL-STACK DEVELOPER</div>
        <h1 class="hero-title">
          Kelajakni <br />
          <span class="gradient-text">Kodlayman</span>
        </h1>
        <p class="hero-description">
          Zamonaviy web texnologiyalari yordamida innovatsion yechimlar yarataman.
          Har bir loyiha - bu mukammallikka intilish va texnologik yutuqlar.
        </p>
        <div class="hero-cta">
          <a href="#projects" @click.prevent="scrollTo('#projects')" class="btn btn-primary">Loyihalarimni Ko'rish</a>
          <a href="#contact" @click.prevent="scrollTo('#contact')" class="btn btn-secondary">Bog'lanish</a>
        </div>

        <div class="stats">
          <div class="stat-card">
            <div class="stat-number">25+</div>
            <div class="stat-label">Tugallangan Loyihalar</div>
          </div>
          <div class="stat-card">
            <div class="stat-number">1+</div>
            <div class="stat-label">Yillik Tajriba</div>
          </div>
          <div class="stat-card">
            <div class="stat-number">99%</div>
            <div class="stat-label">Mijoz Qoniqishi</div>
          </div>
          <div class="stat-card">
            <div class="stat-number">24/7</div>
            <div class="stat-label">Yordam</div>
          </div>
        </div>
      </section>

      <section class="section" id="projects">
        <h2 class="section-title">Tanlangan Loyihalar</h2>
        <p class="section-subtitle">Eng so'nggi va innovatsion ishlarim</p>

        <div class="projects-grid">
          <div class="project-card animate-el">
            <div class="project-number">01</div>
            <h3 class="project-title">E-Commerce Platform</h3>
            <p class="project-description">
              Zamonaviy onlayn do'kon platformasi - to'liq funktsional savdo tizimi,
              real vaqtda to'lov va inventarizatsiya boshqaruvi bilan.
            </p>
            <div class="project-tech">
              <span class="tech-tag">Vue.js</span>
              <span class="tech-tag">Node.js</span>
              <span class="tech-tag">MongoDB</span>
              <span class="tech-tag">JavaScript</span>
            </div>
          </div>

          <div class="project-card animate-el">
            <div class="project-number">02</div>
            <h3 class="project-title">AI Chat Dashboard</h3>
            <p class="project-description">
              Sun'iy intellekt asosida ishlaydigan chat dashboard - real vaqtda
              ma'lumotlar tahlili va visualizatsiya imkoniyatlari bilan.
            </p>
            <div class="project-tech">
              <span class="tech-tag">Vue.js</span>
              <span class="tech-tag">JavaScript</span>
              <span class="tech-tag">FastAPI</span>
              <span class="tech-tag">Scss</span>
            </div>
          </div>

          <div class="project-card animate-el">
            <div class="project-number">03</div>
            <h3 class="project-title">Smart Task Manager</h3>
            <p class="project-description">
              Aqlli vazifalar boshqaruv tizimi - AI tavsiyalari, avtomatik
              prioritizatsiya va jamoa hamkorligi funksiyalari.
            </p>
            <div class="project-tech">
              <span class="tech-tag">Node.js</span>
              <span class="tech-tag">JavaScript</span>
              <span class="tech-tag">PostgreSQL</span>
              <span class="tech-tag">Css</span>
            </div>
          </div>
        </div>
      </section>

      <section class="section" id="skills">
        <h2 class="section-title">Texnik Ko'nikmalar</h2>
        <p class="section-subtitle">Professional darajadagi bilimlar</p>

        <div class="skills-container">
          <div class="skill-category animate-el" v-for="(skills, cat) in allSkills" :key="cat">
            <h3>{{ cat }}</h3>
            <ul class="skill-list">
              <li v-for="skill in skills" :key="skill">{{ skill }}</li>
            </ul>
          </div>
        </div>
      </section>

      <section class="contact" id="contact">
        <h2 class="contact-title">
          Keling, Birgalikda <br />
          <span class="gradient-text">Ajoyib Narsa</span> <br />
          Yaratayli
        </h2>
        <p class="section-subtitle">Har qanday loyiha yoki takliflar uchun bog'laning</p>

        <div class="contact-links">
          <a href="mailto:sohibjonzoirov@gmail.com" class="social-link">
            <i class="fas fa-envelope"></i>
          </a>
          <a href="https://github.com/Sohibjon-011" class="social-link" target="_blank">
            <i class="fab fa-github"></i>
          </a>
          <a href="https://linkedin.com" class="social-link" target="_blank">
            <i class="fab fa-linkedin"></i>
          </a>
          <a href="https://t.me/Sohibjon_011" class="social-link" target="_blank">
            <i class="fab fa-telegram"></i>
          </a>
        </div>

      </section>
    </div>

    <div class="scroll-indicator" :style="{ opacity: scrollIndicatorOpacity }"></div>

    <footer>
      <p>&copy; 2026 Developer Portfolio. Coded with 💚 and lots of ☕</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

// State
const cursor = ref(null);
const cursorFollower = ref(null);
const scrollIndicatorOpacity = ref(1);

const allSkills = {
  "Frontend": ["Html", "Vue.js", "JavaScript", "Tailwind CSS", "Bootstrap"],
  "Backend": ["Node.js / Express", "Python / Django", "PostgreSQL / MongoDB", "REST API / GraphQL", "Java"],
  "DevOps & Tools": ["Docker / Kubernetes", "AWS / Azure", "CI/CD (GitHub Actions)", "Nginx / Apache", "Git / Linux"],
  "Qo'shimcha": ["UI/UX Design", "Mobile Development", "Blockchain / Web3", "Machine Learning", "Agile / Scrum"]
};

// Methods
const scrollTo = (selector) => {
  const el = document.querySelector(selector);
  if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
};

const handleMouseMove = (e) => {
  if (cursor.value && cursorFollower.value) {
    cursor.value.style.left = `${e.clientX}px`;
    cursor.value.style.top = `${e.clientY}px`;

    setTimeout(() => {
      cursorFollower.value.style.left = `${e.clientX}px`;
      cursorFollower.value.style.top = `${e.clientY}px`;
    }, 100);
  }
};

const handleScroll = () => {
  scrollIndicatorOpacity.value = window.scrollY > 100 ? 0 : 1;
};

// Lifecycle
onMounted(() => {
  window.addEventListener('mousemove', handleMouseMove);
  window.addEventListener('scroll', handleScroll);

  // Intersection Observer
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.style.opacity = '1';
        entry.target.style.transform = 'translateY(0)';
      }
    });
  }, { threshold: 0.1, rootMargin: '0px 0px -100px 0px' });

  document.querySelectorAll('.animate-el').forEach(el => {
    el.style.opacity = '0';
    el.style.transform = 'translateY(50px)';
    el.style.transition = 'all 0.6s ease-out';
    observer.observe(el);
  });
});

onUnmounted(() => {
  window.removeEventListener('mousemove', handleMouseMove);
  window.removeEventListener('scroll', handleScroll);
});
</script>

<style>
/* Global Fonts & Body reset - Vue-da dizayn buzilmasligi uchun */
@import url('https://fonts.googleapis.com/css2?family=Archivo+Black&family=Space+Mono:wght@400;700&family=DM+Sans:wght@400;500;700&display=swap');

.social-link i {
  font-size: 1.7rem;
  /* ikon kattaligi */
  color: var(--primary);
  transition: all 0.3s;
}

.social-link:hover i {
  color: var(--darker);
}


:root {
  --primary: #00ff88;
  --secondary: #0066ff;
  --dark: #0a0e27;
  --darker: #050814;
  --text: #e0e6ff;
  --text-dim: #8891b0;
}

body {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'DM Sans', sans-serif;
  background: var(--darker);
  color: var(--text);
  overflow-x: hidden;
  cursor: none;
}
</style>

<style scoped>
.portfolio-wrapper {
  position: relative;
  min-height: 100vh;
}

/* Custom Cursor */
.cursor {
  width: 20px;
  height: 20px;
  border: 2px solid var(--primary);
  border-radius: 50%;
  position: fixed;
  pointer-events: none;
  z-index: 9999;
  transition: all 0.1s ease;
  mix-blend-mode: difference;
}

.cursor-follower {
  width: 8px;
  height: 8px;
  background: var(--primary);
  border-radius: 50%;
  position: fixed;
  pointer-events: none;
  z-index: 9999;
  transition: all 0.15s ease;
}

/* Background Effects */
.bg-grid {
  position: fixed;
  inset: 0;
  background-image:
    linear-gradient(rgba(0, 255, 136, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 255, 136, 0.03) 1px, transparent 1px);
  background-size: 50px 50px;
  z-index: 0;
}

.gradient-orb {
  position: fixed;
  width: 600px;
  height: 600px;
  border-radius: 50%;
  filter: blur(100px);
  opacity: 0.3;
  z-index: 1;
  animation: float 20s infinite ease-in-out;
}

.orb-1 {
  background: radial-gradient(circle, var(--primary), transparent);
  top: -200px;
  right: -200px;
}

.orb-2 {
  background: radial-gradient(circle, var(--secondary), transparent);
  bottom: -200px;
  left: -200px;
  animation-delay: -10s;
}

@keyframes float {

  0%,
  100% {
    transform: translate(0, 0) scale(1);
  }

  33% {
    transform: translate(30px, -50px) scale(1.1);
  }

  66% {
    transform: translate(-20px, 30px) scale(0.9);
  }
}

/* Header */
header {
  position: fixed;
  top: 0;
  width: 100%;
  padding: 2rem 5%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  z-index: 100;
  background: rgba(5, 8, 20, 0.8);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(0, 255, 136, 0.1);
}

.logo {
  font-family: 'Archivo Black', sans-serif;
  font-size: 1.5rem;
  background: linear-gradient(135deg, var(--primary), var(--secondary));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

nav {
  display: flex;
  gap: 2rem;
}

nav a {
  color: var(--text);
  text-decoration: none;
  font-family: 'Space Mono', monospace;
  font-size: 0.9rem;
  position: relative;
  transition: color 0.3s;
}

nav a::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--primary);
  transition: width 0.3s;
}

nav a:hover {
  color: var(--primary);
}

nav a:hover::after {
  width: 100%;
}

/* Hero Section */
.container {
  position: relative;
  z-index: 10;
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 5%;
}

.hero {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding-top: 100px;
}

.hero-label {
  font-family: 'Space Mono', monospace;
  color: var(--primary);
  font-size: 0.9rem;
  margin-bottom: 1rem;
  animation: fadeInUp 1s forwards 0.2s;
  opacity: 0;
}

.hero-title {
  font-family: 'Archivo Black', sans-serif;
  font-size: clamp(3rem, 8vw, 7rem);
  line-height: 1.1;
  margin-bottom: 1.5rem;
  letter-spacing: -2px;
  animation: fadeInUp 1s forwards 0.4s;
  opacity: 0;
}

.gradient-text {
  background: linear-gradient(135deg, var(--primary), var(--secondary), var(--primary));
  background-size: 200% auto;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: shimmer 3s infinite;
}

@keyframes shimmer {
  0% {
    background-position: 0% 50%;
  }

  50% {
    background-position: 100% 50%;
  }

  100% {
    background-position: 0% 50%;
  }
}

.hero-description {
  font-size: 1.3rem;
  color: var(--text-dim);
  max-width: 600px;
  margin-bottom: 3rem;
  line-height: 1.8;
  animation: fadeInUp 1s forwards 0.6s;
  opacity: 0;
}

.hero-cta {
  display: flex;
  gap: 1.5rem;
  animation: fadeInUp 1s forwards 0.8s;
  opacity: 0;
}

.btn {
  padding: 1rem 2.5rem;
  font-family: 'Space Mono', monospace;
  font-size: 1rem;
  border-radius: 50px;
  cursor: pointer;
  transition: all 0.3s;
  text-decoration: none;
  display: inline-block;
}

.btn-primary {
  background: var(--primary);
  color: var(--darker);
  font-weight: 700;
  box-shadow: 0 0 30px rgba(0, 255, 136, 0.3);
}

.btn-primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 5px 40px rgba(0, 255, 136, 0.5);
}

.btn-secondary {
  background: transparent;
  color: var(--text);
  border: 2px solid var(--primary);
}

.btn-secondary:hover {
  background: rgba(0, 255, 136, 0.1);
  transform: translateY(-3px);
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Stats */
.stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 3rem;
  padding: 5rem 0;
  margin-top: 5rem;
}

.stat-card {
  text-align: center;
  padding: 2rem;
  background: rgba(0, 255, 136, 0.03);
  border: 1px solid rgba(0, 255, 136, 0.1);
  border-radius: 20px;
  transition: all 0.3s;
}

.stat-card:hover {
  transform: translateY(-10px);
  background: rgba(0, 255, 136, 0.05);
  border-color: var(--primary);
  box-shadow: 0 20px 40px rgba(0, 255, 136, 0.1);
}

.stat-number {
  font-family: 'Archivo Black', sans-serif;
  font-size: 3.5rem;
  color: var(--primary);
  margin-bottom: 0.5rem;
}

.stat-label {
  font-family: 'Space Mono', monospace;
  color: var(--text-dim);
  font-size: 0.9rem;
}

/* Projects */
.section {
  padding: 8rem 0;
}

.section-title {
  font-family: 'Archivo Black', sans-serif;
  font-size: clamp(2.5rem, 5vw, 4rem);
  margin-bottom: 1rem;
}

.section-subtitle {
  color: var(--text-dim);
  font-size: 1.2rem;
  margin-bottom: 4rem;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
}

.project-card {
  background: rgba(10, 14, 39, 0.5);
  border: 1px solid rgba(0, 255, 136, 0.1);
  border-radius: 20px;
  padding: 2.5rem;
  transition: all 0.4s;
  position: relative;
  overflow: hidden;
}

.project-card::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(0, 255, 136, 0.1), rgba(0, 102, 255, 0.1));
  opacity: 0;
  transition: opacity 0.4s;
}

.project-card:hover {
  transform: translateY(-10px);
  border-color: var(--primary);
  box-shadow: 0 20px 60px rgba(0, 255, 136, 0.2);
}

.project-card:hover::before {
  opacity: 1;
}

.project-number {
  font-family: 'Space Mono', monospace;
  color: var(--primary);
  font-size: 0.9rem;
  margin-bottom: 1rem;
  position: relative;
  z-index: 1;
}

.project-title {
  font-family: 'Archivo Black', sans-serif;
  font-size: 1.8rem;
  margin-bottom: 1rem;
  position: relative;
  z-index: 1;
}

.project-description {
  color: var(--text-dim);
  line-height: 1.8;
  margin-bottom: 1.5rem;
  position: relative;
  z-index: 1;
}

.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  position: relative;
  z-index: 1;
}

.tech-tag {
  font-family: 'Space Mono', monospace;
  font-size: 0.8rem;
  padding: 0.4rem 1rem;
  background: rgba(0, 255, 136, 0.1);
  border: 1px solid rgba(0, 255, 136, 0.3);
  border-radius: 20px;
  color: var(--primary);
}

/* Skills */
.skills-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.skill-category {
  background: rgba(10, 14, 39, 0.5);
  border: 1px solid rgba(0, 255, 136, 0.1);
  border-radius: 20px;
  padding: 2rem;
  transition: all 0.3s;
}

.skill-category:hover {
  border-color: var(--primary);
  transform: translateY(-5px);
}

.skill-category h3 {
  font-family: 'Archivo Black', sans-serif;
  font-size: 1.5rem;
  margin-bottom: 1.5rem;
  color: var(--primary);
}

.skill-list {
  list-style: none;
  padding: 0;
}

.skill-list li {
  padding: 0.8rem 0;
  color: var(--text-dim);
  border-bottom: 1px solid rgba(0, 255, 136, 0.1);
  font-family: 'Space Mono', monospace;
  font-size: 0.9rem;
}

.skill-list li:last-child {
  border-bottom: none;
}

/* Contact */
.contact {
  text-align: center;
  padding: 8rem 0;
}

.contact-title {
  font-family: 'Archivo Black', sans-serif;
  font-size: clamp(2.5rem, 5vw, 5rem);
  margin-bottom: 2rem;
  line-height: 1.2;
}

.contact-links {
  display: flex;
  justify-content: center;
  gap: 2rem;
  margin-top: 3rem;
}

.social-link {
  width: 60px;
  height: 60px;
  border: 2px solid var(--primary);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--primary);
  text-decoration: none;
  font-family: 'Space Mono', monospace;
  font-weight: 700;
  transition: all 0.3s;
}

.social-link:hover {
  background: var(--primary);
  color: var(--darker);
  transform: scale(1.1);
  box-shadow: 0 0 30px rgba(0, 255, 136, 0.5);
}

/* Scroll indicator */
.scroll-indicator {
  position: fixed;
  bottom: 3rem;
  left: 50%;
  transform: translateX(-50%);
  z-index: 100;
  animation: bounce 2s infinite;
  transition: opacity 0.3s;
}

.scroll-indicator::before {
  content: '↓';
  font-size: 2rem;
  color: var(--primary);
}

@keyframes bounce {

  0%,
  100% {
    transform: translateX(-50%) translateY(0);
  }

  50% {
    transform: translateX(-50%) translateY(10px);
  }
}

footer {
  text-align: center;
  padding: 3rem 0;
  border-top: 1px solid rgba(0, 255, 136, 0.1);
  font-family: 'Space Mono', monospace;
  color: var(--text-dim);
  font-size: 0.9rem;
}

@media (max-width: 768px) {
  body {
    cursor: auto;
  }

  .cursor,
  .cursor-follower {
    display: none;
  }

  nav {
    gap: 1rem;
  }

  .hero-cta {
    flex-direction: column;
  }

  .stats,
  .projects-grid {
    grid-template-columns: 1fr;
  }
}
</style>