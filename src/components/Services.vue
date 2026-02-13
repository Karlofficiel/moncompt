<script setup lang="ts">
import { ref } from 'vue'

const services = ref([
  {
    title: 'Développement Web',
    description: 'Sites web modernes et performants, adaptés à tous les appareils avec les dernières technologies',
    icon: '🌐'
  },
  {
    title: 'Applications Mobile',
    description: 'Applications natives et hybrides offrant une expérience utilisateur exceptionnelle',
    icon: '📱'
  },
  {
    title: 'Design UI/UX',
    description: 'Interfaces intuitives et esthétiques centrées sur l\'expérience utilisateur',
    icon: '🎨'
  },
  {
    title: 'E-Commerce',
    description: 'Solutions de boutique en ligne complètes pour maximiser vos ventes en ligne',
    icon: '🛒'
  },
  {
    title: 'SEO & Marketing',
    description: 'Optimisation pour les moteurs de recherche et stratégies marketing digitales',
    icon: '📊'
  },
  {
    title: 'Maintenance',
    description: 'Support technique continu et mises à jour pour garantir la performance',
    icon: '🔧'
  }
])
</script>

<template>
  <div class="services">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Nos Services</h2>
        <p class="section-subtitle">
          Des solutions complètes pour répondre à tous vos besoins digitaux
        </p>
      </div>

      <div class="services-grid">
        <div
          v-for="(service, index) in services"
          :key="index"
          class="service-card"
        >
          <div class="service-icon">{{ service.icon }}</div>
          <h3 class="service-title">{{ service.title }}</h3>
          <p class="service-description">{{ service.description }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.services {
  width: 100%;
  padding: 80px 24px;
  background: var(--bg-white);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.section-header {
  text-align: center;
  margin-bottom: 64px;
}

.section-title {
  font-size: clamp(32px, 4vw, 48px);
  font-weight: 700;
  color: var(--text-dark);
  margin-bottom: 16px;
}

.section-subtitle {
  font-size: 18px;
  color: var(--text-light);
  max-width: 600px;
  margin: 0 auto;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 32px;
}

.service-card {
  background: white;
  padding: 40px 32px;
  border-radius: 16px;
  border: 2px solid var(--border);
  transition: all 0.3s ease;
  cursor: pointer;
}

.service-card:hover {
  border-color: var(--primary);
  transform: translateY(-8px);
  box-shadow: 0 12px 40px rgba(37, 99, 235, 0.15);
}

.service-icon {
  font-size: 48px;
  margin-bottom: 24px;
}

.service-title {
  font-size: 24px;
  font-weight: 600;
  color: var(--text-dark);
  margin-bottom: 16px;
}

.service-description {
  font-size: 16px;
  color: var(--text-light);
  line-height: 1.6;
}

@media (max-width: 768px) {
  .services {
    padding: 60px 16px;
  }

  .services-grid {
    grid-template-columns: 1fr;
    gap: 24px;
  }

  .service-card {
    padding: 32px 24px;
  }
}
</style>
