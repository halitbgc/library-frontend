<template>
    <div>
      <header class="d-flex align-items-center justify-content-between pb-3 mb-4 border-bottom">
        <div>
          <h2 class="h4 mb-0 fw-bold">Return Books</h2>
          <small class="text-muted">Manage and accept returned books.</small>
        </div>
        <button class="btn btn-outline-secondary" @click="refresh">
          <i class="bi bi-arrow-clockwise me-1"></i> Refresh
        </button>
      </header>
  
      <div v-if="pending" class="d-flex justify-content-center align-items-center py-5">
        <div class="spinner-border text-primary" role="status">
          <span class="visually-hidden">Loading...</span>
        </div>
        <p class="ms-3 text-muted">Loading borrowed books, please wait...</p>
      </div>
  
      <div v-else-if="errorMsg" class="alert alert-danger text-center shadow-sm" role="alert">
        <strong>Error!</strong> {{ errorMsg }}
      </div>
  
      <div v-else-if="borrowedLoans.length === 0" class="alert alert-info text-center shadow-sm" role="alert">
        No books to return found.
      </div>
  
      <div v-else class="card shadow-sm border-0">
        <div class="card-body p-0">
          <div class="table-responsive">
            <table class="table table-hover align-middle mb-0">
              <thead class="table-light">
                <tr>
                  <th scope="col" style="width: 5%">ID</th>
                  <th scope="col" style="width: 25%">Book Name</th>
                  <th scope="col" style="width: 20%">User Name</th>
                  <th scope="col" style="width: 15%">Borrowed Date</th>
                  <th scope="col" style="width: 15%">Due Date</th>
                  <th scope="col" style="width: 20%">Actions</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="loan in borrowedLoans" :key="loan.id" :class="{'table-danger': isOverdue(loan.due_date)}">
                  <th scope="row">{{ loan.id }}</th>
                  <td>{{ loan.book_name || 'Unknown' }}</td>
                  <td>{{ loan.user_name || 'Unknown' }} {{ loan.sur_name || '' }}</td>
                  <td>{{ new Date(loan.borrowed_at).toLocaleString() }}</td>
                  <td>{{ new Date(loan.due_date).toLocaleDateString() }}</td>
                  <td>
                    <button class="btn btn-sm btn-success" @click="returnBook(loan.id)">
                      <i class="bi bi-box-arrow-in-left me-1"></i> Return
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

type BorrowedLoan = any

export default defineComponent({
  name: 'BorrowedLoansPage',

  // Yalnızca sayfa metası için setup kullanımı (Options API ile birlikte çalışır)
  setup() {
    definePageMeta({ layout: 'sidebar' })
    return {}
  },

  data() {
    return {
      borrowedLoans: [] as BorrowedLoan[],
      pending: true as boolean,
      errorMsg: '' as string
    }
  },

  mounted() {
    this.fetchBorrowedLoans()
  },

  methods: {
    async fetchBorrowedLoans() {
      this.pending = true
      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}
        const res = await $fetch<BorrowedLoan[]>('http://localhost:8080/api/loans/borrowed', { headers })
        this.borrowedLoans = res
        this.errorMsg = ''
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'An error occurred while fetching borrowed books.'
        }
      } finally {
        this.pending = false
      }
    },

    refresh() {
      this.fetchBorrowedLoans()
    },

    isOverdue(dueDate: string) {
      return new Date(dueDate) < new Date()
    },

    async returnBook(id: number) {
      if (!confirm('Are you sure you want to confirm the book has been returned? This action is irreversible.')) return
      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}
        await $fetch(`http://localhost:8080/api/loans/${id}/returned`, {
          method: 'PUT',
          headers
        })
        this.borrowedLoans = this.borrowedLoans.filter((loan: any) => loan.id !== id)
        alert('Book returned successfully!')
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'An error occurred while returning the book.'
        }
      }
    }
  }
})
</script>


  <style scoped>
  @import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
  </style>