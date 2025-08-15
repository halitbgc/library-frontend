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
  
  <script setup lang="ts">
  import { ref, onMounted } from 'vue'
  import { useRouter } from 'vue-router'
  
  definePageMeta({ layout: 'sidebar' })
  
  const router = useRouter()
  const loans = ref<any[]>([])
  const pending = ref(true)
  const errorMsg = ref('')
  
  const fetchLoans = async () => {
    pending.value = true
    try {
      const token = localStorage.getItem('access_token')
      const headers = token ? { Authorization: `Bearer ${token}` } : {}
      const res = await $fetch('http://localhost:8080/api/loans', { headers })
      loans.value = res
  
    } catch (err: any) {
      if (err?.response?.status === 401) {
        router.push('/login')
      } else {
        errorMsg.value = err?.response?._data?.message || 'An error occurred while fetching loan requests.'
      }
    } finally {
      pending.value = false
    }
  }
  
  onMounted(fetchLoans)
  
  const refresh = () => fetchLoans()
  
  const approveLoan = async (id: number) => {
    if (confirm('Are you sure you want to approve this loan request?')) {
      try {
        const token = localStorage.getItem('access_token')
        await $fetch(`http://localhost:8080/api/loans/${id}/approve`, {
          method: 'PUT',
          headers: token ? { Authorization: `Bearer ${token}` } : {}
        })
        const loan = loans.value.find(l => l.id === id)
        if (loan) loan.status = 'approved'
        alert('Request approved successfully!')
      } catch (err: any) {
        if (err?.response?.status === 401) {
          router.push('/login')
        } else {
          errorMsg.value = err?.response?._data?.message || 'An error occurred while approving the request.'
        }
      }
    }
  }
  
  const rejectLoan = async (id: number) => {
    if (confirm('Are you sure you want to reject this loan request?')) {
      try {
        const token = localStorage.getItem('access_token')
        await $fetch(`http://localhost:8080/api/loans/${id}/reject`, {
          method: 'PUT',
          headers: token ? { Authorization: `Bearer ${token}` } : {}
        })
        const loan = loans.value.find(l => l.id === id)
        if (loan) loan.status = 'rejected'
        alert('Request rejected successfully!')
      } catch (err: any) {
        if (err?.response?.status === 401) {
          router.push('/login')
        } else {
          errorMsg.value = err?.response?._data?.message || 'An error occurred while rejecting the request.'
        }
      }
    }
  }
  </script>
  
  <style scoped>
  @import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
  </style>