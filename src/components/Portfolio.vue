<script setup lang="ts">
import { ref } from 'vue'

const projects = ref([
  {
    title: 'E-Commerce Fashion',
    category: 'E-Commerce',
    description: 'Plateforme de vente en ligne moderne avec gestion des stocks',
    color: '#2563eb'
  },
  {
    title: 'Application Fitness',
    category: 'Mobile App',
    description: 'Application de suivi d\'entraînement et nutrition',
    color: '#10b981'
  },
  {
    title: 'Dashboard Analytics',
    category: 'Web App',
    description: 'Tableau de bord analytique en temps réel',
    color: '#f59e0b'
  },
  {
    title: 'Site Corporate',
    category: 'Website',
    description: 'Site vitrine pour entreprise internationale',
    color: '#8b5cf6'
  },
  {
    title: 'Plateforme SaaS',
    category: 'Web App',
    description: 'Solution cloud pour gestion de projets',
    color: '#ef4444'
  },
  {
    title: 'App Réservation',
    category: 'Mobile App',
    description: 'Système de réservation pour restaurants',
    color: '#06b6d4'
  }
])
</script>

<template>
  <div class="portfolio">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Notre Portfolio</h2>
        <p class="section-subtitle">
          Découvrez quelques-uns de nos projets les plus récents
        </p>
      </div>

      <div class="portfolio-grid">
        <div
          v-for="(project, index) in projects"
          :key="index"
          class="project-card"
        >
          <div
            class="project-image"
            :style="{ background: `linear-gradient(135deg, ${project.color} 0%, ${project.color}dd 100%)` }"
          >
            <div class="project-overlay">
              <span class="project-icon">🚀</span>
            </div>
          </div>
          <div class="project-info">
            <span class="project-category">{{ project.category }}</span>
            <h3 class="project-title">{{ project.title }}</h3>
            <p class="project-description">{{ project.description }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.portfolio {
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

.portfolio-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 32px;
}

.project-card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  border: 2px solid var(--border);
  transition: all 0.3s ease;
  cursor: pointer;
}

.project-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.1);
  border-color: transparent;
}

.project-image {
  width: 100%;
  height: 250px;
  position: relative;
  overflow: hidden;
}

.project-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.2);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.project-card:hover .project-overlay {
  opacity: 1;
}

.project-icon {
  font-size: 48px;
  transform: scale(0.8);
  transition: transform 0.3s ease;
}

.project-card:hover .project-icon {
  transform: scale(1);
}

.project-info {
  padding: 24px;
}

.project-category {
  display: inline-block;
  font-size: 12px;
  font-weight: 600;
  color: var(--primary);
  background: rgba(37, 99, 235, 0.1);
  padding: 4px 12px;
  border-radius: 20px;
  margin-bottom: 12px;
}

.project-title {
  font-size: 20px;
  font-weight: 600;
  color: var(--text-dark);
  margin-bottom: 8px;
}

.project-description {
  font-size: 14px;
  color: var(--text-light);
  line-height: 1.6;
}

@media (max-width: 768px) {
  .portfolio {
    padding: 60px 16px;
  }

  .portfolio-grid {
    grid-template-columns: 1fr;
    gap: 24px;
  }
}
</style>
