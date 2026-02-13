<script setup lang="ts">
import { ref } from 'vue'

const stats = ref([
  { number: '6+', label: 'Projets Réalisés' },
  { number: '50%', label: 'Clients Satisfaits' },
  { number: '4+', label: 'Années d\'Expérience' },
  { number: '24/7', label: 'Support Client' }
])
</script>

<template>
  <div class="about">
    <div class="container">
      <div class="about-content">
        <div class="about-text">
          <h2 class="section-title">À Propos de Nous</h2>
          <p class="about-description">
            Je suis une personne passionnée, créatifs et dédiés à la création d'expériences digitales exceptionnelles. Avec des années d'expertise dans le développement web, nous transformons vos idées en solutions innovantes qui font grandir votre entreprise.
          </p>
          <p class="about-description">
            Notre approche combine design moderne, technologies de pointe et stratégie orientée résultats pour livrer des projets qui dépassent vos attentes.
          </p>
          <div class="stats-grid">
            <div
              v-for="(stat, index) in stats"
              :key="index"
              class="stat-item"
            >
              <div class="stat-number">{{ stat.number }}</div>
              <div class="stat-label">{{ stat.label }}</div>
            </div>
          </div>
        </div>

        <div class="about-image">
          <div class="image-placeholder">
            <div class="placeholder-content">
              <span>👋</span>
              <p>Notre Équipe</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.about {
  width: 100%;
  padding: 80px 24px;
  background: var(--bg-light);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.about-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 64px;
  align-items: center;
}

.section-title {
  font-size: clamp(32px, 4vw, 48px);
  font-weight: 700;
  color: var(--text-dark);
  margin-bottom: 24px;
}

.about-description {
  font-size: 16px;
  color: var(--text-light);
  line-height: 1.8;
  margin-bottom: 20px;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 32px;
  margin-top: 48px;
}

.stat-item {
  text-align: left;
}

.stat-number {
  font-size: 40px;
  font-weight: 700;
  color: var(--primary);
  margin-bottom: 8px;
}

.stat-label {
  font-size: 14px;
  color: var(--text-light);
  font-weight: 500;
}

.about-image {
  position: relative;
}

.image-placeholder {
  width: 100%;
  height: 500px;
  background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
  border-radius: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
}

.placeholder-content {
  text-align: center;
  color: white;
}

.placeholder-content span {
  font-size: 80px;
  display: block;
  margin-bottom: 16px;
}

.placeholder-content p {
  font-size: 24px;
  font-weight: 600;
}

@media (max-width: 968px) {
  .about {
    padding: 60px 16px;
  }

  .about-content {
    grid-template-columns: 1fr;
    gap: 48px;
  }

  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 24px;
  }

  .image-placeholder {
    height: 400px;
  }

  .placeholder-content span {
    font-size: 60px;
  }
}
</style>
