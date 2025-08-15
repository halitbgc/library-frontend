<template>
    <div>
      <header class="d-flex align-items-center justify-content-between pb-3 mb-4 border-bottom">
        <div>
          <h2 class="h4 mb-0 fw-bold">Kitap Teslim Etme</h2>
          <small class="text-muted">Onaylanmış ödünç alma isteklerini yönetin ve kitapları teslim edin.</small>
        </div>
        <button class="btn btn-outline-secondary" @click="refresh">
          <i class="bi bi-arrow-clockwise me-1"></i> Yenile
        </button>
      </header>
  
      <div v-if="pending" class="d-flex justify-content-center align-items-center py-5">
        <div class="spinner-border text-primary" role="status">
          <span class="visually-hidden">Yükleniyor...</span>
        </div>
        <p class="ms-3 text-muted">Onaylanmış istekler yükleniyor, lütfen bekleyin...</p>
      </div>
  
      <div v-else-if="errorMsg" class="alert alert-danger text-center shadow-sm" role="alert">
        <strong>Hata!</strong> {{ errorMsg }}
      </div>
  
      <div v-else-if="approvedLoans.length === 0" class="alert alert-info text-center shadow-sm" role="alert">
        Teslim edilecek onaylanmış bir kitap bulunmamaktadır.
      </div>
  
      <div v-else class="card shadow-sm border-0">
        <div class="card-body p-0">
          <div class="table-responsive">
            <table class="table table-hover align-middle mb-0">
              <thead class="table-light">
                <tr>
                  <th scope="col" style="width: 5%">ID</th>
                  <th scope="col" style="width: 30%">Kitap Adı</th>
                  <th scope="col" style="width: 25%">Kullanıcı Adı</th>
                  <th scope="col" style="width: 20%">Onay Tarihi</th>
                  <th scope="col" style="width: 20%">Aksiyonlar</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="loan in approvedLoans" :key="loan.id">
                  <th scope="row">{{ loan.id }}</th>
                  <td>{{ loan.book_name || 'Bilinmiyor' }}</td>
                  <td>{{ loan.user_name || 'Bilinmiyor' }} {{ loan.sur_name}}</td>
                  <td>{{ new Date(loan.approved_at).toLocaleString() }}</td>
                  <td>
                    <button class="btn btn-sm btn-primary" @click="borrowBook(loan.id)">
                      <i class="bi bi-box-seam me-1"></i> Teslim Et
                    </button>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </div>
  </template>
  
  <script setup lang="ts">
  import { ref, onMounted } from 'vue'
  import { useRouter } from 'vue-router'
  
  definePageMeta({ layout: 'sidebar' })
  
  const router = useRouter()
  const approvedLoans = ref<any[]>([])
  const pending = ref(true)
  const errorMsg = ref('')
  
  // Onaylanmış ödünç alma isteklerini API'den çekme
  const fetchApprovedLoans = async () => {
    pending.value = true
    try {
      const token = localStorage.getItem('access_token')
      const headers = token ? { Authorization: `Bearer ${token}` } : {}
      const res = await $fetch('http://localhost:8080/api/loans_approved', { headers })
      approvedLoans.value = res
  
    } catch (err: any) {
      if (err?.response?.status === 401) {
        router.push('/login')
      } else {
        errorMsg.value = err?.response?._data?.message || 'Onaylanmış ödünç alma istekleri alınırken bir hata oluştu.'
      }
    } finally {
      pending.value = false
    }
  }
  
  onMounted(fetchApprovedLoans)
  
  // Listeyi yeniden yükleme
  const refresh = () => fetchApprovedLoans()
  
  // Kitabı teslim etme
  const borrowBook = async (id: number) => {
    if (confirm('Kitabın kullanıcıya teslim edildiğini onaylıyor musunuz? Bu işlem geri alınamaz.')) {
      try {
        const token = localStorage.getItem('access_token')
        await $fetch(`http://localhost:8080/api/loans/${id}/borrowed`, {
          method: 'PUT',
          headers: token ? { Authorization: `Bearer ${token}` } : {}
        })
        // UI'da teslim edilen kitabı listeden kaldır
        approvedLoans.value = approvedLoans.value.filter(loan => loan.id !== id)
        alert('Kitap başarıyla teslim edildi!')
      } catch (err: any) {
        if (err?.response?.status === 401) {
          router.push('/login')
        } else {
          errorMsg.value = err?.response?._data?.message || 'Kitap teslim edilirken bir hata oluştu.'
        }
      }
    }
  }
  </script>
  
  <style scoped>
  @import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
  </style>