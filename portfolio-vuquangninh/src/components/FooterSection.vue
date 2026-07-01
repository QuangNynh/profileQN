<template>
  <footer class="footer">
    <div class="footer-border"></div>
    <div class="container">
      <div class="footer-content">
        <div class="footer-info">
          <p class="footer-credit">
            Designed & Built with <span class="heart">❤️</span> by
            <strong>Vũ Quang Ninh</strong>
          </p>
          <p class="footer-copy">© 2024 - Tất cả quyền được bảo lưu.</p>
        </div>

        <div class="footer-links">
          <a href="https://github.com/QuangNynh" target="_blank" rel="noopener" class="footer-social">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/>
            </svg>
          </a>
        </div>

        <button class="back-to-top" @click="scrollToTop" aria-label="Back to top">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
            <polyline points="18 15 12 9 6 15"/>
          </svg>
        </button>
      </div>
    </div>
  </footer>
</template>

<script setup>
const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<style scoped>
.footer {
  position: relative;
  padding: 40px 0;
  z-index: 1;
}

.footer-border {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(99, 102, 241, 0.3), rgba(139, 92, 246, 0.3), transparent);
}

.footer-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.footer-credit {
  font-size: 0.9rem;
  color: #64748b;
  margin-bottom: 4px;
}

.footer-credit strong {
  color: #e2e8f0;
}

.heart {
  display: inline-block;
  animation: heartBeat 1.5s infinite;
}

@keyframes heartBeat {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.2); }
}

.footer-copy {
  font-size: 0.8rem;
  color: #475569;
}

.footer-social {
  color: #64748b;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  padding: 8px;
  border-radius: 8px;
}

.footer-social:hover {
  color: #a78bfa;
  background: rgba(99, 102, 241, 0.1);
}

.back-to-top {
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(22, 22, 31, 0.8);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(99, 102, 241, 0.2);
  border-radius: 12px;
  color: #a78bfa;
  cursor: pointer;
  transition: all 0.3s;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
  40% { transform: translateY(-6px); }
  60% { transform: translateY(-3px); }
}

.back-to-top:hover {
  background: rgba(99, 102, 241, 0.2);
  border-color: rgba(99, 102, 241, 0.4);
  color: #f1f5f9;
  animation: none;
  transform: translateY(-2px);
}

@media (max-width: 768px) {
  .footer-content {
    flex-direction: column;
    gap: 20px;
    text-align: center;
  }
}
</style>
