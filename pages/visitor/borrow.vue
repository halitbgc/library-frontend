<template>
    <div class="container py-5">
        <button class="btn btn-link text-decoration-none mb-3" @click="goBack">
            ← Geri Dön
        </button>
      <h3 class="mb-4">Kitap Ödünç Al</h3>
        
      <!-- Mesaj -->
      <div v-if="message" :class="['alert', success ? 'alert-success' : 'alert-danger']">
        {{ message }}
      </div>
  
      <!-- Form -->
      <form @submit.prevent="submitBorrow">
        <!-- Kitap Seçimi -->
        <div class="mb-3">
          <label class="form-label">Kitap Seç</label>
          <select v-model="selectedBookId" class="form-select" required>
            <option disabled value="">Lütfen bir kitap seçin</option>
            <option v-for="book in books" :key="book.id" :value="book.id">
              {{ book.name }} — {{ book.author?.name || 'Yazar Yok' }}
            </option>
          </select>
        </div>
  
        <!-- Due Date -->
        <div class="mb-3">
          <label class="form-label">Teslim Tarihi (14 gün içinde)</label>
          <input
            type="date"
            v-model="dueDate"
            class="form-control"
            :min="today"
            :max="maxDueDate"
            required
          />
          <small class="text-muted">En fazla {{ maxDueDateReadable }} tarihine kadar seçilebilir.</small>
        </div>
  
        <button class="btn btn-success" :disabled="pending">Ödünç Al</button>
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
    return date.toLocaleDateString('tr-TR')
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
  
  // Kitapları getir
  const { data, pending, error } = await useFetch('http://localhost:8080/api/books', {
    headers: token ? { Authorization: `Bearer ${token}` } : {},
    server: false,
    onResponseError({ response }) {
      if (response?.status === 401) router.push('/login')
      else message.value = response?._data?.message || 'Kitaplar yüklenemedi.'
    }
  })
  
  const books = computed(() => Array.isArray(data.value) ? data.value : [])
  
  // Ödünç gönderme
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
      message.value = error.value?.data?.message || 'İşlem başarısız.'
    } else {
      success.value = true
      message.value = 'Ödünç isteği başarıyla gönderildi.'
      selectedBookId.value = ''
      dueDate.value = ''
    }
  }
  const goBack = () => {
  router.back()
}

  </script>
  