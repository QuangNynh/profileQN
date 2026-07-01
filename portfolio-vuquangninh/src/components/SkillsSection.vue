<template>
  <section class="skills" id="skills">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Kỹ năng</h2>
        <p class="section-subtitle">Các công nghệ và công cụ tôi sử dụng</p>
      </div>

      <div class="skills-grid" ref="skillsRef">
        <!-- Frontend -->
        <div :class="['skill-card', 'glass', { visible: isVisible }]" style="--delay: 0s">
          <div class="card-header">
            <span class="card-icon">⚡</span>
            <h3>Frontend</h3>
          </div>
          <div class="skill-bars">
            <div class="skill-bar-item" v-for="skill in frontendSkills" :key="skill.name">
              <div class="skill-info">
                <span class="skill-name">{{ skill.name }}</span>
                <span class="skill-percent">{{ skill.level }}%</span>
              </div>
              <div class="skill-bar">
                <div
                  class="skill-bar-fill"
                  :style="{ width: isVisible ? skill.level + '%' : '0%', '--color': skill.color }"
                ></div>
              </div>
            </div>
          </div>
        </div>

        <!-- UI Libraries -->
        <div :class="['skill-card', 'glass', { visible: isVisible }]" style="--delay: 0.15s">
          <div class="card-header">
            <span class="card-icon">🎨</span>
            <h3>UI Libraries</h3>
          </div>
          <div class="skill-tags">
            <span class="skill-tag" v-for="lib in uiLibs" :key="lib">{{ lib }}</span>
          </div>
        </div>

        <!-- Backend -->
        <div :class="['skill-card', 'glass', { visible: isVisible }]" style="--delay: 0.3s">
          <div class="card-header">
            <span class="card-icon">🔧</span>
            <h3>Backend</h3>
          </div>
          <div class="skill-bars">
            <div class="skill-bar-item" v-for="skill in backendSkills" :key="skill.name">
              <div class="skill-info">
                <span class="skill-name">{{ skill.name }}</span>
                <span class="skill-percent">{{ skill.level }}%</span>
              </div>
              <div class="skill-bar">
                <div
                  class="skill-bar-fill"
                  :style="{ width: isVisible ? skill.level + '%' : '0%', '--color': skill.color }"
                ></div>
              </div>
            </div>
          </div>
        </div>

        <!-- Tools -->
        <div :class="['skill-card', 'glass', { visible: isVisible }]" style="--delay: 0.45s">
          <div class="card-header">
            <span class="card-icon">🛠️</span>
            <h3>Công cụ</h3>
          </div>
          <div class="skill-tags">
            <span class="skill-tag tool-tag" v-for="tool in tools" :key="tool.name">
              <span>{{ tool.icon }}</span> {{ tool.name }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const skillsRef = ref(null)
const isVisible = ref(false)

const frontendSkills = [
  { name: 'JavaScript', level: 95, color: '#f7df1e' },
  { name: 'HTML5 / CSS3', level: 95, color: '#e34f26' },
  { name: 'Vue.js', level: 90, color: '#42b883' },
  { name: 'TypeScript', level: 88, color: '#3178c6' },
  { name: 'React', level: 85, color: '#61dafb' },
  { name: 'Next.js', level: 80, color: '#a78bfa' },
]

const uiLibs = ['Ant Design', 'Shadcn UI', 'Tailwind CSS', 'Element Plus', 'Vuetify', 'Bootstrap']

const backendSkills = [
  { name: 'Node.js', level: 75, color: '#68a063' },
  { name: 'NestJS', level: 70, color: '#e0234e' },
]

const tools = [
  { name: 'Git', icon: '📦' },
  { name: 'VS Code', icon: '💻' },
  { name: 'Vite', icon: '⚡' },
  { name: 'Webpack', icon: '📦' },
  { name: 'Figma', icon: '🎨' },
  { name: 'Docker', icon: '🐳' },
]

let observer = null

onMounted(() => {
  observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting) isVisible.value = true
    },
    { threshold: 0.15 }
  )
  if (skillsRef.value) observer.observe(skillsRef.value)
})

onUnmounted(() => {
  if (observer) observer.disconnect()
})
</script>

<style scoped>
.skills {
  padding: 120px 0;
  position: relative;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
}

.skill-card {
  padding: 32px;
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1);
  transition-delay: var(--delay, 0s);
}

.skill-card.visible {
  opacity: 1;
  transform: translateY(0);
}

.skill-card:hover {
  border-color: rgba(99, 102, 241, 0.3);
  box-shadow: 0 8px 32px rgba(99, 102, 241, 0.1);
  transform: translateY(-4px);
}

.card-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 24px;
}

.card-icon {
  font-size: 1.5rem;
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(99, 102, 241, 0.1);
  border-radius: 12px;
}

.card-header h3 {
  font-size: 1.2rem;
  font-weight: 700;
}

/* Skill Bars */
.skill-bar-item {
  margin-bottom: 16px;
}

.skill-bar-item:last-child {
  margin-bottom: 0;
}

.skill-info {
  display: flex;
  justify-content: space-between;
  margin-bottom: 6px;
}

.skill-name {
  font-size: 0.9rem;
  font-weight: 500;
  color: #e2e8f0;
}

.skill-percent {
  font-size: 0.85rem;
  font-family: 'JetBrains Mono', monospace;
  color: #a78bfa;
  font-weight: 600;
}

.skill-bar {
  height: 8px;
  background: rgba(255, 255, 255, 0.06);
  border-radius: 4px;
  overflow: hidden;
}

.skill-bar-fill {
  height: 100%;
  border-radius: 4px;
  background: linear-gradient(90deg, var(--color, #6366f1), #a78bfa);
  transition: width 1.2s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
}

.skill-bar-fill::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  background-size: 200% 100%;
  animation: shimmer 2s infinite;
}

@keyframes shimmer {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}

/* Skill Tags */
.skill-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.skill-tag {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 8px 16px;
  background: rgba(99, 102, 241, 0.08);
  border: 1px solid rgba(99, 102, 241, 0.15);
  border-radius: 8px;
  font-size: 0.85rem;
  color: #cbd5e1;
  font-weight: 500;
  transition: all 0.3s;
}

.skill-tag:hover {
  background: rgba(99, 102, 241, 0.15);
  border-color: rgba(99, 102, 241, 0.3);
  color: #f1f5f9;
  transform: translateY(-2px);
}

.tool-tag {
  background: rgba(34, 211, 238, 0.08);
  border-color: rgba(34, 211, 238, 0.15);
}

.tool-tag:hover {
  background: rgba(34, 211, 238, 0.15);
  border-color: rgba(34, 211, 238, 0.3);
}

@media (max-width: 768px) {
  .skills-grid {
    grid-template-columns: 1fr;
  }

  .skill-card { padding: 24px; }
}
</style>
