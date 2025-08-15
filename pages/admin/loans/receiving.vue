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
  
  <script setup lang="ts">
  import { ref, onMounted } from 'vue'
  import { useRouter } from 'vue-router'
  
  definePageMeta({ layout: 'sidebar' })
  
  const router = useRouter()
  const borrowedLoans = ref<any[]>([])
  const pending = ref(true)
  const errorMsg = ref('')
  
  const fetchBorrowedLoans = async () => {
    pending.value = true
    try {
      const token = localStorage.getItem('access_token')
      const headers = token ? { Authorization: `Bearer ${token}` } : {}
      const res = await $fetch('http://localhost:8080/api/loans/borrowed', { headers })
      borrowedLoans.value = res
  
    } catch (err: any) {
      if (err?.response?.status === 401) {
        router.push('/login')
      } else {
        errorMsg.value = err?.response?._data?.message || 'An error occurred while fetching borrowed books.'
      }
    } finally {
      pending.value = false
    }
  }
  
  onMounted(fetchBorrowedLoans)
  
  const refresh = () => fetchBorrowedLoans()
  
  const isOverdue = (dueDate: string) => {
    return new Date(dueDate) < new Date()
  }
  
  const returnBook = async (id: number) => {
    if (confirm('Are you sure you want to confirm the book has been returned? This action is irreversible.')) {
      try {
        const token = localStorage.getItem('access_token')
        await $fetch(`http://localhost:8080/api/loans/${id}/returned`, {
          method: 'PUT',
          headers: token ? { Authorization: `Bearer ${token}` } : {}
        })
        borrowedLoans.value = borrowedLoans.value.filter(loan => loan.id !== id)
        alert('Book returned successfully!')
      } catch (err: any) {
        if (err?.response?.status === 401) {
          router.push('/login')
        } else {
          errorMsg.value = err?.response?._data?.message || 'An error occurred while returning the book.'
        }
      }
    }
  }
  </script>
  
  <style scoped>
  @import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
  </style>