<template>
    <div class="container py-5">
              <!-- Geri Butonu -->
        <NuxtLink to="/visitor/books" class="btn btn-outline-primary mb-3">
        ← Kitaplara Git
      </NuxtLink>
      <h3 class="mb-4 text-center fw-bold">Ödünç Alınan Kitaplarım</h3>
      <hr class="mb-5">
  
      <div v-if="pending" class="d-flex justify-content-center align-items-center" style="min-height: 200px;">
        <div class="spinner-border text-primary" role="status">
          <span class="visually-hidden">Yükleniyor...</span>
        </div>
        <span class="ms-3 text-muted">Veriler yükleniyor, lütfen bekleyin...</span>
      </div>
  
      <div v-else-if="errorMsg" class="alert alert-danger shadow-sm text-center" role="alert">
        <i class="bi bi-exclamation-circle-fill me-2"></i>
        <strong>Hata!</strong> {{ errorMsg }}
      </div>
  
      <div v-else-if="loans.length === 0" class="alert alert-info shadow-sm text-center" role="alert">
        <i class="bi bi-info-circle-fill me-2"></i>
        Henüz ödünç alma isteğiniz bulunmamaktadır.
      </div>
  
      <div v-else class="card shadow-sm border-0">
        <div class="card-body p-0">
          <div class="table-responsive">
            <table class="table table-hover align-middle mb-0">
              <thead class="table-light">
                <tr>
                  <th scope="col">#</th>
                  <th scope="col">Book Name</th>
                  <th scope="col">Status</th>
                  <th scope="col">İstek Tarihi</th>
                  <th scope="col">Teslim Tarihi</th>
                  <th scope="col">Alınma Tarihi</th>
                  <th scope="col">İade Tarihi</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="loan in loans" :key="loan.id">
                  <th scope="row">{{ loan.id }}</th>
                  <td>{{ loan.book_name }}</td>
                  <td>
                    <span
                      class="badge rounded-pill text-white"
                      :class="{
                        'bg-warning': loan.status === 'pending',
                        'bg-success': loan.status === 'approved',
                        'bg-secondary': loan.status === 'returned',
                        'bg-danger': loan.status === 'rejected'
                      }"
                    >
                      {{ getStatusText(loan.status) }}
                    </span>
                  </td>
                  <td>{{ formatDate(loan.created_at) }}</td>
                  <td>{{ formatDate(loan.due_date) }}</td>
                  <td>{{ formatDate(loan.borrowed_at) || '—' }}</td>
                  <td>{{ formatDate(loan.returned_at) || '—' }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref } from 'vue'
  import { useRouter } from 'vue-router'
  
  const router = useRouter()
  const errorMsg = ref('')
  const loans = ref([])
  const pending = ref(true) // Yüklenme durumunu takip etmek için eklendi
  
  const token = process.client ? localStorage.getItem('access_token') : null
  
  // GET isteği ile loans verisi çek
  const { data, error } = await useFetch('http://localhost:8080/api/myLoans', {
    headers: token ? { Authorization: `Bearer ${token}` } : {},
    server: false,
    onResponse({ response }) {
      if (response._data) {
        // API yanıtı başarılıysa
        loans.value = response._data
      }
    },
    onResponseError({ response }) {
      if (response?.status === 401) {
        router.push('/login')
      } else {
        errorMsg.value = response?._data?.message || 'Veriler alınırken bir hata oluştu.'
      }
    }
  })
  
  // `data` değişkenini doğrudan izleyerek yüklemeyi yönetme
  if (data.value) {
      loans.value = data.value
  }
  pending.value = false;
  
  
  // Durum metinlerini daha okunaklı hale getiren fonksiyon
  function getStatusText(status) {
    switch (status) {
      case 'pending':
        return 'Beklemede'
      case 'approved':
        return 'Onaylandı'
      case 'returned':
        return 'İade Edildi'
      case 'rejected':
        return 'Reddedildi'
      default:
        return 'Bilinmiyor'
    }
  }
  
  // Basit tarih formatlayıcı
  function formatDate(dateStr) {
    if (!dateStr) return '—'
    const d = new Date(dateStr)
    return d.toLocaleDateString('tr-TR')
  }
  </script>
  
  <style scoped>
  @import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
  .card-body .table {
    border-radius: 0.5rem;
    overflow: hidden;
  }
  </style>