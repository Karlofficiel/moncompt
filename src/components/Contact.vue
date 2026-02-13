<script setup lang="ts">
import { ref } from 'vue'

const formData = ref({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const isSubmitting = ref(false)
const submitMessage = ref('')

// Ton numéro WhatsApp (sans +, ni espaces)
const whatsappNumber = '237693747592'

const handleSubmit = async () => {
  isSubmitting.value = true
  submitMessage.value = ''

  const { name, email, subject, message } = formData.value
  const text = `Nom: ${name}\nEmail: ${email}\nSujet: ${subject}\nMessage: ${message}`
  const encodedText = encodeURIComponent(text)

  setTimeout(() => {
    isSubmitting.value = false
    submitMessage.value = 'Merci ! Vous allez être redirigé vers WhatsApp.'

    // Réinitialiser le formulaire
    formData.value = {
      name: '',
      email: '',
      subject: '',
      message: ''
    }

    // Redirection vers WhatsApp
    window.open(`https://wa.me/${whatsappNumber}?text=${encodedText}`, '_blank')
  }, 1000)
}

const contactInfo = ref([
  { icon: '📧', label: 'Email', value: 'evanstsague@gmail.com' },
  { icon: '📞', label: 'Téléphone', value: '+237 693 74 75 92' },
  { icon: '📍', label: 'Adresse', value: 'Douala, Pk 14' }
])
</script>

<template>
  <div class="contact">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Contactez-Nous</h2>
        <p class="section-subtitle">
          Nous sommes là pour répondre à toutes vos questions
        </p>
      </div>

      <div class="contact-content">
        <div class="contact-info">
          <h3 class="info-title">Parlons de Votre Projet</h3>
          <p class="info-description">
            Que vous ayez une question, un projet en tête ou que vous souhaitiez simplement discuter, n'hésitez pas à nous contacter.
          </p>

          <div class="info-items">
            <div
              v-for="(info, index) in contactInfo"
              :key="index"
              class="info-item"
            >
              <div class="info-icon">{{ info.icon }}</div>
              <div>
                <div class="info-label">{{ info.label }}</div>
                <div class="info-value">{{ info.value }}</div>
              </div>
            </div>
          </div>
        </div>

        <form @submit.prevent="handleSubmit" class="contact-form">
          <div class="form-group">
            <label for="name">Nom Complet</label>
            <input
              type="text"
              id="name"
              v-model="formData.name"
              required
              placeholder="Jean Dupont"
            />
          </div>

          <div class="form-group">
            <label for="email">Email</label>
            <input
              type="email"
              id="email"
              v-model="formData.email"
              required
              placeholder="jean.dupont@example.com"
            />
          </div>

          <div class="form-group">
            <label for="subject">Sujet</label>
            <input
              type="text"
              id="subject"
              v-model="formData.subject"
              required
              placeholder="Demande d'information"
            />
          </div>

          <div class="form-group">
            <label for="message">Message</label>
            <textarea
              id="message"
              v-model="formData.message"
              required
              rows="5"
              placeholder="Décrivez votre projet..."
            ></textarea>
          </div>

          <button
            type="submit"
            class="submit-btn"
            :disabled="isSubmitting"
          >
            {{ isSubmitting ? 'Envoi en cours...' : 'Envoyer le Message' }}
          </button>

          <p v-if="submitMessage" class="submit-message">
            {{ submitMessage }}
          </p>
        </form>
      </div>
    </div>
  </div>
</template>

<style scoped>
.contact {
  width: 100%;
  padding: 80px 24px;
  background: var(--bg-light);
}

.container {
  width: 100%;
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

.contact-content {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 64px;
  align-items: start;
}

.contact-info {
  background: white;
  padding: 40px;
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.info-title {
  font-size: 28px;
  font-weight: 600;
  color: var(--text-dark);
  margin-bottom: 16px;
}

.info-description {
  font-size: 16px;
  color: var(--text-light);
  line-height: 1.6;
  margin-bottom: 32px;
}

.info-items {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.info-item {
  display: flex;
  gap: 16px;
  align-items: center;
}

.info-icon {
  font-size: 32px;
  width: 56px;
  height: 56px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--bg-light);
  border-radius: 12px;
}

.info-label {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-light);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.info-value {
  font-size: 16px;
  color: var(--text-dark);
  font-weight: 500;
}

.contact-form {
  background: white;
  padding: 40px;
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.form-group {
  margin-bottom: 24px;
}

.form-group label {
  display: block;
  font-size: 14px;
  font-weight: 600;
  color: var(--text-dark);
  margin-bottom: 8px;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 12px 16px;
  border: 2px solid var(--border);
  border-radius: 8px;
  font-size: 16px;
  font-family: inherit;
  transition: border-color 0.3s ease;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--primary);
}

.form-group textarea {
  resize: vertical;
  min-height: 120px;
}

.submit-btn {
  width: 100%;
  padding: 16px;
  background: var(--primary);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.submit-btn:hover:not(:disabled) {
  background: var(--primary-dark);
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(37, 99, 235, 0.3);
}

.submit-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.submit-message {
  margin-top: 16px;
  padding: 12px;
  background: rgba(16, 185, 129, 0.1);
  color: var(--secondary);
  border-radius: 8px;
  text-align: center;
  font-weight: 500;
}

@media (max-width: 968px) {
  .contact {
    padding: 60px 16px;
  }

  .contact-content {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .contact-info,
  .contact-form {
    padding: 32px 24px;
  }
}
</style>
