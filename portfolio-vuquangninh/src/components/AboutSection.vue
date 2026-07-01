<template>
  <section class="about" id="about">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Về tôi</h2>
        <p class="section-subtitle">Tìm hiểu thêm về con người và đam mê của tôi</p>
      </div>

      <div class="about-grid" ref="aboutRef">
        <div :class="['about-left', { visible: isVisible }]">
          <div class="about-avatar-card glass">
            <div class="avatar-container">
              <div class="avatar-bg-glow"></div>
              <img
                src="https://avatars.githubusercontent.com/u/176261097?v=4"
                alt="Vũ Quang Ninh"
                class="about-avatar"
              />
            </div>
            <div class="avatar-info">
              <h3>Vũ Quang Ninh</h3>
              <p>Frontend Developer</p>
              <div class="status-badge">
                <span class="status-dot"></span>
                Sẵn sàng làm việc
              </div>
            </div>
          </div>
        </div>

        <div :class="['about-right', { visible: isVisible }]">
          <p class="about-text">
            Tôi là <strong>Vũ Quang Ninh</strong>, một Frontend Developer với niềm đam mê
            tạo ra những giao diện web hiện đại và thân thiện với người dùng. Tôi luôn tìm
            cách áp dụng các công nghệ mới nhất để xây dựng những sản phẩm web chất lượng cao,
            từ các ứng dụng quản lý doanh nghiệp đến các trang landing page sáng tạo.
          </p>

          <p class="about-text">
            Với kinh nghiệm làm việc cùng <strong>Vue.js, React, TypeScript</strong> và các
            framework hiện đại, tôi luôn hướng tới việc tạo ra code sạch, hiệu suất cao
            và dễ bảo trì.
          </p>

          <!-- Stats -->
          <div class="stats-grid">
            <div class="stat-item" v-for="stat in stats" :key="stat.label">
              <span class="stat-number">{{ isVisible ? stat.value : 0 }}+</span>
              <span class="stat-label">{{ stat.label }}</span>
            </div>
          </div>

          <!-- Tags -->
          <div class="interest-tags">
            <span class="tag" v-for="(tag, i) in tags" :key="tag" :style="{ animationDelay: `${i * 0.1}s` }">
              {{ tag }}
            </span>
          </div>

          <!-- Download CV -->
          <a href="/cv-vuquangninh.pdf" download="CV-Vu-Quang-Ninh.pdf" class="btn-download">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
              <polyline points="7 10 12 15 17 10"/>
              <line x1="12" y1="15" x2="12" y2="3"/>
            </svg>
            Tải CV
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const aboutRef = ref(null)
const isVisible = ref(false)

const stats = [
  { value: 22, label: 'Repositories' },
  { value: 2, label: 'Năm kinh nghiệm' },
  { value: 10, label: 'Dự án hoàn thành' },
]

const tags = ['Clean Code', 'UI/UX', 'Performance', 'Responsive', 'Accessibility']

let observer = null

onMounted(() => {
  observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting) {
        isVisible.value = true
      }
    },
    { threshold: 0.2 }
  )
  if (aboutRef.value) observer.observe(aboutRef.value)
})

onUnmounted(() => {
  if (observer) observer.disconnect()
})
</script>

<style scoped>
.about {
  padding: 120px 0;
  position: relative;
}

.about-grid {
  display: grid;
  grid-template-columns: 380px 1fr;
  gap: 60px;
  align-items: start;
}

/* Left - Avatar Card */
.about-left {
  opacity: 0;
  transform: translateX(-40px);
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.about-left.visible {
  opacity: 1;
  transform: translateX(0);
}

.about-avatar-card {
  padding: 32px;
  text-align: center;
  position: relative;
  overflow: hidden;
}

.about-avatar-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 120px;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.2), rgba(139, 92, 246, 0.2));
  border-radius: 16px 16px 0 0;
}

.avatar-container {
  position: relative;
  width: 160px;
  height: 160px;
  margin: 20px auto 20px;
}

.avatar-bg-glow {
  position: absolute;
  inset: -15px;
  border-radius: 50%;
  background: conic-gradient(from 0deg, #6366f1, #8b5cf6, #a78bfa, #22d3ee, #6366f1);
  animation: rotateGlow 4s linear infinite;
  opacity: 0.6;
  filter: blur(8px);
}

@keyframes rotateGlow {
  to { transform: rotate(360deg); }
}

.about-avatar {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
  position: relative;
  z-index: 2;
  border: 4px solid #16161f;
}

.avatar-info h3 {
  font-size: 1.3rem;
  font-weight: 700;
  margin-bottom: 4px;
}

.avatar-info p {
  color: #94a3b8;
  font-size: 0.9rem;
  margin-bottom: 16px;
}

.status-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 16px;
  background: rgba(34, 197, 94, 0.1);
  border: 1px solid rgba(34, 197, 94, 0.2);
  border-radius: 20px;
  font-size: 0.8rem;
  color: #22c55e;
  font-weight: 500;
}

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #22c55e;
  animation: statusPulse 2s infinite;
}

@keyframes statusPulse {
  0%, 100% { box-shadow: 0 0 0 0 rgba(34, 197, 94, 0.4); }
  50% { box-shadow: 0 0 0 6px rgba(34, 197, 94, 0); }
}

/* Right */
.about-right {
  opacity: 0;
  transform: translateX(40px);
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1) 0.2s;
}

.about-right.visible {
  opacity: 1;
  transform: translateX(0);
}

.about-text {
  font-size: 1.05rem;
  color: #94a3b8;
  line-height: 1.8;
  margin-bottom: 20px;
}

.about-text strong {
  color: #f1f5f9;
}

/* Stats */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin: 32px 0;
}

.stat-item {
  text-align: center;
  padding: 20px 16px;
  background: rgba(22, 22, 31, 0.6);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 12px;
  transition: all 0.3s;
}

.stat-item:hover {
  border-color: rgba(99, 102, 241, 0.3);
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.2);
}

.stat-number {
  display: block;
  font-size: 2rem;
  font-weight: 800;
  background: linear-gradient(135deg, #6366f1, #a78bfa);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 4px;
}

.stat-label {
  font-size: 0.8rem;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* Tags */
.interest-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 32px;
}

.tag {
  padding: 6px 16px;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.2);
  border-radius: 20px;
  font-size: 0.8rem;
  color: #a78bfa;
  font-weight: 500;
  transition: all 0.3s;
}

.tag:hover {
  background: rgba(99, 102, 241, 0.2);
  border-color: rgba(99, 102, 241, 0.4);
  transform: translateY(-2px);
}

/* Download Button */
.btn-download {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 12px 28px;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  color: #fff;
  font-weight: 600;
  font-size: 0.95rem;
  border-radius: 12px;
  transition: all 0.3s;
  box-shadow: 0 4px 20px rgba(99, 102, 241, 0.3);
}

.btn-download:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(99, 102, 241, 0.4);
}

@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .stats-grid {
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
  }

  .stat-number { font-size: 1.5rem; }
  .stat-item { padding: 16px 12px; }
}
</style>
