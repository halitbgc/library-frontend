<template>
  <div class="container py-5">
      <button class="btn btn-link text-decoration-none mb-3" @click="goBack">
          ← Go Back
      </button>
    <h3 class="mb-4">Borrow a Book</h3>
      
    <!-- Message -->
    <div v-if="message" :class="['alert', success ? 'alert-success' : 'alert-danger']">
      {{ message }}
    </div>

    <!-- Form -->
    <form @submit.prevent="submitBorrow">
      <!-- Book Selection -->
      <div class="mb-3">
        <label class="form-label">Select Book</label>
        <select v-model="selectedBookId" class="form-select" required>
          <option disabled value="">Please select a book</option>
          <option v-for="book in books" :key="book.id" :value="book.id">
            {{ book.name }} — {{ book.author?.name || 'No Author' }}
          </option>
        </select>
      </div>

      <!-- Due Date -->
      <div class="mb-3">
        <label class="form-label">Due Date (within 14 days)</label>
        <input
          type="date"
          v-model="dueDate"
          class="form-control"
          :min="today"
          :max="maxDueDate"
          required
        />
        <small class="text-muted">Can be selected up to {{ maxDueDateReadable }}.</small>
      </div>

      <button class="btn btn-success" :disabled="pending">Borrow</button>
    </form>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'

// Format date to YYYY-MM-DD
function formatDate(date) {
  return date.toISOString().split('T')[0]
}

// Format to DD.MM.YYYY for user-friendly display
function formatReadable(date) {
  return date.toLocaleDateString('en-US')
}

const todayDate = new Date()
const maxDate = new Date()
maxDate.setDate(todayDate.getDate() + 14)

const today = formatDate(todayDate)
const maxDueDate = formatDate(maxDate)
const maxDueDateReadable = formatReadable(maxDate)

const router = useRouter()
const token = process.client ? localStorage.getItem('access_token') : null

const selectedBookId = ref('')
const dueDate = ref('')
const message = ref('')
const success = ref(false)

// Fetch books
const { data, pending, error } = await useFetch('http://localhost:8080/api/books', {
  headers: token ? { Authorization: `Bearer ${token}` } : {},
  server: false,
  onResponseError({ response }) {
    if (response?.status === 401) router.push('/login')
    else message.value = response?._data?.message || 'Failed to load books.'
  }
})

const books = computed(() => Array.isArray(data.value) ? data.value : [])

// Submit loan request
const submitBorrow = async () => {
  if (!selectedBookId.value || !dueDate.value) return

  const { data, error } = await useFetch('http://localhost:8080/api/loans', {
    method: 'POST',
    body: {
      book_id: selectedBookId.value,
      due_date: dueDate.value
    },
    headers: token ? { Authorization: `Bearer ${token}` } : {},
    server: false
  })

  if (error.value) {
    success.value = false
    message.value = error.value?.data?.message || 'Operation failed.'
  } else {
    success.value = true
    message.value = 'Loan request sent successfully.'
    selectedBookId.value = ''
    dueDate.value = ''
  }
}
const goBack = () => {
router.back()
}
</script>
