<template>
    <div>
      <!-- Header -->
      <header class="d-flex align-items-center justify-content-between pb-3 mb-4 border-bottom">
        <div>
          <h2 class="h4 mb-0 fw-bold">Loan Requests</h2>
          <small class="text-muted">Manage loan requests from users.</small>
        </div>
        <button class="btn btn-outline-secondary" @click="refresh">
          <i class="bi bi-arrow-clockwise me-1"></i> Refresh
        </button>
      </header>
  
      <!-- Durum Mesajları -->
      <div v-if="pending" class="d-flex justify-content-center align-items-center py-5">
        <div class="spinner-border text-primary" role="status">
          <span class="visually-hidden">Loading...</span>
        </div>
        <p class="ms-3 text-muted">Loading requests, please wait...</p>
      </div>
  
      <div v-else-if="errorMsg" class="alert alert-danger text-center shadow-sm" role="alert">
        <strong>Error!</strong> {{ errorMsg }}
      </div>
  
      <div v-else-if="loans.length === 0" class="alert alert-info text-center shadow-sm" role="alert">
        No loan requests found yet.
      </div>
  
      <!-- İstek Listesi Tablosu -->
      <div v-else class="card shadow-sm border-0">
        <div class="card-body p-0">
          <div class="table-responsive">
            <table class="table table-hover align-middle mb-0">
              <thead class="table-light">
                <tr>
                  <th scope="col" style="width: 5%">ID</th>
                  <th scope="col" style="width: 25%">Book Name</th>
                  <th scope="col" style="width: 20%">User Name</th>
                  <th scope="col" style="width: 15%">Request Date</th>
                  <th scope="col" style="width: 10%">Status</th>
                  <th scope="col" style="width: 25%">Actions</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="loan in loans" :key="loan.id">
                  <th scope="row">{{ loan.id }}</th>
                  <td>{{ loan.book_name || 'Unknown' }}</td>
                  <td>{{ loan.user_name || 'Unknown' }}</td>
                  <td>{{ new Date(loan.created_at).toLocaleDateString() }}</td>
                  <td>
                    <span v-if="loan.status === 'approved'" class="badge bg-success">Approved</span>
                    <span v-else-if="loan.status === 'rejected'" class="badge bg-danger">Rejected</span>
                    <span v-else class="badge bg-warning text-dark">{{ loan.status }}</span>
                  </td>
                  <td>
                    <div class="d-flex gap-2">
                      <NuxtLink :to="`/admin/loans/${loan.id}`" class="btn btn-sm btn-info text-white">
                        <i class="bi bi-eye"></i>
                      </NuxtLink>
                      
                      <button v-if="loan.status === 'pending'" class="btn btn-sm btn-success" @click="approveLoan(loan.id)">
                        <i class="bi bi-check-lg"></i>
                      </button>
  
                      <button v-if="loan.status === 'pending'" class="btn btn-sm btn-danger" @click="rejectLoan(loan.id)">
                        <i class="bi bi-x-lg"></i>
                      </button>
                    </div>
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

type Loan = any

export default defineComponent({
  name: 'LoansAdminPage',

  // Sadece sayfa metası için setup kullanıyoruz (Options API ile birlikte çalışır)
  setup() {
    definePageMeta({ layout: 'sidebar' })
    return {}
  },

  data() {
    return {
      loans: [] as Loan[],
      pending: true as boolean,
      errorMsg: '' as string
    }
  },

  mounted() {
    this.fetchLoans()
  },

  methods: {
    async fetchLoans() {
      this.pending = true
      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}
        const res = await $fetch<Loan[]>('http://localhost:8080/api/loans', { headers })
        this.loans = res
        this.errorMsg = ''
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'An error occurred while fetching loan requests.'
        }
      } finally {
        this.pending = false
      }
    },

    refresh() {
      this.fetchLoans()
    },

    async approveLoan(id: number) {
      if (!confirm('Are you sure you want to approve this loan request?')) return
      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}
        await $fetch(`http://localhost:8080/api/loans/${id}/approve`, {
          method: 'PUT',
          headers
        })
        const loan = this.loans.find((l: any) => l.id === id)
        if (loan) loan.status = 'approved'
        alert('Request approved successfully!')
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'An error occurred while approving the request.'
        }
      }
    },

    async rejectLoan(id: number) {
      if (!confirm('Are you sure you want to reject this loan request?')) return
      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}
        await $fetch(`http://localhost:8080/api/loans/${id}/reject`, {
          method: 'PUT',
          headers
        })
        const loan = this.loans.find((l: any) => l.id === id)
        if (loan) loan.status = 'rejected'
        alert('Request rejected successfully!')
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'An error occurred while rejecting the request.'
        }
      }
    }
  }
})
</script>

  <style scoped>
  @import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
  </style>