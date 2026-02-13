<script setup lang="ts">
</script>

<template>
  <div class="hero">
    <div class="hero-content">
      <h1 class="hero-title">
        Transformez Vos Idées<br />
        En <span class="highlight">Réalité Digitale</span>
      </h1>
      <p class="hero-subtitle">
        Nous créons des expériences numériques exceptionnelles qui propulsent votre entreprise vers le succès
      </p>
      <div class="hero-buttons">
        <button class="btn-primary">Démarrer Maintenant</button>
        <button class="btn-secondary">En Savoir Plus</button>
      </div>
    </div>
    <div class="hero-visual">
      <div class="floating-card card-1"></div>
      <div class="floating-card card-2"></div>
      <div class="floating-card card-3"></div>
    </div>
  </div>
</template>

<style scoped>
.hero {
  width: 100%;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 120px 24px 80px;
  background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
  position: relative;
  overflow: hidden;
}

.hero-content {
  max-width: 1200px;
  margin: 0 auto;
  text-align: center;
  z-index: 2;
}

.hero-title {
  font-size: clamp(32px, 5vw, 64px);
  font-weight: 800;
  color: var(--text-dark);
  line-height: 1.2;
  margin-bottom: 24px;
}

.highlight {
  color: var(--primary);
  position: relative;
}

.hero-subtitle {
  font-size: clamp(16px, 2vw, 20px);
  color: var(--text-light);
  max-width: 600px;
  margin: 0 auto 40px;
  line-height: 1.8;
}

.hero-buttons {
  display: flex;
  gap: 16px;
  justify-content: center;
  flex-wrap: wrap;
}

.btn-primary,
.btn-secondary {
  padding: 16px 32px;
  font-size: 16px;
  font-weight: 600;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: none;
}

.btn-primary {
  background: var(--primary);
  color: white;
}

.btn-primary:hover {
  background: var(--primary-dark);
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(37, 99, 235, 0.3);
}

.btn-secondary {
  background: transparent;
  color: var(--primary);
  border: 2px solid var(--primary);
}

.btn-secondary:hover {
  background: var(--primary);
  color: white;
  transform: translateY(-2px);
}

.hero-visual {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  z-index: 1;
  pointer-events: none;
}

.floating-card {
  position: absolute;
  background: white;
  border-radius: 16px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  animation: float 6s ease-in-out infinite;
}

.card-1 {
  width: 200px;
  height: 120px;
  top: 20%;
  left: 10%;
  animation-delay: 0s;
}

.card-2 {
  width: 160px;
  height: 160px;
  bottom: 25%;
  right: 15%;
  animation-delay: 2s;
}

.card-3 {
  width: 180px;
  height: 100px;
  top: 60%;
  left: 15%;
  animation-delay: 4s;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-20px) rotate(2deg);
  }
}

@media (max-width: 768px) {
  .hero {
    padding: 100px 16px 60px;
  }

  .floating-card {
    opacity: 0.3;
  }

  .card-1 {
    width: 120px;
    height: 80px;
  }

  .card-2 {
    width: 100px;
    height: 100px;
  }

  .card-3 {
    width: 110px;
    height: 70px;
  }
}
</style>
