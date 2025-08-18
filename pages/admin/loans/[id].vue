<template>
    <div>
      <header class="d-flex align-items-center justify-content-between pb-3 mb-4 border-bottom">
        <div>
          <h2 class="h4 mb-0 fw-bold">Loan Details</h2>
          <small class="text-muted">Details of the selected loan record.</small>
        </div>
        <NuxtLink to="/admin/loans" class="btn btn-outline-secondary">
          <i class="bi bi-arrow-left me-1"></i> Go Back
        </NuxtLink>
      </header>
  
      <div v-if="pending" class="d-flex justify-content-center align-items-center py-5">
        <div class="spinner-border text-primary" role="status">
          <span class="visually-hidden">Loading...</span>
        </div>
        <p class="ms-3 text-muted">Loading details, please wait...</p>
      </div>
  
      <div v-else-if="errorMsg" class="alert alert-danger text-center shadow-sm" role="alert">
        <strong>Error!</strong> {{ errorMsg }}
      </div>
  
      <div v-else-if="loan" class="row g-4">
        <div class="col-md-6">
          <div class="card shadow-sm border-0">
            <div class="card-header bg-primary text-white">
              <h5 class="mb-0">Loan Record</h5>
            </div>
            <div class="card-body">
              <p><strong>Record ID:</strong> {{ loan.id }}</p>
              <p><strong>Status:</strong> 
                <span v-if="loan.status === 'approved'" class="badge bg-success">Approved</span>
                <span v-else-if="loan.status === 'rejected'" class="badge bg-danger">Rejected</span>
                <span v-else class="badge bg-warning text-dark">Pending</span>
              </p>
              <p><strong>Borrow Date:</strong> {{ loan.borrowed_at ? new Date(loan.borrowed_at).toLocaleDateString() : 'None' }}</p>
              <p><strong>Due Date:</strong> {{ loan.due_date ? new Date(loan.due_date).toLocaleDateString() : 'Not Specified' }}</p>
              <p><strong>Return Date:</strong> {{ loan.returned_at ? new Date(loan.returned_at).toLocaleDateString() : 'Not Returned Yet' }}</p>
              
              <hr v-if="loan.approved_by && loan.approved_at" class="my-3">
              
              <div v-if="loan.approved_by">
                  <p><strong>Approved By ID:</strong> {{ loan.approved_by.id }}</p>
                  <p><strong>Approved By:</strong> {{ loan.approved_by.name }} {{ loan.approved_by.surname }}</p>
              </div>
              <p v-if="loan.approved_at"><strong>Approval Date:</strong> {{ new Date(loan.approved_at).toLocaleString() }}</p>
            </div>
          </div>
        </div>
  
        <div class="col-md-6">
          <div class="card shadow-sm border-0 mb-4">
            <div class="card-header bg-info text-white">
              <h5 class="mb-0">User Information</h5>
            </div>
            <div class="card-body" v-if="loan.user">
                <p><strong>ID:</strong> {{ loan.user.id }}</p>
              <p><strong>User Name:</strong> {{ loan.user.name }} {{ loan.user.surname }}</p>
              <p><strong>User Email:</strong> {{ loan.user.email }}</p>
            </div>
          </div>
  
          <div class="card shadow-sm border-0">
            <div class="card-header bg-secondary text-white">
              <h5 class="mb-0">Book Information</h5>
            </div>
            <div class="card-body" v-if="loan.book">
              <p><strong>Book Name:</strong> {{ loan.book.name }}</p>
              <p><strong>Publication Year:</strong> {{ new Date(loan.book.published_year).toLocaleDateString() }}</p>
              <p><strong>Author:</strong> {{ loan.book.author }}</p>
              <p><strong>Genre:</strong> {{ loan.book.genre }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </template>
  
  <script lang="ts">
  import { defineComponent } from 'vue'
  
  type Loan = any // API şemasını bilmiyorsak geçici olarak any kullanabiliriz
  
  export default defineComponent({
    name: 'LoanDetailPage',
  
    // Sadece sayfa metası için setup kullanıyoruz (Options API ile birlikte çalışır)
    setup() {
      definePageMeta({ layout: 'sidebar' })
      return {}
    },
  
    data() {
      return {
        loan: null as Loan | null,
        pending: true as boolean,
        errorMsg: '' as string
      }
    },
  
    mounted() {
      this.fetchLoanDetails()
    },
  
    methods: {
      async fetchLoanDetails() {
        this.pending = true
        try {
          const token = process.client ? localStorage.getItem('access_token') : null
          const headers = token ? { Authorization: `Bearer ${token}` } : {}
          const loanId = this.$route.params.id
  
          const res = await $fetch<Loan>(`http://localhost:8080/api/loans/${loanId}`, { headers })
          this.loan = res
          this.errorMsg = ''
        } catch (err: any) {
          if (err?.response?.status === 401) {
            this.$router.push('/login')
          } else {
            this.errorMsg = err?.response?._data?.message || 'An error occurred while fetching loan details.'
          }
        } finally {
          this.pending = false
        }
      }
    }
  })
  </script>
  
  
  <style scoped>
  @import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
  </style>
