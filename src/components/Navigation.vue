<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

defineProps<{
  currentSection: string
}>()

const emit = defineEmits<{
  navigate: [sectionId: string]
}>()

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

const navigate = (sectionId: string) => {
  emit('navigate', sectionId)
  isMobileMenuOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <nav :class="['navigation', { scrolled: isScrolled }]">
    <div class="nav-container">
      <div class="logo">
        <h2>Karl Officiel</h2>
      </div>

      <button
        class="mobile-menu-btn"
        @click="isMobileMenuOpen = !isMobileMenuOpen"
        :aria-label="isMobileMenuOpen ? 'Fermer le menu' : 'Ouvrir le menu'"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>

      <ul :class="['nav-links', { open: isMobileMenuOpen }]">
        <li><a @click="navigate('home')" :class="{ active: currentSection === 'home' }">Accueil</a></li>
        <li><a @click="navigate('services')" :class="{ active: currentSection === 'services' }">Services</a></li>
        <li><a @click="navigate('about')" :class="{ active: currentSection === 'about' }">À Propos</a></li>
        <li><a @click="navigate('portfolio')" :class="{ active: currentSection === 'portfolio' }">Portfolio</a></li>
        <li><a @click="navigate('contact')" :class="{ active: currentSection === 'contact' }" class="contact-btn">Contact</a></li>
      </ul>
    </div>
  </nav>
</template>

<style scoped>
.navigation {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  transition: all 0.3s ease;
  background: transparent;
  padding: 24px 0;
}

.navigation.scrolled {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
  padding: 16px 0;
}

.nav-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo h2 {
  font-size: 24px;
  font-weight: 700;
  color: var(--primary);
  cursor: pointer;
}

.mobile-menu-btn {
  display: none;
  flex-direction: column;
  gap: 4px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 8px;
}

.mobile-menu-btn span {
  width: 24px;
  height: 2px;
  background: var(--text-dark);
  transition: all 0.3s ease;
}

.nav-links {
  display: flex;
  gap: 40px;
  list-style: none;
  align-items: center;
}

.nav-links a {
  color: var(--text-dark);
  text-decoration: none;
  font-weight: 500;
  cursor: pointer;
  transition: color 0.3s ease;
  position: relative;
}

.nav-links a::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--primary);
  transition: width 0.3s ease;
}

.nav-links a:hover::after,
.nav-links a.active::after {
  width: 100%;
}

.nav-links a:hover {
  color: var(--primary);
}

.contact-btn {
  background: var(--primary);
  color: white !important;
  padding: 10px 24px;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.contact-btn::after {
  display: none;
}

.contact-btn:hover {
  background: var(--primary-dark);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(37, 99, 235, 0.3);
}

@media (max-width: 768px) {
  .mobile-menu-btn {
    display: flex;
  }

  .nav-links {
    position: fixed;
    top: 72px;
    left: 0;
    right: 0;
    flex-direction: column;
    background: white;
    padding: 24px;
    gap: 24px;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
    transform: translateY(-100%);
    opacity: 0;
    pointer-events: none;
    transition: all 0.3s ease;
  }

  .nav-links.open {
    transform: translateY(0);
    opacity: 1;
    pointer-events: all;
  }

  .navigation.scrolled .nav-links {
    top: 64px;
  }
}
</style>
