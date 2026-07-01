<template>
  <section class="projects" id="projects">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Dự án</h2>
        <p class="section-subtitle">Một số dự án nổi bật của tôi</p>
      </div>

      <!-- Filter Tabs -->
      <div class="filter-tabs">
        <button
          v-for="tab in tabs"
          :key="tab.value"
          :class="['filter-tab', { active: activeTab === tab.value }]"
          @click="activeTab = tab.value"
        >
          {{ tab.label }}
        </button>
      </div>

      <!-- Projects Grid -->
      <div class="projects-grid" ref="projectsRef">
        <div
          v-for="(project, index) in filteredProjects"
          :key="project.title"
          :class="['project-card', 'glass', { visible: isVisible }]"
          :style="{ '--delay': index * 0.15 + 's' }"
        >
          <div class="card-banner" :style="{ background: project.gradient }">
            <span class="project-number">{{ String(index + 1).padStart(2, '0') }}</span>
          </div>

          <div class="card-body">
            <h3 class="project-title">{{ project.title }}</h3>
            <p class="project-desc">{{ project.description }}</p>

            <div class="project-tech">
              <span class="tech-badge" v-for="tech in project.tech" :key="tech">{{ tech }}</span>
            </div>

            <div class="project-links">
              <a :href="project.github" target="_blank" rel="noopener" class="project-link">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/>
                </svg>
                Code
              </a>
              <a
                v-if="project.live"
                :href="project.live"
                target="_blank"
                rel="noopener"
                class="project-link live-link"
              >
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/>
                  <polyline points="15 3 21 3 21 9"/>
                  <line x1="10" y1="14" x2="21" y2="3"/>
                </svg>
                Live Demo
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const projectsRef = ref(null)
const isVisible = ref(false)
const activeTab = ref('all')

const tabs = [
  { label: 'Tất cả', value: 'all' },
  { label: 'Vue.js', value: 'Vue.js' },
  { label: 'React', value: 'React' },
  { label: 'Next.js', value: 'Next.js' },
]

const projects = [
  {
    title: 'Dashboard Management System',
    description: 'Hệ thống quản lý dashboard với giao diện hiện đại, hỗ trợ quản lý dữ liệu, biểu đồ thống kê và báo cáo.',
    tech: ['Vue.js', 'TypeScript', 'Ant Design', 'Vite'],
    github: 'https://github.com/QuangNynh/base_dashboard',
    live: 'https://base-dashboard-nine.vercel.app',
    gradient: 'linear-gradient(135deg, rgba(99, 102, 241, 0.3), rgba(139, 92, 246, 0.3))',
  },
  {
    title: 'Customer Management App',
    description: 'Ứng dụng quản lý khách hàng với React, hỗ trợ CRUD, tìm kiếm và phân trang.',
    tech: ['React', 'TypeScript', 'Vite'],
    github: 'https://github.com/QuangNynh/customer-react-vite',
    live: 'https://customer-react-vite.vercel.app',
    gradient: 'linear-gradient(135deg, rgba(34, 211, 238, 0.3), rgba(99, 102, 241, 0.3))',
  },
  {
    title: 'Frontend Developer Tools',
    description: 'Bộ công cụ hỗ trợ phát triển frontend, bao gồm các tiện ích chuyển đổi, format code và tạo component.',
    tech: ['TypeScript', 'React', 'Node.js'],
    github: 'https://github.com/QuangNynh/toolFe',
    live: null,
    gradient: 'linear-gradient(135deg, rgba(167, 139, 250, 0.3), rgba(34, 211, 238, 0.3))',
  },
  {
    title: 'Next.js UI Components',
    description: 'Thư viện UI components được xây dựng với Next.js và Shadcn UI cho các dự án web hiện đại.',
    tech: ['Next.js', 'TypeScript', 'Shadcn UI'],
    github: 'https://github.com/QuangNynh/nextjs-ui',
    live: null,
    gradient: 'linear-gradient(135deg, rgba(139, 92, 246, 0.3), rgba(167, 139, 250, 0.3))',
  },
]

const filteredProjects = computed(() => {
  if (activeTab.value === 'all') return projects
  return projects.filter(p => p.tech.includes(activeTab.value))
})

let observer = null

onMounted(() => {
  observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting) isVisible.value = true
    },
    { threshold: 0.1 }
  )
  if (projectsRef.value) observer.observe(projectsRef.value)
})

onUnmounted(() => {
  if (observer) observer.disconnect()
})
</script>

<style scoped>
.projects {
  padding: 120px 0;
  position: relative;
}

/* Filter Tabs */
.filter-tabs {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-bottom: 48px;
}

.filter-tab {
  padding: 8px 20px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  background: rgba(22, 22, 31, 0.4);
  color: #94a3b8;
  font-size: 0.9rem;
  font-weight: 500;
  font-family: 'Inter', sans-serif;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
}

.filter-tab:hover {
  border-color: rgba(99, 102, 241, 0.3);
  color: #f1f5f9;
}

.filter-tab.active {
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  color: #fff;
  border-color: transparent;
  box-shadow: 0 4px 16px rgba(99, 102, 241, 0.3);
}

/* Projects Grid */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
}

.project-card {
  overflow: hidden;
  opacity: 0;
  transform: translateY(40px);
  transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1);
  transition-delay: var(--delay, 0s);
}

.project-card.visible {
  opacity: 1;
  transform: translateY(0);
}

.project-card:hover {
  transform: translateY(-8px);
  border-color: rgba(99, 102, 241, 0.4);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3), 0 0 30px rgba(99, 102, 241, 0.1);
}

.card-banner {
  height: 140px;
  display: flex;
  align-items: flex-end;
  padding: 20px 24px;
  position: relative;
  overflow: hidden;
}

.card-banner::before {
  content: '';
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(
    -45deg,
    transparent,
    transparent 10px,
    rgba(255, 255, 255, 0.02) 10px,
    rgba(255, 255, 255, 0.02) 20px
  );
}

.project-number {
  font-family: 'JetBrains Mono', monospace;
  font-size: 3rem;
  font-weight: 900;
  color: rgba(255, 255, 255, 0.1);
  position: relative;
}

.card-body {
  padding: 24px;
}

.project-title {
  font-size: 1.2rem;
  font-weight: 700;
  margin-bottom: 12px;
  color: #f1f5f9;
}

.project-desc {
  font-size: 0.9rem;
  color: #94a3b8;
  line-height: 1.6;
  margin-bottom: 16px;
}

.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 20px;
}

.tech-badge {
  padding: 4px 12px;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.15);
  border-radius: 6px;
  font-size: 0.75rem;
  color: #a78bfa;
  font-weight: 500;
}

.project-links {
  display: flex;
  gap: 12px;
}

.project-link {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 8px 16px;
  border-radius: 8px;
  font-size: 0.85rem;
  font-weight: 500;
  color: #94a3b8;
  border: 1px solid rgba(255, 255, 255, 0.08);
  transition: all 0.3s;
}

.project-link:hover {
  color: #f1f5f9;
  border-color: rgba(99, 102, 241, 0.3);
  background: rgba(99, 102, 241, 0.1);
}

.live-link {
  color: #22d3ee;
  border-color: rgba(34, 211, 238, 0.2);
}

.live-link:hover {
  border-color: rgba(34, 211, 238, 0.4);
  background: rgba(34, 211, 238, 0.1);
}

@media (max-width: 768px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }

  .filter-tabs {
    flex-wrap: wrap;
  }

  .card-banner { height: 100px; }
}
</style>
