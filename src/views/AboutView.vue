<template>
  <div class="about-page">
    <!-- HERO -->
    <section class="about-hero">
      <div class="hero-text">
        <h1>About the System</h1>
        <p>
          Learn how our Student Information System helps institutions manage
          academic data efficiently and securely.
        </p>
      </div>
    </section>

    <!-- CONTENT -->
    <section class="about-content">
      <div class="info-card">
        <h2>Our Mission</h2>
        <p>
          The Student Information System is built to simplify the management of
          student data across educational institutions. Our goal is to provide
          a reliable, scalable, and user-friendly platform that supports
          academic operations and decision-making.
        </p>
      </div>

      <div class="info-card">
        <h2>Key Features</h2>
        <ul>
          <li>Centralized student record management</li>
          <li>Advanced search and filtering tools</li>
          <li>Real-time updates and data consistency</li>
          <li>Secure API-based integrations</li>
          <li>Responsive and accessible interface</li>
        </ul>
      </div>

      <div class="info-card">
        <h2>Why Choose This System</h2>
        <p>
          Designed using modern web technologies, the system ensures high
          performance, security, and future scalability. Continuous improvements
          are driven by feedback from real academic workflows.
        </p>
      </div>
    </section>

    <!-- TECH STACK -->
    <section class="tech-section">
      <header>
        <h2>Technology Stack</h2>
        <p>Built with modern, reliable, and scalable tools</p>
      </header>

      <div class="tech-grid">
        <div class="tech-item">Vue.js</div>
        <div class="tech-item">Vite</div>
        <div class="tech-item">REST API</div>
        <div class="tech-item">CSS3</div>
      </div>
    </section>
  </div>
</template>

<script setup>
// No logic required for About page
</script>

<style scoped>
/* Base */
.about-page {
  max-width: 1100px;
  margin: 0 auto;
  padding: 60px 20px;
  background: #f9fafc;
}

/* Hero */
.about-hero {
  background: linear-gradient(135deg, #eef2ff, #f8faff);
  border-radius: 22px;
  padding: 70px 50px;
  margin-bottom: 80px;
}

.hero-text h1 {
  font-size: 2.6rem;
  color: #0f1e3a;
  margin-bottom: 14px;
}

.hero-text p {
  font-size: 1.1rem;
  color: #5f6f86;
  max-width: 620px;
}

/* Content */
.about-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 30px;
  margin-bottom: 100px;
}

.info-card {
  background: white;
  padding: 36px;
  border-radius: 20px;
  box-shadow: 0 14px 35px rgba(0, 0, 0, 0.05);
}

.info-card h2 {
  font-size: 1.4rem;
  color: #0f1e3a;
  margin-bottom: 14px;
}

.info-card p {
  color: #5f6f86;
  line-height: 1.7;
  font-size: 0.95rem;
}

.info-card ul {
  padding-left: 18px;
}

.info-card li {
  margin-bottom: 10px;
  color: #5f6f86;
  font-size: 0.95rem;
}

/* Tech Section */
.tech-section {
  background: #0f1e3a;
  border-radius: 24px;
  padding: 60px 40px;
  text-align: center;
  color: white;
}

.tech-section header h2 {
  font-size: 2rem;
  margin-bottom: 8px;
}

.tech-section header p {
  opacity: 0.85;
  margin-bottom: 40px;
}

.tech-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 20px;
}

.tech-item {
  background: rgba(255, 255, 255, 0.12);
  padding: 16px;
  border-radius: 14px;
  font-weight: 500;
  letter-spacing: 0.3px;
}

/* Responsive */
@media (max-width: 768px) {
  .about-hero {
    padding: 50px 30px;
  }

  .hero-text h1 {
    font-size: 2.1rem;
  }
}
</style>
