<template>
  <header class="app-header">
    <div class="header-inner">
      <!-- LOGO -->
      <router-link to="/" class="logo">
        <!-- Updated Icon -->
        <svg
          xmlns="http://www.w3.org/2000/svg"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
          width="32"
          height="32"
        >
          <path d="M12 2L2 7l10 5 10-5-10-5z" />
          <path d="M2 17l10 5 10-5" />
          <path d="M2 12l10 5 10-5" />
        </svg>
        <span>Student Portal</span>
      </router-link>

      <!-- NAV -->
      <nav class="nav-links">
        <router-link to="/" class="nav-item">Home</router-link>
        <router-link to="/students" class="nav-item">Students</router-link>
        <router-link to="/about" class="nav-item">About</router-link>
        <router-link to="/contact" class="nav-item">Contact</router-link>
      </nav>

      <!-- Mobile Menu Icon -->
      <div class="mobile-menu" @click="toggleMenu">
        <span :class="{ open: menuOpen }"></span>
        <span :class="{ open: menuOpen }"></span>
        <span :class="{ open: menuOpen }"></span>
      </div>
    </div>

    <!-- Mobile Dropdown -->
    <transition name="slide-down">
      <div v-if="menuOpen" class="mobile-nav">
        <router-link @click="menuOpen = false" to="/" class="mobile-item">Home</router-link>
        <router-link @click="menuOpen = false" to="/students" class="mobile-item">Students</router-link>
        <router-link @click="menuOpen = false" to="/about" class="mobile-item">About</router-link>
        <router-link @click="menuOpen = false" to="/contact" class="mobile-item">Contact</router-link>
      </div>
    </transition>
  </header>
</template>

<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)
const toggleMenu = () => {
  menuOpen.value = !menuOpen.value
}
</script>

<style scoped>
/* Header */
.app-header {
  position: sticky;
  top: 0;
  z-index: 100;
  backdrop-filter: blur(12px);
  background: rgba(255, 255, 255, 0.85);
  border-bottom: 1px solid rgba(0,0,0,0.05);
  transition: all 0.3s ease;
  box-shadow: 0 8px 20px rgba(0,0,0,0.05);
}

.header-inner {
  max-width: 1200px;
  margin: 0 auto;
  padding: 16px 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* Logo */
.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 1.3rem;
  font-weight: 700;
  color: #0f1e3a;
  transition: transform 0.25s ease;
}

.logo:hover {
  transform: scale(1.05);
}

.logo svg {
  color: #2f5bea;
}

/* Nav Links */
.nav-links {
  display: flex;
  gap: 32px;
}

.nav-item {
  position: relative;
  color: #5f6f86;
  font-size: 0.95rem;
  font-weight: 500;
  padding: 4px 0;
  transition: color 0.2s ease;
}

.nav-item:hover {
  color: #2f5bea;
}

.nav-item.router-link-active {
  color: #2f5bea;
}

.nav-item.router-link-active::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: -6px;
  width: 100%;
  height: 2px;
  background: #2f5bea;
  border-radius: 2px;
}

/* Mobile Menu */
.mobile-menu {
  display: none;
  flex-direction: column;
  gap: 6px;
  cursor: pointer;
}

.mobile-menu span {
  display: block;
  height: 3px;
  width: 24px;
  background: #0f1e3a;
  border-radius: 3px;
  transition: all 0.3s ease;
}

.mobile-menu span.open:nth-child(1) {
  transform: rotate(45deg) translate(5px, 5px);
}

.mobile-menu span.open:nth-child(2) {
  opacity: 0;
}

.mobile-menu span.open:nth-child(3) {
  transform: rotate(-45deg) translate(6px, -6px);
}

/* Mobile Nav */
.mobile-nav {
  display: flex;
  flex-direction: column;
  background: rgba(255,255,255,0.95);
  backdrop-filter: blur(12px);
  box-shadow: 0 10px 25px rgba(0,0,0,0.08);
}

.mobile-item {
  padding: 16px 24px;
  border-bottom: 1px solid rgba(0,0,0,0.05);
  font-weight: 500;
  color: #0f1e3a;
  transition: background 0.2s ease;
}

.mobile-item:hover {
  background: rgba(47,91,234,0.08);
}

/* Slide Down Animation */
.slide-down-enter-active,
.slide-down-leave-active {
  transition: all 0.3s ease;
}
.slide-down-enter-from,
.slide-down-leave-to {
  transform: translateY(-20px);
  opacity: 0;
}
.slide-down-enter-to,
.slide-down-leave-from {
  transform: translateY(0);
  opacity: 1;
}

/* Responsive */
@media (max-width: 768px) {
  .nav-links {
    display: none;
  }
  .mobile-menu {
    display: flex;
  }
}
</style>
