<template>
    <div>
      <header class="d-flex align-items-center justify-content-between pb-3 mb-4 border-bottom">
        <div>
          <h2 class="h4 mb-0 fw-bold">Visitors</h2>
          <small class="text-muted">List of users who visited the library</small>
        </div>
        <button class="btn btn-outline-secondary" @click="refresh">
          <i class="bi bi-arrow-clockwise me-1"></i> Refresh
        </button>
      </header>
  
      <div v-if="pending" class="d-flex justify-content-center align-items-center py-5">
        <div class="spinner-border text-primary" role="status">
          <span class="visually-hidden">Loading...</span>
        </div>
        <p class="ms-3 text-muted">Loading visitors, please wait...</p>
      </div>
  
      <div v-else-if="errorMsg" class="alert alert-danger text-center shadow-sm" role="alert">
        <strong>Error!</strong> {{ errorMsg }}
      </div>
  
      <div v-else-if="visitors.length === 0" class="alert alert-info text-center shadow-sm" role="alert">
        No visitors found.
      </div>
  
      <div v-else class="card shadow-sm border-0">
        <div class="card-body p-0">
          <div class="table-responsive">
            <table class="table table-hover align-middle mb-0">
              <thead class="table-light">
                <tr>
                  <th scope="col" style="width: 5%">ID</th>
                  <th scope="col" style="width: 25%">Full Name</th>
                  <th scope="col" style="width: 25%">Email</th>
                  <th scope="col" style="width: 25%">Created At</th>
                  <th scope="col" style="width: 20%">Actions</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="visitor in visitors" :key="visitor.id">
                  <th scope="row">{{ visitor.id }}</th>
                  <td>{{ visitor.name }} {{ visitor.surname }}</td>
                  <td>{{ visitor.email }}</td>
                  <td>{{ new Date(visitor.created_at).toLocaleDateString() }}</td>
                  <td>
                    <div class="d-flex gap-2">
                      <button class="btn btn-sm btn-info text-white" @click="showVisitorDetails(visitor)">
                        <i class="bi bi-eye me-1"></i> Details
                      </button>
                      <button class="btn btn-sm btn-danger" @click="deleteVisitor(visitor.id)">
                        <i class="bi bi-trash me-1"></i> Delete
                      </button>
                    </div>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
      
      <div v-if="showModal" class="modal fade show d-block" tabindex="-1" role="dialog" @click.self="showModal = false">
        <div class="modal-dialog modal-dialog-centered" role="document">
          <div class="modal-content" @click.stop>
            <div class="modal-header">
              <h5 class="modal-title">Visitor Details</h5>
              <button type="button" class="btn-close" @click="showModal = false"></button>
            </div>
            <div class="modal-body">
              <div v-if="selectedVisitor">
                <p><strong>ID:</strong> {{ selectedVisitor.id }}</p>
                <p><strong>Full Name:</strong> {{ selectedVisitor.name }} {{ selectedVisitor.surname }}</p>
                <p><strong>Email:</strong> {{ selectedVisitor.email }}</p>
                <p><strong>Date of Birth:</strong> {{ new Date(selectedVisitor.birthday).toLocaleDateString() }}</p>
                <p>
                  <strong>Email Verified:</strong> 
                  <span v-if="selectedVisitor.email_verified_at" class="badge bg-success">Yes</span>
                  <span v-else class="badge bg-danger">No</span>
                </p>
                <p><strong>Created At:</strong> {{ new Date(selectedVisitor.created_at).toLocaleString() }}</p>
                <p><strong>Updated At:</strong> {{ new Date(selectedVisitor.updated_at).toLocaleString() }}</p>
              </div>
            </div>
            <div class="modal-footer">
              <button type="button" class="btn btn-secondary" @click="showModal = false">Close</button>
            </div>
          </div>
        </div>
      </div>
  
      <div v-if="showModal" class="modal-backdrop fade show"></div>
  
    </div>
</template>

  
<script lang="ts">
import { defineComponent } from 'vue'

type Visitor = {
  id: number
  name: string
  surname: string
  birthday: string
  email: string
  email_verified_at: string | null
  created_at: string
  updated_at: string
}

export default defineComponent({
  name: 'VisitorsListPage',

  // Sadece sayfa metası için setup kullanıyoruz (Options API ile birlikte çalışır)
  setup() {
    definePageMeta({ layout: 'sidebar' })
    return {}
  },

  data() {
    return {
      pending: true as boolean,
      errorMsg: '' as string,
      visitors: [] as Visitor[],

      // modal state
      showModal: false as boolean,
      selectedVisitor: null as Visitor | null
    }
  },

  mounted() {
    this.fetchVisitors()
  },

  methods: {
    async fetchVisitors() {
      this.pending = true
      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}

        const res = await $fetch<Visitor[]>('http://localhost:8080/api/users/visitors', { headers })
        this.visitors = res
        this.errorMsg = ''
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'Ziyaretçi verileri alınırken bir hata oluştu.'
        }
      } finally {
        this.pending = false
      }
    },

    refresh() {
      this.fetchVisitors()
    },

    showVisitorDetails(visitor: Visitor) {
      this.selectedVisitor = visitor
      this.showModal = true
    },

    async deleteVisitor(id: number) {
      if (!confirm('Bu ziyaretçiyi silmek istediğinizden emin misiniz?')) return

      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}

        await $fetch(`http://localhost:8080/api/users/${id}`, {
          method: 'DELETE',
          headers
        })

        this.visitors = this.visitors.filter(v => v.id !== id)
        alert('Ziyaretçi başarıyla silindi!')
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'Ziyaretçi silinirken bir hata oluştu.'
        }
      }
    }
  }
})
</script>

  
  <style scoped>
  @import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
  /* Bootstrap modal'ı manuel olarak kontrol etmek için gerekli stiller */
  .modal-backdrop.show { opacity: .5; }
  </style>