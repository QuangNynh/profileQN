<template>
  <section class="experience" id="experience">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Kinh nghiệm</h2>
        <p class="section-subtitle">Hành trình phát triển sự nghiệp</p>
      </div>

      <div class="timeline" ref="timelineRef">
        <div class="timeline-line"></div>

        <div
          v-for="(item, index) in timeline"
          :key="index"
          :class="['timeline-item', index % 2 === 0 ? 'left' : 'right', { visible: isVisible }]"
          :style="{ '--delay': index * 0.25 + 's' }"
        >
          <div class="timeline-dot" :class="{ current: item.current }">
            <span v-if="item.current" class="dot-pulse"></span>
          </div>

          <div class="timeline-card glass">
            <div class="card-period">
              <span class="period-badge">{{ item.period }}</span>
              <span v-if="item.current" class="current-badge">Hiện tại</span>
            </div>
            <h3 class="card-role">{{ item.role }}</h3>
            <p class="card-company">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/>
                <polyline points="9 22 9 12 15 12 15 22"/>
              </svg>
              {{ item.company }}
            </p>
            <p class="card-desc">{{ item.description }}</p>
            <div class="card-skills">
              <span class="skill-chip" v-for="skill in item.skills" :key="skill">{{ skill }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const timelineRef = ref(null)
const isVisible = ref(false)

const timeline = [
  {
    period: '2024 - Hiện tại',
    role: 'Frontend Developer',
    company: 'Công ty Phần mềm',
    description: 'Phát triển và bảo trì các ứng dụng web sử dụng Vue.js, React và TypeScript. Xây dựng dashboard quản lý, hệ thống CMS và các công cụ nội bộ.',
    skills: ['Vue.js', 'React', 'TypeScript', 'Ant Design'],
    current: true,
  },
  {
    period: '2023 - 2024',
    role: 'Junior Frontend Developer',
    company: 'Startup Tech',
    description: 'Tham gia phát triển các trang web thương mại điện tử, landing page. Sử dụng React, Next.js để xây dựng giao diện responsive.',
    skills: ['React', 'Next.js', 'Tailwind CSS'],
    current: false,
  },
  {
    period: '2022 - 2023',
    role: 'Intern Frontend Developer',
    company: 'Công ty Công nghệ',
    description: 'Học hỏi và thực hành các kỹ năng frontend cơ bản. Tham gia fix bug, xây dựng các component UI và viết unit test.',
    skills: ['HTML', 'CSS', 'JavaScript', 'Vue.js'],
    current: false,
  },
]

let observer = null

onMounted(() => {
  observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting) isVisible.value = true
    },
    { threshold: 0.15 }
  )
  if (timelineRef.value) observer.observe(timelineRef.value)
})

onUnmounted(() => {
  if (observer) observer.disconnect()
})
</script>

<style scoped>
.experience {
  padding: 120px 0;
  position: relative;
}

.timeline {
  position: relative;
  max-width: 900px;
  margin: 0 auto;
  padding: 20px 0;
}

/* Center Line */
.timeline-line {
  position: absolute;
  left: 50%;
  top: 0;
  bottom: 0;
  width: 2px;
  background: linear-gradient(to bottom, transparent, #6366f1, #8b5cf6, #a78bfa, transparent);
  transform: translateX(-50%);
}

/* Timeline Item */
.timeline-item {
  position: relative;
  width: 50%;
  padding: 0 40px 60px;
  opacity: 0;
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
  transition-delay: var(--delay, 0s);
}

.timeline-item.left {
  left: 0;
  text-align: right;
  padding-right: 60px;
  transform: translateX(-40px);
}

.timeline-item.right {
  left: 50%;
  padding-left: 60px;
  transform: translateX(40px);
}

.timeline-item.visible {
  opacity: 1;
  transform: translateX(0);
}

/* Timeline Dot */
.timeline-dot {
  position: absolute;
  top: 24px;
  width: 16px;
  height: 16px;
  background: #1a1a2e;
  border: 3px solid #6366f1;
  border-radius: 50%;
  z-index: 2;
}

.timeline-item.left .timeline-dot {
  right: -8px;
}

.timeline-item.right .timeline-dot {
  left: -8px;
}

.timeline-dot.current {
  background: #6366f1;
  box-shadow: 0 0 20px rgba(99, 102, 241, 0.5);
}

.dot-pulse {
  position: absolute;
  inset: -6px;
  border-radius: 50%;
  border: 2px solid rgba(99, 102, 241, 0.4);
  animation: dotPulseAnim 2s infinite;
}

@keyframes dotPulseAnim {
  0% { transform: scale(1); opacity: 1; }
  100% { transform: scale(2); opacity: 0; }
}

/* Card */
.timeline-card {
  padding: 24px;
  text-align: left;
  transition: all 0.3s;
}

.timeline-card:hover {
  border-color: rgba(99, 102, 241, 0.3);
  transform: translateY(-4px);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.2);
}

.card-period {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
  flex-wrap: wrap;
}

.period-badge {
  padding: 4px 12px;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.2);
  border-radius: 6px;
  font-size: 0.8rem;
  font-family: 'JetBrains Mono', monospace;
  color: #a78bfa;
  font-weight: 500;
}

.current-badge {
  padding: 4px 10px;
  background: rgba(34, 197, 94, 0.1);
  border: 1px solid rgba(34, 197, 94, 0.2);
  border-radius: 6px;
  font-size: 0.75rem;
  color: #22c55e;
  font-weight: 600;
}

.card-role {
  font-size: 1.15rem;
  font-weight: 700;
  color: #f1f5f9;
  margin-bottom: 6px;
}

.card-company {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.9rem;
  color: #64748b;
  margin-bottom: 14px;
}

.card-desc {
  font-size: 0.9rem;
  color: #94a3b8;
  line-height: 1.6;
  margin-bottom: 16px;
}

.card-skills {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.skill-chip {
  padding: 3px 10px;
  background: rgba(99, 102, 241, 0.08);
  border-radius: 4px;
  font-size: 0.75rem;
  color: #94a3b8;
  font-weight: 500;
}

@media (max-width: 768px) {
  .timeline-line {
    left: 20px;
  }

  .timeline-item {
    width: 100%;
    padding: 0 0 40px 50px;
    text-align: left;
  }

  .timeline-item.left,
  .timeline-item.right {
    left: 0;
    padding-left: 50px;
    padding-right: 0;
    text-align: left;
    transform: translateX(-30px);
  }

  .timeline-item.left .timeline-dot,
  .timeline-item.right .timeline-dot {
    left: 12px;
    right: auto;
  }
}
</style>
