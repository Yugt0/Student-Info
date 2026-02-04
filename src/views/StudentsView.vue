<template>
  <div class="students-page">
    <!-- HEADER -->
    <section class="page-header">
      <h1>Student Directory</h1>
      <p>Browse, search, and manage all registered students.</p>
    </section>

    <!-- CONTROLS -->
    <section class="controls">
      <input
        v-model="searchQuery"
        type="text"
        placeholder="Search by name, course, or email"
        class="search-input"
      />

      <div class="filters">
        <select v-model="selectedYear">
          <option value="">All Years</option>
          <option value="1">Year 1</option>
          <option value="2">Year 2</option>
          <option value="3">Year 3</option>
          <option value="4">Year 4</option>
        </select>

        <button @click="fetchStudents" :disabled="isLoading">
          Refresh
        </button>
      </div>
    </section>

    <!-- STATES -->
    <div v-if="isLoading" class="state-box loading">
      <div class="spinner"></div>
      <p>Loading students…</p>
    </div>

    <div v-else-if="error" class="state-box error">
      <p>{{ error }}</p>
      <button @click="fetchStudents">Try Again</button>
    </div>

    <div v-else-if="filteredStudents.length === 0" class="state-box empty">
      <p>No students found.</p>
    </div>

    <!-- STUDENTS GRID -->
    <section v-else class="students-grid">
      <div
        v-for="student in filteredStudents"
        :key="student.id"
        class="student-card"
      >
        <img :src="student.avatar" alt="Avatar" class="avatar" />
        <div class="student-details">
          <h3>{{ student.name }}</h3>
          <p class="course">{{ student.course }}</p>
          <p class="year-badge">Year {{ student.year }}</p>
          <p class="status" :class="student.status.toLowerCase()">{{ student.status }}</p>
        </div>
        <div class="student-actions">
          <button @click="openViewModal(student)">View</button>
          <button class="edit-btn" @click="openEditModal(student)">Edit</button>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer
      v-if="!isLoading && !error && students.length"
      class="stats-footer"
    >
      Showing {{ filteredStudents.length }} of {{ students.length }} students
    </footer>

    <!-- VIEW DETAILS MODAL -->
    <teleport to="body">
      <div v-if="showViewModal" class="modal-overlay" @click.self="closeViewModal">
        <div class="modal-content view-modal">
          <header>
            <h2>Student Details</h2>
            <button class="close-btn" @click="closeViewModal">&times;</button>
          </header>
          <div class="modal-body">
            <img :src="selectedStudent.avatar" alt="Avatar" class="modal-avatar"/>
            <div class="info-grid">
              <div><strong>ID:</strong> {{ selectedStudent.id }}</div>
              <div><strong>Name:</strong> {{ selectedStudent.name }}</div>
              <div><strong>Email:</strong> <a :href="'mailto:' + selectedStudent.email">{{ selectedStudent.email }}</a></div>
              <div><strong>Phone:</strong> <a :href="'tel:' + selectedStudent.phone">{{ selectedStudent.phone }}</a></div>
              <div><strong>Website:</strong> <a :href="'https://' + selectedStudent.website" target="_blank">{{ selectedStudent.website }}</a></div>
              <div><strong>Company:</strong> {{ selectedStudent.company }}</div>
              <div><strong>Course:</strong> {{ selectedStudent.course }}</div>
              <div><strong>Year:</strong> {{ selectedStudent.year }}</div>
              <div><strong>Status:</strong> <span :class="selectedStudent.status.toLowerCase()">{{ selectedStudent.status }}</span></div>
            </div>
          </div>
        </div>
      </div>
    </teleport>

    <!-- EDIT MODAL -->
    <teleport to="body">
      <div v-if="showEditModal" class="modal-overlay" @click.self="closeEditModal">
        <div class="modal-content edit-modal">
          <header>
            <h2>Edit Student</h2>
            <button class="close-btn" @click="closeEditModal">&times;</button>
          </header>
          <div class="modal-body">
            <div class="edit-grid">
              <label>Name: <input v-model="selectedStudent.name" /></label>
              <label>Email: <input v-model="selectedStudent.email" /></label>
              <label>Phone: <input v-model="selectedStudent.phone" /></label>
              <label>Website: <input v-model="selectedStudent.website" /></label>
              <label>Company: <input v-model="selectedStudent.company" /></label>
              <label>Course: <input v-model="selectedStudent.course" /></label>
              <label>Year:
                <select v-model="selectedStudent.year">
                  <option value="1">Year 1</option>
                  <option value="2">Year 2</option>
                  <option value="3">Year 3</option>
                  <option value="4">Year 4</option>
                </select>
              </label>
              <label>Status:
                <select v-model="selectedStudent.status">
                  <option>Active</option>
                  <option>Pending</option>
                  <option>Inactive</option>
                </select>
              </label>
            </div>
          </div>
          <footer class="modal-footer">
            <button class="save-btn" @click="saveStudent">Save Changes</button>
            <button class="cancel-btn" @click="closeEditModal">Cancel</button>
          </footer>
        </div>
      </div>
    </teleport>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const students = ref([])
const isLoading = ref(false)
const error = ref(null)
const searchQuery = ref('')
const selectedYear = ref('')

// Modals
const showViewModal = ref(false)
const showEditModal = ref(false)
const selectedStudent = ref({})

// FILTERED STUDENTS
const filteredStudents = computed(() => {
  let result = students.value
  if (searchQuery.value) {
    const q = searchQuery.value.toLowerCase()
    result = result.filter(
      s =>
        s.name.toLowerCase().includes(q) ||
        s.course.toLowerCase().includes(q) ||
        s.email.toLowerCase().includes(q)
    )
  }
  if (selectedYear.value) {
    result = result.filter(s => s.year.toString() === selectedYear.value)
  }
  return result
})

// RANDOM STUDENT NAMES
const studentNames = [
  'Fren Sua Yutrago', 'John Cedric Blanco', 'Allan Dave Polancos', 'Mathew Saymo',
  'Nerisa Endozo', 'Felix Brown', 'Grace Wilson', 'Henry Davis',
  'Isabella Taylor', 'Jack Thompson', 'Katherine White', 'Liam Harris',
  'Mia Clark', 'Noah Lewis', 'Olivia Walker', 'Patrick Young',
  'Quinn Hall', 'Ruby Allen', 'Samuel King', 'Tara Scott'
]

// FETCH STUDENTS
const fetchStudents = async () => {
  isLoading.value = true
  error.value = null
  try {
    const res = await fetch('https://jsonplaceholder.typicode.com/users')
    if (!res.ok) throw new Error('Failed to load students')
    const data = await res.json()
    students.value = data.map((user, index) => ({
      id: user.id.toString().padStart(4, '0'),
      name: studentNames[index % studentNames.length], // <- Assign custom name
      email: user.email,
      phone: user.phone,
      website: user.website,
      company: user.company.name,
      year: Math.floor(Math.random() * 4) + 1,
      course: getRandomCourse(),
      status: getRandomStatus(),
      avatar: getRandomAvatar()
    }))
  } catch (err) {
    error.value = err.message
  } finally {
    isLoading.value = false
  }
}

// RANDOM DATA
const getRandomCourse = () => {
  const courses = [
    'Computer Science', 'Information Technology', 'Software Engineering',
    'Data Science', 'Cyber Security', 'Web Development', 'Mobile Computing'
  ]
  return courses[Math.floor(Math.random() * courses.length)]
}
const getRandomStatus = () => {
  const statuses = ['Active', 'Active', 'Pending', 'Inactive']
  return statuses[Math.floor(Math.random() * statuses.length)]
}
const getRandomAvatar = () => {
  const id = Math.floor(Math.random() * 70) + 1
  return `https://i.pravatar.cc/150?img=${id}`
}

// MODAL HANDLERS
const openViewModal = student => {
  selectedStudent.value = { ...student }
  showViewModal.value = true
}
const closeViewModal = () => showViewModal.value = false

const openEditModal = student => {
  selectedStudent.value = { ...student }
  showEditModal.value = true
}
const closeEditModal = () => showEditModal.value = false

const saveStudent = () => {
  const index = students.value.findIndex(s => s.id === selectedStudent.value.id)
  if (index !== -1) students.value[index] = { ...selectedStudent.value }
  closeEditModal()
}

onMounted(fetchStudents)
</script>

<style scoped>
.students-page {
  max-width: 1200px;
  margin: 0 auto;
  padding: 60px 20px;
  background: #f4f6f8;
  min-height: 100vh;
  font-family: 'Inter', sans-serif;
  color: #333;
}

/* HEADER */
.page-header { text-align: center; margin-bottom: 40px; }
.page-header h1 { font-size: 2.5rem; color: #0f1e3a; margin-bottom: 6px; font-weight: 700; }
.page-header p { color: #5f6f86; font-size: 1.1rem; }

/* CONTROLS */
.controls { display: flex; flex-wrap: wrap; gap: 16px; justify-content: space-between; margin-bottom: 40px; }
.search-input { flex: 1; min-width: 260px; padding: 14px 20px; border-radius: 12px; border: 1px solid #d0d7e2; font-size: 1rem; outline: none; transition: all 0.3s ease; }
.search-input:focus { border-color: #0f1e3a; box-shadow: 0 2px 8px rgba(15,30,58,0.15); }

.filters { display: flex; gap: 12px; }
select, button { padding: 12px 20px; border-radius: 12px; border: 1px solid #d0d7e2; font-weight: 500; font-size: 0.95rem; transition: all 0.25s ease; cursor: pointer; }
select:focus { outline: none; border-color: #0f1e3a; box-shadow: 0 2px 8px rgba(15,30,58,0.1); }
button { background: #0f1e3a; color: white; border: none; }
button:disabled { opacity: 0.6; cursor: not-allowed; }

/* STUDENTS GRID */
.students-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; }

.student-card {
  background: white; border-radius: 16px; padding: 20px; box-shadow: 0 4px 20px rgba(0,0,0,0.05);
  display: flex; flex-direction: column; align-items: center; text-align: center; transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.student-card:hover { transform: translateY(-3px); box-shadow: 0 8px 24px rgba(0,0,0,0.1); }

.student-card .avatar { width: 80px; height: 80px; border-radius: 50%; margin-bottom: 12px; }
.student-details h3 { margin: 0 0 6px 0; font-size: 1.2rem; color: #0f1e3a; }
.student-details .course { font-size: 0.95rem; color: #5f6f86; margin-bottom: 6px; }
.year-badge { background: #eef2f7; color: #0f1e3a; padding: 4px 10px; border-radius: 12px; font-size: 0.85rem; display: inline-block; margin-bottom: 6px; }
.status.active { color: #0f9d58; font-weight: 600; }
.status.pending { color: #f9a825; font-weight: 600; }
.status.inactive { color: #c62828; font-weight: 600; }

.student-actions { display: flex; gap: 10px; margin-top: 12px; }
.student-actions button { flex: 1; padding: 8px 12px; border-radius: 12px; border: none; font-weight: 500; cursor: pointer; }
.student-actions button:hover { opacity: 0.9; }
.student-actions .edit-btn { background: #0f9d58; color: white; }

/* FOOTER */
.stats-footer { margin-top: 40px; text-align: center; color: #5f6f86; font-size: 1rem; }

/* MODALS */
.modal-overlay {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background: rgba(0,0,0,0.6); display: flex; justify-content: center; align-items: center;
  z-index: 9999; padding: 20px;
}
.modal-content {
  background: white; border-radius: 16px; width: 500px; max-width: 100%; max-height: 90vh; overflow-y: auto;
  box-shadow: 0 10px 40px rgba(0,0,0,0.25); position: relative;
  display: flex; flex-direction: column;
}
.modal-content header { display: flex; justify-content: space-between; align-items: center; padding: 20px 25px; border-bottom: 1px solid #e0e0e0; }
.modal-content header h2 { margin: 0; font-size: 1.5rem; color: #0f1e3a; }
.modal-content .close-btn { background: transparent; font-size: 1.5rem; line-height: 1; border: none; cursor: pointer; color: #5f6f86; }

.modal-body { padding: 20px 25px; display: flex; flex-direction: column; gap: 15px; }
.modal-avatar { width: 100px; height: 100px; border-radius: 50%; align-self: center; margin-bottom: 15px; }

.info-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; font-size: 0.95rem; }
.info-grid a { color: #0f1e3a; text-decoration: underline; }

.edit-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; }
.edit-grid label { display: flex; flex-direction: column; font-size: 0.95rem; color: #0f1e3a; }
.edit-grid input, .edit-grid select { padding: 8px 10px; border-radius: 10px; border: 1px solid #d0d7e2; }

.modal-footer { display: flex; justify-content: flex-end; gap: 10px; padding: 15px 25px; border-top: 1px solid #e0e0e0; }
.save-btn { background: #0f9d58; color: white; border: none; padding: 8px 16px; border-radius: 12px; cursor: pointer; }
.cancel-btn { background: #c62828; color: white; border: none; padding: 8px 16px; border-radius: 12px; cursor: pointer; }
.save-btn:hover, .cancel-btn:hover { opacity: 0.9; }

</style>
