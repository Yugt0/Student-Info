<template>
  <div class="student-card" :class="{ expanded: isExpanded }">
    <!-- HEADER -->
    <div class="student-header" @click="toggleExpand">
      <div class="student-main">
        <h3 class="student-name">{{ studentName }}</h3>
        <p class="student-meta">
          {{ course }} • Year {{ year }}
        </p>
      </div>

      <span class="status-pill" :class="status.toLowerCase()">
        {{ status }}
      </span>
    </div>

    <!-- EXPANDED DETAILS -->
    <transition name="expand">
      <div v-if="isExpanded" class="student-details">
        <div class="detail">
          <span>Student ID</span>
          <strong>{{ studentId }}</strong>
        </div>

        <div class="detail">
          <span>Email</span>
          <strong>{{ email }}</strong>
        </div>

        <div class="actions">
          <button class="btn primary" @click="$emit('view-details', student)">
            View Details
          </button>
          <button class="btn secondary" @click="$emit('edit-student', student)">
            Edit
          </button>
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref } from 'vue'

defineProps({
  student: { type: Object, required: true },
  studentName: { type: String, required: true },
  course: { type: String, required: true },
  year: { type: [Number, String], required: true },
  studentId: { type: String, default: 'N/A' },
  email: { type: String, default: 'N/A' },
  status: { type: String, default: 'Active' }
})

defineEmits(['view-details', 'edit-student'])

const isExpanded = ref(false)
const toggleExpand = () => (isExpanded.value = !isExpanded.value)
</script>

<style scoped>
/* Card */
.student-card {
  background: white;
  border-radius: 18px;
  padding: 24px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.06);
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.student-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.08);
}

/* Header */
.student-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.student-name {
  font-size: 1.2rem;
  font-weight: 600;
  color: #0f1e3a;
  margin-bottom: 4px;
}

.student-meta {
  font-size: 0.9rem;
  color: #6b7c93;
}

/* Status */
.status-pill {
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 0.8rem;
  font-weight: 500;
}

.status-pill.active {
  background: #e9f7ef;
  color: #1e7f4d;
}

.status-pill.inactive {
  background: #fdeaea;
  color: #b42318;
}

.status-pill.pending {
  background: #fff6e5;
  color: #b76e00;
}

/* Details */
.student-details {
  margin-top: 22px;
  padding-top: 18px;
  border-top: 1px solid #e6ebf2;
}

.detail {
  display: flex;
  justify-content: space-between;
  margin-bottom: 12px;
  font-size: 0.9rem;
  color: #5f6f86;
}

.detail strong {
  color: #0f1e3a;
}

/* Actions */
.actions {
  display: flex;
  gap: 12px;
  margin-top: 18px;
}

.btn {
  flex: 1;
  padding: 10px 14px;
  border-radius: 10px;
  font-weight: 500;
  transition: background 0.2s ease, transform 0.2s ease;
}

.btn.primary {
  background: #0f1e3a;
  color: white;
}

.btn.secondary {
  background: #eef2ff;
  color: #0f1e3a;
}

.btn:hover {
  transform: translateY(-1px);
}

/* Animation */
.expand-enter-active,
.expand-leave-active {
  transition: all 0.25s ease;
}

.expand-enter-from,
.expand-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}
</style>
