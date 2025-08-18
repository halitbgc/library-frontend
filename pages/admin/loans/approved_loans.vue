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
  <script lang="ts">
import { defineComponent } from 'vue'

type ApprovedLoan = any

export default defineComponent({
  name: 'ApprovedLoansPage',

  // Sadece sayfa metası için setup kullanıyoruz (Options API ile birlikte çalışır)
  setup() {
    definePageMeta({ layout: 'sidebar' })
    return {}
  },

  data() {
    return {
      approvedLoans: [] as ApprovedLoan[],
      pending: true as boolean,
      errorMsg: '' as string
    }
  },

  mounted() {
    this.fetchApprovedLoans()
  },

  methods: {
    async fetchApprovedLoans() {
      this.pending = true
      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}

        const res = await $fetch<ApprovedLoan[]>('http://localhost:8080/api/loans_approved', { headers })
        this.approvedLoans = res
        this.errorMsg = ''
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'Onaylanmış ödünç alma istekleri alınırken bir hata oluştu.'
        }
      } finally {
        this.pending = false
      }
    },

    refresh() {
      this.fetchApprovedLoans()
    },

    async borrowBook(id: number) {
      if (!confirm('Kitabın kullanıcıya teslim edildiğini onaylıyor musunuz? Bu işlem geri alınamaz.')) return

      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}

        await $fetch(`http://localhost:8080/api/loans/${id}/borrowed`, {
          method: 'PUT',
          headers
        })

        // UI'da teslim edilen kaydı listeden kaldır
        this.approvedLoans = this.approvedLoans.filter((loan: any) => loan.id !== id)
        alert('Kitap başarıyla teslim edildi!')
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'Kitap teslim edilirken bir hata oluştu.'
        }
      }
    }
  }
})
</script>

  
  <style scoped>
  @import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
  </style>