<template>
  <section class="hero" id="hero">
    <!-- Particles -->
    <div class="particles">
      <div
        v-for="i in 15"
        :key="i"
        class="particle"
        :style="particleStyle(i)"
      ></div>
    </div>

    <div class="hero-content container">
      <div class="hero-left">
        <p class="hero-greeting">
          <span class="wave">👋</span> Xin chào, tôi là
        </p>

        <h1 class="hero-name">
          <span class="name-gradient">Vũ Quang Ninh</span>
        </h1>

        <div class="hero-role">
          <span class="role-text">Frontend Developer</span>
          <span class="cursor">|</span>
        </div>

        <p class="hero-bio">
          Tôi là một Frontend Developer đam mê tạo ra những trải nghiệm web đẹp mắt,
          mượt mà và hiện đại. Chuyên về Vue.js, React & TypeScript.
        </p>

        <div class="hero-ctas">
          <a href="#projects" class="btn btn-primary" @click.prevent="scrollTo('projects')">
            <span>🚀</span> Xem Projects
          </a>
          <a href="#contact" class="btn btn-outline" @click.prevent="scrollTo('contact')">
            <span>💬</span> Liên hệ
          </a>
        </div>

        <div class="hero-socials">
          <a href="https://github.com/QuangNynh" target="_blank" rel="noopener" class="social-link">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/>
            </svg>
            GitHub
          </a>
        </div>
      </div>

      <div class="hero-right" :style="{ transform: `translate(${mouseX * 0.02}px, ${mouseY * 0.02}px)` }">
        <div class="avatar-wrapper">
          <div class="avatar-glow"></div>
          <img
            src="https://avatars.githubusercontent.com/u/176261097?v=4"
            alt="Vũ Quang Ninh"
            class="avatar-img"
          />
          <div class="avatar-ring"></div>
        </div>

        <!-- Floating Badges -->
        <div class="floating-badge badge-vue" :style="{ transform: `translate(${mouseX * 0.04}px, ${mouseY * 0.03}px)` }">
          <span>🟢</span> Vue.js
        </div>
        <div class="floating-badge badge-react" :style="{ transform: `translate(${mouseX * -0.03}px, ${mouseY * 0.05}px)` }">
          <span>⚛️</span> React
        </div>
        <div class="floating-badge badge-ts" :style="{ transform: `translate(${mouseX * 0.05}px, ${mouseY * -0.04}px)` }">
          <span>🔷</span> TypeScript
        </div>
        <div class="floating-badge badge-next" :style="{ transform: `translate(${mouseX * -0.04}px, ${mouseY * -0.03}px)` }">
          <span>▲</span> Next.js
        </div>
      </div>
    </div>

    <!-- Scroll Indicator -->
    <div class="scroll-indicator" @click="scrollTo('about')">
      <div class="mouse">
        <div class="wheel"></div>
      </div>
      <span>Cuộn xuống</span>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const mouseX = ref(0)
const mouseY = ref(0)

const scrollTo = (id) => {
  const el = document.getElementById(id)
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}

const handleMouseMove = (e) => {
  mouseX.value = (e.clientX - window.innerWidth / 2) / 20
  mouseY.value = (e.clientY - window.innerHeight / 2) / 20
}

const particleStyle = (i) => {
  const size = 2 + Math.random() * 4
  return {
    width: `${size}px`,
    height: `${size}px`,
    left: `${Math.random() * 100}%`,
    top: `${Math.random() * 100}%`,
    animationDelay: `${Math.random() * 8}s`,
    animationDuration: `${6 + Math.random() * 10}s`,
  }
}

onMounted(() => {
  window.addEventListener('mousemove', handleMouseMove)
})

onUnmounted(() => {
  window.removeEventListener('mousemove', handleMouseMove)
})
</script>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  padding: 100px 0 60px;
}

/* Particles */
.particles {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.particle {
  position: absolute;
  background: rgba(99, 102, 241, 0.4);
  border-radius: 50%;
  animation: particleAnim linear infinite;
}

@keyframes particleAnim {
  0% { transform: translateY(0) scale(1); opacity: 0; }
  10% { opacity: 1; }
  90% { opacity: 1; }
  100% { transform: translateY(-100vh) scale(0.5); opacity: 0; }
}

/* Content */
.hero-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
  position: relative;
  z-index: 2;
}

/* Left */
.hero-greeting {
  font-size: 1.2rem;
  color: #94a3b8;
  margin-bottom: 12px;
  animation: slideUp 0.8s ease-out;
}

.wave {
  display: inline-block;
  animation: wave 2.5s infinite;
  transform-origin: 70% 70%;
}

@keyframes wave {
  0%, 60%, 100% { transform: rotate(0deg); }
  10%, 30% { transform: rotate(14deg); }
  20% { transform: rotate(-8deg); }
  40% { transform: rotate(-4deg); }
  50% { transform: rotate(10deg); }
}

.hero-name {
  font-size: clamp(2.5rem, 6vw, 4rem);
  font-weight: 900;
  line-height: 1.1;
  margin-bottom: 16px;
  animation: slideUp 0.8s ease-out 0.1s both;
}

.name-gradient {
  background: linear-gradient(135deg, #6366f1, #8b5cf6, #a78bfa, #22d3ee);
  background-size: 200% 200%;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: gradientShift 4s ease infinite;
}

@keyframes gradientShift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

.hero-role {
  display: flex;
  align-items: center;
  gap: 4px;
  margin-bottom: 24px;
  animation: slideUp 0.8s ease-out 0.2s both;
}

.role-text {
  font-family: 'JetBrains Mono', monospace;
  font-size: 1.3rem;
  font-weight: 600;
  color: #22d3ee;
}

.cursor {
  font-size: 1.4rem;
  color: #6366f1;
  animation: blink 1s step-end infinite;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}

.hero-bio {
  font-size: 1.05rem;
  color: #94a3b8;
  line-height: 1.7;
  max-width: 500px;
  margin-bottom: 32px;
  animation: slideUp 0.8s ease-out 0.3s both;
}

/* CTA Buttons */
.hero-ctas {
  display: flex;
  gap: 16px;
  margin-bottom: 32px;
  animation: slideUp 0.8s ease-out 0.4s both;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 14px 28px;
  border-radius: 12px;
  font-size: 0.95rem;
  font-weight: 600;
  font-family: 'Inter', sans-serif;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  border: none;
}

.btn-primary {
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  color: #fff;
  box-shadow: 0 4px 20px rgba(99, 102, 241, 0.3);
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(99, 102, 241, 0.4);
}

.btn-outline {
  background: transparent;
  color: #a78bfa;
  border: 1.5px solid rgba(167, 139, 250, 0.3);
}

.btn-outline:hover {
  background: rgba(167, 139, 250, 0.1);
  border-color: #a78bfa;
  transform: translateY(-2px);
}

/* Socials */
.hero-socials {
  display: flex;
  gap: 12px;
  animation: slideUp 0.8s ease-out 0.5s both;
}

.social-link {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  color: #64748b;
  font-size: 0.9rem;
  padding: 8px 16px;
  border-radius: 8px;
  border: 1px solid rgba(255, 255, 255, 0.06);
  transition: all 0.3s;
}

.social-link:hover {
  color: #f1f5f9;
  border-color: rgba(99, 102, 241, 0.3);
  background: rgba(99, 102, 241, 0.1);
}

/* Right - Avatar */
.hero-right {
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  transition: transform 0.1s ease-out;
}

.avatar-wrapper {
  position: relative;
  width: 300px;
  height: 300px;
}

.avatar-glow {
  position: absolute;
  inset: -20px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(99, 102, 241, 0.3), transparent 70%);
  animation: pulse 3s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 0.6; }
  50% { transform: scale(1.1); opacity: 1; }
}

.avatar-img {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
  position: relative;
  z-index: 2;
  border: 3px solid rgba(99, 102, 241, 0.3);
}

.avatar-ring {
  position: absolute;
  inset: -10px;
  border-radius: 50%;
  border: 2px dashed rgba(139, 92, 246, 0.3);
  animation: spin 20s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* Floating Badges */
.floating-badge {
  position: absolute;
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 8px 16px;
  background: rgba(22, 22, 31, 0.7);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
  color: #f1f5f9;
  white-space: nowrap;
  z-index: 3;
  transition: transform 0.15s ease-out;
}

.badge-vue { top: 10%; left: -10%; animation: floatBadge 6s ease-in-out infinite; }
.badge-react { bottom: 15%; left: -5%; animation: floatBadge 7s ease-in-out infinite 1s; }
.badge-ts { top: 5%; right: -5%; animation: floatBadge 5s ease-in-out infinite 2s; }
.badge-next { bottom: 10%; right: -10%; animation: floatBadge 8s ease-in-out infinite 0.5s; }

@keyframes floatBadge {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-15px); }
}

/* Scroll Indicator */
.scroll-indicator {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  animation: fadeInUp 1s ease-out 1s both;
}

.scroll-indicator span {
  font-size: 0.75rem;
  color: #64748b;
  letter-spacing: 2px;
  text-transform: uppercase;
}

.mouse {
  width: 24px;
  height: 38px;
  border: 2px solid rgba(99, 102, 241, 0.4);
  border-radius: 12px;
  display: flex;
  justify-content: center;
  padding-top: 8px;
}

.wheel {
  width: 3px;
  height: 8px;
  background: #6366f1;
  border-radius: 2px;
  animation: scrollWheel 2s infinite;
}

@keyframes scrollWheel {
  0% { opacity: 1; transform: translateY(0); }
  100% { opacity: 0; transform: translateY(12px); }
}

@keyframes slideUp {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes fadeInUp {
  from { opacity: 0; transform: translate(-50%, 20px); }
  to { opacity: 1; transform: translate(-50%, 0); }
}

@media (max-width: 768px) {
  .hero-content {
    grid-template-columns: 1fr;
    text-align: center;
    gap: 40px;
  }

  .hero-left { order: 2; }
  .hero-right { order: 1; }

  .hero-bio { margin-left: auto; margin-right: auto; }
  .hero-ctas { justify-content: center; flex-wrap: wrap; }
  .hero-socials { justify-content: center; }

  .avatar-wrapper { width: 200px; height: 200px; }

  .floating-badge { display: none; }

  .btn { padding: 12px 20px; font-size: 0.85rem; }
}
</style>
