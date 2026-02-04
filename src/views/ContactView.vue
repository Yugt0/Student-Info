<template>
  <div class="contact-page">
    <!-- HERO -->
    <section class="contact-hero">
      <h1>Contact Us</h1>
      <p>
        Have questions or need help? Reach out and we’ll get back to you shortly.
      </p>
    </section>

    <!-- MAIN CONTENT -->
    <section class="contact-content">
      <!-- INFO -->
      <div class="contact-info">
        <div class="info-item">
          <div class="info-icon">📧</div>
          <h3>Email</h3>
          <p>support@studentinfo.edu</p>
        </div>

        <div class="info-item">
          <div class="info-icon">📞</div>
          <h3>Phone</h3>
          <p>+1 (555) 123-4567</p>
        </div>

        <div class="info-item">
          <div class="info-icon">🏢</div>
          <h3>Address</h3>
          <p>
            123 Education Lane<br />
            Tech City, TC 12345
          </p>
        </div>

        <div class="info-item">
          <div class="info-icon">⏰</div>
          <h3>Business Hours</h3>
          <p>
            Mon–Fri: 9:00 AM – 6:00 PM<br />
            Sat: 10:00 AM – 4:00 PM
          </p>
        </div>
      </div>

      <!-- FORM -->
      <div class="contact-form-card">
        <h2>Send a Message</h2>

        <form @submit.prevent="handleSubmit">
          <input
            v-model="formData.name"
            type="text"
            placeholder="Your Name"
            required
          />

          <input
            v-model="formData.email"
            type="email"
            placeholder="Email Address"
            required
          />

          <input
            v-model="formData.subject"
            type="text"
            placeholder="Subject"
            required
          />

          <textarea
            v-model="formData.message"
            placeholder="Write your message..."
            rows="5"
            required
          ></textarea>

          <button type="submit">Send Message</button>
        </form>
      </div>
    </section>

    <!-- FAQ -->
    <section class="faq-section">
      <h2>Frequently Asked Questions</h2>

      <div class="faq-item" v-for="(faq, index) in faqs" :key="index">
        <div class="faq-question" @click="toggleFaq(index)">
          <span>{{ faq.question }}</span>
          <span class="chevron" :class="{ open: faqOpen === index }">⌄</span>
        </div>

        <transition name="faq-toggle">
          <div v-if="faqOpen === index" class="faq-answer">
            {{ faq.answer }}
          </div>
        </transition>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const formData = ref({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const faqOpen = ref(null)

const faqs = [
  {
    question: 'How do I add a new student?',
    answer:
      'Go to the Students page and click "Add Student". Fill in the details and save.'
  },
  {
    question: 'Can I export student data?',
    answer:
      'Yes, you can export student data as CSV or PDF from the Students page.'
  },
  {
    question: 'How do I reset my password?',
    answer:
      'Click "Forgot Password" on the login screen and follow the instructions.'
  },
  {
    question: 'Is my data secure?',
    answer:
      'Yes. We use secure APIs, encryption, and regular backups.'
  }
]

const toggleFaq = (index) => {
  faqOpen.value = faqOpen.value === index ? null : index
}

const handleSubmit = () => {
  alert(`Thanks ${formData.value.name}, your message has been sent!`)
  formData.value = { name: '', email: '', subject: '', message: '' }
}
</script>

<style scoped>
/* Page */
.contact-page {
  max-width: 1200px;
  margin: 0 auto;
  padding: 60px 20px;
  background: linear-gradient(180deg, #e6f0ff, #f9fafc);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #0f1e3a;
}

/* Hero */
.contact-hero {
  text-align: center;
  margin-bottom: 80px;
}

.contact-hero h1 {
  font-size: 2.8rem;
  font-weight: 700;
  margin-bottom: 10px;
}

.contact-hero p {
  font-size: 1.15rem;
  color: #55637a;
}

/* Content Grid */
.contact-content {
  display: grid;
  grid-template-columns: 1fr 1.3fr;
  gap: 40px;
  margin-bottom: 100px;
}

@media (max-width: 900px) {
  .contact-content {
    grid-template-columns: 1fr;
  }
}

/* Info Cards */
.contact-info {
  display: grid;
  gap: 24px;
}

.info-item {
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(15px);
  border-radius: 22px;
  padding: 28px 24px;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  box-shadow: 0 16px 40px rgba(0,0,0,0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.info-item:hover {
  transform: translateY(-4px);
  box-shadow: 0 25px 60px rgba(0,0,0,0.12);
}

.info-icon {
  font-size: 2rem;
  margin-bottom: 12px;
  color: #2f5bea;
}

.info-item h3 {
  font-size: 1.1rem;
  margin-bottom: 6px;
  font-weight: 600;
}

.info-item p {
  font-size: 0.95rem;
  color: #5f6f86;
  line-height: 1.6;
}

/* Form */
.contact-form-card {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  border-radius: 24px;
  padding: 36px 28px;
  box-shadow: 0 18px 50px rgba(0,0,0,0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.contact-form-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 28px 70px rgba(0,0,0,0.12);
}

.contact-form-card h2 {
  margin-bottom: 24px;
  font-size: 1.7rem;
  font-weight: 700;
}

.contact-form-card form {
  display: grid;
  gap: 16px;
}

.contact-form-card input,
.contact-form-card textarea {
  padding: 14px 16px;
  border-radius: 12px;
  border: 1px solid #d0d7e2;
  font-size: 0.95rem;
  transition: all 0.2s ease;
}

.contact-form-card input:focus,
.contact-form-card textarea:focus {
  outline: none;
  border-color: #2f5bea;
  box-shadow: 0 0 8px rgba(47,91,234,0.3);
}

.contact-form-card button {
  margin-top: 10px;
  padding: 14px;
  border-radius: 14px;
  background: #2f5bea;
  color: white;
  font-weight: 600;
  font-size: 1rem;
  transition: all 0.25s ease;
}

.contact-form-card button:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 30px rgba(47,91,234,0.3);
}

/* FAQ */
.faq-section {
  max-width: 900px;
  margin: 0 auto;
}

.faq-section h2 {
  text-align: center;
  margin-bottom: 40px;
  font-size: 2rem;
  font-weight: 700;
}

.faq-item {
  background: rgba(255,255,255,0.85);
  backdrop-filter: blur(12px);
  border-radius: 18px;
  margin-bottom: 16px;
  box-shadow: 0 12px 35px rgba(0,0,0,0.07);
  overflow: hidden;
  transition: all 0.3s ease;
}

.faq-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 22px 50px rgba(0,0,0,0.1);
}

.faq-question {
  padding: 18px 24px;
  display: flex;
  justify-content: space-between;
  cursor: pointer;
  font-weight: 600;
  font-size: 1rem;
  color: #0f1e3a;
}

.chevron {
  transition: transform 0.3s ease;
  font-size: 1.1rem;
}

.chevron.open {
  transform: rotate(180deg);
}

.faq-answer {
  padding: 0 24px 18px;
  font-size: 0.95rem;
  color: #5f6f86;
  line-height: 1.6;
}

.faq-toggle-enter-active,
.faq-toggle-leave-active {
  transition: all 0.3s ease;
}
.faq-toggle-enter-from,
.faq-toggle-leave-to {
  max-height: 0;
  opacity: 0;
  padding: 0 24px;
}
.faq-toggle-enter-to,
.faq-toggle-leave-from {
  max-height: 200px;
  opacity: 1;
}
</style>
