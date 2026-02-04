<template>
  <div class="home">
    <!-- HERO -->
    <section class="hero">
      <div class="hero-text">
        <span class="hero-badge">Student Portal</span>
        <h1>Manage Students<br />With Confidence</h1>
        <p>
          A modern student information system designed to organize records,
          track progress, and simplify academic administration.
        </p>

        <router-link to="/students" class="primary-btn">
          Go to Student Directory →
        </router-link>
      </div>

      <div class="hero-visual">
        <div class="stat-card">
          <h3>1,240</h3>
          <span>Active Students</span>
        </div>
        <div class="stat-card">
          <h3>12</h3>
          <span>Departments</span>
        </div>
        <div class="stat-card">
          <h3>98%</h3>
          <span>Data Accuracy</span>
        </div>
        <div class="stat-card">
          <h3>450</h3>
          <span>Graduates</span>
        </div>
      </div>
    </section>

    <!-- FEATURES -->
    <section class="features">
      <div class="feature">
        <div class="feature-icon">📁</div>
        <h3>Centralized Records</h3>
        <p>
          All student data stored securely in one centralized and searchable
          system.
        </p>
      </div>

      <div class="feature">
        <div class="feature-icon">🔍</div>
        <h3>Smart Search</h3>
        <p>
          Instantly locate students using advanced filtering by year, course,
          or status.
        </p>
      </div>

      <div class="feature">
        <div class="feature-icon">📊</div>
        <h3>Analytics Ready</h3>
        <p>
          Prepare your system for insights, reporting, and future academic
          analytics.
        </p>
      </div>

      <div class="feature">
        <div class="feature-icon">🔗</div>
        <h3>API Friendly</h3>
        <p>
          Easily integrate with other platforms using secure RESTful APIs.
        </p>
      </div>
    </section>

    <!-- FEATURED STUDENTS -->
    <section class="students-preview">
      <header>
        <h2>Featured Students</h2>
        <p>Currently enrolled and active students</p>
      </header>

      <div class="students-grid">
        <StudentComponent
          v-for="student in featuredStudents"
          :key="student.id"
          :student="student"
          :student-name="student.name"
          :course="student.course"
          :year="student.year"
          :student-id="student.id"
          :email="student.email"
          :status="student.status"
          @view-details="handleViewDetails"
          @edit-student="handleEditStudent"
        />
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import StudentComponent from '../components/StudentComponent.vue'

const featuredStudents = ref([
  {
    id: '2203295',
    name: 'Fren Sua Yutrago',
    course: 'Computer Science',
    year: 4,
    email: 'yutragofrensua05@gmail.com',
    status: 'Active'
  },
  {
    id: '2203288',
    name: 'John Cedric Blanco',
    course: 'Information Technology',
    year: 4,
    email: 'blancocedric21@gmail.com',
    status: 'Active'
  },
  {
    id: '2203289',
    name: 'Allan Dave Polancos',
    course: 'Software Engineering',
    year: 4,
    email: 'davepolancos21@gmail.com',
    status: 'Active'
  }
])

const handleViewDetails = (student) => {
  alert(`Viewing details for ${student.name}`)
}

const handleEditStudent = (student) => {
  alert(`Editing profile for ${student.name}`)
}
</script>

<style scoped>
/* Base */
.home {
  min-height: 100vh;
  background: linear-gradient(180deg, #e6f0ff, #f0f4ff);
  padding: 60px 20px;
  max-width: 1200px;
  margin: 0 auto;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #0f1e3a;
}

/* HERO */
.hero {
  display: grid;
  grid-template-columns: 1.3fr 1fr;
  gap: 50px;
  align-items: center;
  margin-bottom: 100px;
}

.hero-text h1 {
  font-size: 3rem;
  font-weight: 700;
  line-height: 1.2;
  margin-bottom: 20px;
}

.hero-text p {
  font-size: 1.05rem;
  color: #55637a;
  max-width: 520px;
  margin-bottom: 30px;
}

.hero-badge {
  display: inline-block;
  background: #d6e4ff;
  color: #2f5bea;
  padding: 6px 16px;
  border-radius: 999px;
  font-size: 0.85rem;
  font-weight: 500;
  margin-bottom: 14px;
}

.primary-btn {
  display: inline-block;
  background: #2f5bea;
  color: white;
  padding: 14px 30px;
  border-radius: 18px;
  font-weight: 500;
  transition: all 0.3s ease;
}

.primary-btn:hover {
  transform: translateY(-4px);
  box-shadow: 0 16px 40px rgba(47, 91, 234, 0.3);
}

/* HERO VISUAL / Stats */
.hero-visual {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
}

.stat-card {
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(15px);
  border-radius: 22px;
  padding: 36px 24px;
  text-align: center;
  box-shadow: 0 18px 45px rgba(0,0,0,0.08);
  transition: all 0.3s ease;
}

.stat-card:hover {
  transform: translateY(-6px) scale(1.03);
  box-shadow: 0 28px 60px rgba(0,0,0,0.12);
}

.stat-card h3 {
  font-size: 2.5rem;
  color: #2f5bea;
  margin-bottom: 8px;
}

.stat-card span {
  font-size: 1rem;
  font-weight: 500;
  color: #66748b;
}

/* FEATURES */
.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 30px;
  margin-bottom: 100px;
}

.feature {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  border-radius: 24px;
  padding: 36px 24px;
  text-align: center;
  box-shadow: 0 18px 45px rgba(0,0,0,0.06);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.feature:hover {
  transform: translateY(-6px);
  box-shadow: 0 28px 60px rgba(0,0,0,0.1);
}

.feature-icon {
  font-size: 2.2rem;
  margin-bottom: 14px;
}

.feature h3 {
  font-size: 1.35rem;
  margin-bottom: 12px;
}

.feature p {
  font-size: 0.95rem;
  line-height: 1.6;
  color: #5f6f86;
}

/* FEATURED STUDENTS */
.students-preview header {
  text-align: center;
  margin-bottom: 50px;
}

.students-preview h2 {
  font-size: 2.2rem;
  font-weight: 700;
}

.students-preview p {
  color: #66748b;
  margin-top: 6px;
}

.students-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 28px;
}

/* Responsive */
@media (max-width: 900px) {
  .hero {
    grid-template-columns: 1fr;
  }

  .hero-text {
    text-align: center;
  }

  .hero-text p {
    margin: 0 auto 30px;
  }

  .hero-visual {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 600px) {
  .hero-visual {
    grid-template-columns: 1fr;
  }

  .features {
    grid-template-columns: 1fr;
  }
}
</style>
