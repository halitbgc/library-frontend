<template>
  <div class="container my-5">
    <div v-if="pending" class="d-flex justify-content-center align-items-center" style="min-height: 300px;">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Loading...</span>
      </div>
      <p class="ms-3 text-muted">Loading book...</p>
    </div>

    <div v-else-if="errorMsg" class="alert alert-danger shadow-sm" role="alert">
      <strong>Error!</strong> {{ errorMsg }}
    </div>

    <div v-else-if="book" class="card shadow-lg border-0 rounded-3">
      <div class="card-body p-4 p-md-5">
        <h2 class="card-title fw-bold mb-3 text-primary">{{ book.name }}</h2>
        <hr class="my-4">
        
        <div class="d-flex flex-column gap-3">
          <div class="d-flex align-items-center">
            <i class="bi bi-person-circle fs-5 text-secondary me-3"></i>
            <div>
              <p class="mb-0 text fw-bold">Author:</p>
              <p class="lead mb-0">{{ book.author }}</p>
            </div>
          </div>
          <div class="d-flex align-items-center">
            <i class="bi bi-bookmark fs-5 text-secondary me-3"></i>
            <div>
              <p class="mb-0 text fw-bold">Genre:</p>
              <p class="lead mb-0">{{ book.genre }}</p>
            </div>
          </div>
          
          <div class="d-flex align-items-center">
            <i class="bi bi-calendar-event fs-5 text-secondary me-3"></i>
            <div>
              <p class="mb-0 text fw-bold">Published Year:</p>
              <p class="lead mb-0">{{ new Date(book.published_year).toLocaleDateString() }}</p>
            </div>
          </div>
        </div>

        <div class="mt-4">
          <h5 class="fw-bold text-dark">Description:</h5>
          <p class="card-text text-muted">{{ book.description }}</p>
        </div>

        <div class="mt-5 d-flex gap-3 align-items-center">
          <button @click="borrowBook(book.id)" class="btn btn-primary" :disabled="borrowing">
            <span v-if="borrowing" class="spinner-border spinner-border-sm me-2" role="status" aria-hidden="true"></span>
            {{ borrowing ? 'İstek Gönderiliyor...' : 'Bu Kitabı Ödünç Al' }}
          </button>
          <button @click="router.back()" class="btn btn-outline-primary">Back</button>
        </div>

        <div v-if="borrowMessage" class="mt-3 alert" :class="{'alert-success': borrowSuccess, 'alert-danger': !borrowSuccess}">
          {{ borrowMessage }}
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()
const book = ref(null)
const errorMsg = ref('')
const pending = ref(true)
const borrowing = ref(false)
const borrowMessage = ref('')
const borrowSuccess = ref(false)

const fetchBookDetails = async () => {
  pending.value = true
  try {
    const token = localStorage.getItem('access_token')
    const headers = token ? { Authorization: `Bearer ${token}` } : {}

    const res = await $fetch(`http://localhost:8080/api/books/${route.params.id}`, { headers })
    book.value = res
  } catch (err) {
    if (err.response?.status === 401) {
      router.push('/login')
    } else {
      errorMsg.value = err.response?._data?.message || 'An error occurred while fetching book details.'
    }
  } finally {
    pending.value = false
  }
}

onMounted(() => {
  fetchBookDetails()
})

// Son teslim tarihini hesaplayan fonksiyon
const calculateDueDate = () => {
  const today = new Date();
  const dueDate = new Date(today.getTime() + (14 * 24 * 60 * 60 * 1000)); // 14 gün ekle
  
  const year = dueDate.getFullYear();
  const month = String(dueDate.getMonth() + 1).padStart(2, '0');
  const day = String(dueDate.getDate()).padStart(2, '0');
  
  return `${year}-${month}-${day}`;
};

const borrowBook = async (bookId) => {
  borrowing.value = true;
  borrowMessage.value = '';
  
  const dueDate = calculateDueDate();

  if (!confirm(`Bu kitabı ödünç almak istediğinize emin misiniz? Son teslim tarihi: ${new Date(dueDate).toLocaleDateString()}.`)) {
    borrowing.value = false;
    return;
  }

  try {
    const token = localStorage.getItem('access_token');
    const headers = { Authorization: `Bearer ${token}` };

    await $fetch('http://localhost:8080/api/loans', {
      method: 'POST',
      headers: headers,
      body: {
        book_id: bookId,
        due_date: dueDate
      }
    });

    borrowSuccess.value = true;
    borrowMessage.value = 'Ödünç alma isteğiniz başarıyla gönderildi. Yönlendiriliyorsunuz...';
    setTimeout(() => {
      router.push('/visitor/loans');
    }, 1500);

  } catch (err) {
    borrowSuccess.value = false;
    borrowMessage.value = err.response?._data?.message || 'İstek gönderilirken bir hata oluştu.';
  } finally {
    borrowing.value = false;
  }
};
</script>

<style scoped>
@import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
</style>