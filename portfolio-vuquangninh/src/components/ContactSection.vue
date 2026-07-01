<template>
  <section class="contact" id="contact">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Liên hệ</h2>
        <p class="section-subtitle">Hãy kết nối với tôi!</p>
      </div>

      <p class="contact-cta">
        Sẵn sàng hợp tác? Hãy để lại lời nhắn cho tôi. 🚀
      </p>

      <div class="contact-grid" ref="contactRef">
        <!-- Contact Info -->
        <div :class="['contact-info', { visible: isVisible }]">
          <div class="info-card glass" v-for="(info, i) in contactInfo" :key="info.label" :style="{ '--delay': i * 0.1 + 's' }">
            <span class="info-icon">{{ info.icon }}</span>
            <div>
              <p class="info-label">{{ info.label }}</p>
              <a v-if="info.link" :href="info.link" target="_blank" rel="noopener" class="info-value info-link">
                {{ info.value }}
              </a>
              <p v-else class="info-value">{{ info.value }}</p>
            </div>
          </div>
        </div>

        <!-- Contact Form -->
        <div :class="['contact-form-wrapper', { visible: isVisible }]">
          <form class="contact-form glass" @submit.prevent="handleSubmit" v-if="!submitted">
            <div class="form-group">
              <input
                type="text"
                id="contact-name"
                v-model="form.name"
                placeholder=" "
                required
              />
              <label for="contact-name">Họ và tên</label>
              <span class="focus-line"></span>
            </div>

            <div class="form-group">
              <input
                type="email"
                id="contact-email"
                v-model="form.email"
                placeholder=" "
                required
              />
              <label for="contact-email">Email</label>
              <span class="focus-line"></span>
            </div>

            <div class="form-group">
              <input
                type="text"
                id="contact-subject"
                v-model="form.subject"
                placeholder=" "
                required
              />
              <label for="contact-subject">Chủ đề</label>
              <span class="focus-line"></span>
            </div>

            <div class="form-group">
              <textarea
                id="contact-message"
                v-model="form.message"
                placeholder=" "
                rows="4"
                required
              ></textarea>
              <label for="contact-message">Lời nhắn</label>
              <span class="focus-line"></span>
            </div>

            <button type="submit" class="submit-btn">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="22" y1="2" x2="11" y2="13"/>
                <polygon points="22 2 15 22 11 13 2 9 22 2"/>
              </svg>
              Gửi tin nhắn
            </button>
          </form>

          <!-- Success Message -->
          <div class="success-message glass" v-else>
            <div class="success-icon">✅</div>
            <h3>Cảm ơn bạn!</h3>
            <p>Tin nhắn đã được gửi thành công. Tôi sẽ phản hồi sớm nhất có thể!</p>
            <button class="reset-btn" @click="resetForm">Gửi tin nhắn khác</button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, reactive, onMounted, onUnmounted } from 'vue'

const contactRef = ref(null)
const isVisible = ref(false)
const submitted = ref(false)

const form = reactive({
  name: '',
  email: '',
  subject: '',
  message: '',
})

const contactInfo = [
  { icon: '📧', label: 'Email', value: 'ninhvq.dev@gmail.com', link: 'mailto:ninhvq.dev@gmail.com' },
  { icon: '🐙', label: 'GitHub', value: 'github.com/QuangNynh', link: 'https://github.com/QuangNynh' },
  { icon: '📍', label: 'Vị trí', value: 'Việt Nam', link: null },
  { icon: '📱', label: 'Điện thoại', value: '+84 xxx xxx xxx', link: null },
]

const handleSubmit = () => {
  submitted.value = true
}

const resetForm = () => {
  form.name = ''
  form.email = ''
  form.subject = ''
  form.message = ''
  submitted.value = false
}

let observer = null

onMounted(() => {
  observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting) isVisible.value = true
    },
    { threshold: 0.1 }
  )
  if (contactRef.value) observer.observe(contactRef.value)
})

onUnmounted(() => {
  if (observer) observer.disconnect()
})
</script>

<style scoped>
.contact {
  padding: 120px 0;
  position: relative;
}

.contact-cta {
  text-align: center;
  font-size: 1.2rem;
  color: #94a3b8;
  margin-bottom: 48px;
}

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 40px;
  align-items: start;
}

/* Contact Info */
.contact-info {
  display: flex;
  flex-direction: column;
  gap: 16px;
  opacity: 0;
  transform: translateX(-30px);
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.contact-info.visible {
  opacity: 1;
  transform: translateX(0);
}

.info-card {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 20px;
  transition: all 0.3s;
}

.info-card:hover {
  border-color: rgba(99, 102, 241, 0.3);
  transform: translateX(8px);
}

.info-icon {
  font-size: 1.5rem;
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(99, 102, 241, 0.1);
  border-radius: 12px;
  flex-shrink: 0;
}

.info-label {
  font-size: 0.8rem;
  color: #64748b;
  margin-bottom: 2px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.info-value {
  font-size: 0.95rem;
  color: #e2e8f0;
  font-weight: 500;
}

.info-link {
  transition: color 0.3s;
}

.info-link:hover {
  color: #a78bfa;
}

/* Form */
.contact-form-wrapper {
  opacity: 0;
  transform: translateX(30px);
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1) 0.2s;
}

.contact-form-wrapper.visible {
  opacity: 1;
  transform: translateX(0);
}

.contact-form {
  padding: 32px;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.form-group {
  position: relative;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 16px 16px 12px;
  background: rgba(22, 22, 31, 0.6);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 10px;
  color: #f1f5f9;
  font-size: 0.95rem;
  font-family: 'Inter', sans-serif;
  outline: none;
  transition: all 0.3s;
  resize: vertical;
}

.form-group label {
  position: absolute;
  left: 16px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 0.9rem;
  color: #64748b;
  pointer-events: none;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.form-group textarea ~ label {
  top: 20px;
  transform: none;
}

.form-group input:focus,
.form-group textarea:focus {
  border-color: rgba(99, 102, 241, 0.5);
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
}

.form-group input:focus ~ label,
.form-group input:not(:placeholder-shown) ~ label,
.form-group textarea:focus ~ label,
.form-group textarea:not(:placeholder-shown) ~ label {
  top: -10px;
  left: 12px;
  font-size: 0.75rem;
  color: #a78bfa;
  background: #111118;
  padding: 0 6px;
}

.focus-line {
  position: absolute;
  bottom: 0;
  left: 50%;
  width: 0;
  height: 2px;
  background: linear-gradient(90deg, #6366f1, #a78bfa);
  border-radius: 0 0 10px 10px;
  transition: all 0.3s;
}

.form-group input:focus ~ .focus-line,
.form-group textarea:focus ~ .focus-line {
  left: 0;
  width: 100%;
}

.submit-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 14px 32px;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  color: #fff;
  font-size: 0.95rem;
  font-weight: 600;
  font-family: 'Inter', sans-serif;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s;
  box-shadow: 0 4px 20px rgba(99, 102, 241, 0.3);
  align-self: flex-start;
}

.submit-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(99, 102, 241, 0.4);
}

/* Success */
.success-message {
  padding: 48px 32px;
  text-align: center;
  animation: scaleIn 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}

@keyframes scaleIn {
  from { opacity: 0; transform: scale(0.8); }
  to { opacity: 1; transform: scale(1); }
}

.success-icon {
  font-size: 3rem;
  margin-bottom: 16px;
}

.success-message h3 {
  font-size: 1.5rem;
  margin-bottom: 12px;
  color: #22c55e;
}

.success-message p {
  color: #94a3b8;
  margin-bottom: 24px;
}

.reset-btn {
  padding: 10px 24px;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.2);
  color: #a78bfa;
  font-family: 'Inter', sans-serif;
  font-size: 0.9rem;
  font-weight: 500;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
}

.reset-btn:hover {
  background: rgba(99, 102, 241, 0.2);
}

@media (max-width: 768px) {
  .contact-grid {
    grid-template-columns: 1fr;
  }

  .contact-form { padding: 24px; }
}
</style>
