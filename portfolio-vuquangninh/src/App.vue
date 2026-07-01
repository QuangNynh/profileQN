<template>
  <div id="portfolio-app">
    <!-- Animated Background -->
    <div class="bg-grid"></div>
    <div class="bg-gradient-orb bg-gradient-orb--1"></div>
    <div class="bg-gradient-orb bg-gradient-orb--2"></div>
    <div class="bg-gradient-orb bg-gradient-orb--3"></div>

    <!-- Navigation -->
    <NavBar />

    <!-- Main Content -->
    <main>
      <HeroSection />
      <AboutSection />
      <SkillsSection />
      <ProjectsSection />
      <ExperienceSection />
      <ContactSection />
    </main>

    <!-- Footer -->
    <FooterSection />
  </div>
</template>

<script setup>
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import SkillsSection from './components/SkillsSection.vue'
import ProjectsSection from './components/ProjectsSection.vue'
import ExperienceSection from './components/ExperienceSection.vue'
import ContactSection from './components/ContactSection.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<style>
/* ===== APP GLOBAL BACKGROUND ===== */
#portfolio-app {
  position: relative;
  min-height: 100vh;
}

/* Grid Pattern Background */
.bg-grid {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image:
    linear-gradient(rgba(99, 102, 241, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(99, 102, 241, 0.03) 1px, transparent 1px);
  background-size: 60px 60px;
  z-index: 0;
  pointer-events: none;
}

/* Gradient Orbs */
.bg-gradient-orb {
  position: fixed;
  border-radius: 50%;
  filter: blur(100px);
  opacity: 0.15;
  z-index: 0;
  pointer-events: none;
  animation: orb-float 20s ease-in-out infinite;
}

.bg-gradient-orb--1 {
  width: 600px;
  height: 600px;
  background: radial-gradient(circle, #6366f1, transparent 70%);
  top: -200px;
  right: -200px;
  animation-delay: 0s;
}

.bg-gradient-orb--2 {
  width: 500px;
  height: 500px;
  background: radial-gradient(circle, #8b5cf6, transparent 70%);
  bottom: 20%;
  left: -150px;
  animation-delay: -7s;
}

.bg-gradient-orb--3 {
  width: 400px;
  height: 400px;
  background: radial-gradient(circle, #22d3ee, transparent 70%);
  top: 50%;
  right: 10%;
  animation-delay: -14s;
}

@keyframes orb-float {
  0%, 100% {
    transform: translate(0, 0) scale(1);
  }
  25% {
    transform: translate(30px, -50px) scale(1.1);
  }
  50% {
    transform: translate(-20px, 20px) scale(0.9);
  }
  75% {
    transform: translate(40px, 30px) scale(1.05);
  }
}

main {
  position: relative;
  z-index: 1;
}
</style>
