<template>
  <div class="container py-5">
    <!-- Back Button -->
    <NuxtLink to="/visitor/books" class="btn btn-outline-primary mb-3">
      ← Go to Books
    </NuxtLink>

    <h3 class="mb-4 text-center fw-bold">My Borrowed Books</h3>
    <hr class="mb-5" />

    <div v-if="pending" class="d-flex justify-content-center align-items-center" style="min-height: 200px;">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Loading...</span>
      </div>
      <span class="ms-3 text-muted">Loading data, please wait...</span>
    </div>

    <div v-else-if="errorMsg" class="alert alert-danger shadow-sm text-center" role="alert">
      <i class="bi bi-exclamation-circle-fill me-2"></i>
      <strong>Error!</strong> {{ errorMsg }}
    </div>

    <div v-else-if="loans.length === 0" class="alert alert-info shadow-sm text-center" role="alert">
      <i class="bi bi-info-circle-fill me-2"></i>
      You have no loan requests yet.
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
                <th scope="col">Request Date</th>
                <th scope="col">Due Date</th>
                <th scope="col">Borrow Date</th>
                <th scope="col">Return Date</th>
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

<script lang="ts">
import { defineComponent } from 'vue'

type Loan = {
  id: number
  book_name: string
  status: 'pending' | 'approved' | 'returned' | 'rejected' | string
  created_at?: string | null
  due_date?: string | null
  borrowed_at?: string | null
  returned_at?: string | null
}

export default defineComponent({
  name: 'MyLoansPage',

  data() {
    return {
      errorMsg: '' as string,
      loans: [] as Loan[],
      pending: true as boolean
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

        const res = await $fetch<Loan[]>('http://localhost:8080/api/myLoans', {
          headers
        })

        this.loans = Array.isArray(res) ? res : []
        this.errorMsg = ''
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'An error occurred while fetching the data.'
        }
      } finally {
        this.pending = false
      }
    },

    getStatusText(status: Loan['status']) {
      switch (status) {
        case 'pending':
          return 'Pending'
        case 'approved':
          return 'Approved'
        case 'returned':
          return 'Returned'
        case 'rejected':
          return 'Rejected'
        default:
          return 'Unknown'
      }
    },

    formatDate(dateStr?: string | null) {
      if (!dateStr) return '—'
      const d = new Date(dateStr)
      const time = d.getTime()
      if (Number.isNaN(time)) return '—'
      return d.toLocaleDateString('en-US')
    }
  }
})
</script>

<style scoped>
@import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
.card-body .table {
  border-radius: 0.5rem;
  overflow: hidden;
}
</style>
