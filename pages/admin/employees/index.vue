<template>
    <div>
      <header class="d-flex align-items-center justify-content-between pb-3 mb-4 border-bottom">
        <div>
          <h2 class="h4 mb-0 fw-bold">Employees</h2>
          <small class="text-muted">List of all employees in the system</small>
        </div>
        <div class="d-flex gap-2">
          <NuxtLink to="/admin/employees/create" class="btn btn-primary">
            <i class="bi bi-plus-circle me-1"></i> Add Employee
          </NuxtLink>
          <button class="btn btn-outline-secondary" @click="refresh">
            <i class="bi bi-arrow-clockwise me-1"></i> Refresh
          </button>
        </div>
      </header>
  
      <div v-if="pending" class="d-flex justify-content-center align-items-center py-5">
        <div class="spinner-border text-primary" role="status">
          <span class="visually-hidden">Loading...</span>
        </div>
        <p class="ms-3 text-muted">Loading employees, please wait...</p>
      </div>
  
      <div v-else-if="errorMsg" class="alert alert-danger text-center shadow-sm" role="alert">
        <strong>Error!</strong> {{ errorMsg }}
      </div>
  
      <div v-else-if="employees.length === 0" class="alert alert-info text-center shadow-sm" role="alert">
        No employees found.
      </div>
  
      <div v-else class="card shadow-sm border-0">
        <div class="card-body p-0">
          <div class="table-responsive">
            <table class="table table-hover align-middle mb-0">
              <thead class="table-light">
                <tr>
                  <th scope="col" style="width: 5%">ID</th>
                  <th scope="col" style="width: 25%">Full Name</th>
                  <th scope="col" style="width: 20%">Email</th>
                  <th scope="col" style="width: 15%">Role</th>
                  <th scope="col" style="width: 15%">Created At</th>
                  <th scope="col" style="width: 20%">Actions</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="employee in employees" :key="employee.id">
                  <th scope="row">{{ employee.id }}</th>
                  <td>{{ employee.name }} {{ employee.surname }}</td>
                  <td>{{ employee.email }}</td>
                  <td>
                    <span v-if="employee.role === 'admin'" class="badge bg-primary">Admin</span>
                    <span v-else class="badge bg-secondary">Employee</span>
                  </td>
                  <td>{{ new Date(employee.created_at).toLocaleDateString() }}</td>
                  <td>
                    <div class="d-flex gap-2">
                      <button class="btn btn-sm btn-info text-white" @click="showEmployeeDetails(employee)">
                        <i class="bi bi-eye me-1"></i> Details
                      </button>
                      <button class="btn btn-sm btn-danger" @click="deleteEmployee(employee.id)">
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
              <h5 class="modal-title">Employee Details</h5>
              <button type="button" class="btn-close" @click="showModal = false"></button>
            </div>
            <div class="modal-body">
              <div v-if="selectedEmployee">
                <p><strong>ID:</strong> {{ selectedEmployee.id }}</p>
                <p><strong>Full Name:</strong> {{ selectedEmployee.name }} {{ selectedEmployee.surname }}</p>
                <p><strong>Email:</strong> {{ selectedEmployee.email }}</p>
                <p><strong>Birthday:</strong> {{ new Date(selectedEmployee.birthday).toLocaleDateString() }}</p>
                <p><strong>Role:</strong> 
                  <span v-if="selectedEmployee.role === 'admin'" class="badge bg-primary">Admin</span>
                  <span v-else class="badge bg-secondary">Employee</span>
                </p>
                <p>
                  <strong>Email Verified:</strong> 
                  <span v-if="selectedEmployee.email_verified_at" class="badge bg-success">Yes</span>
                  <span v-else class="badge bg-danger">No</span>
                </p>
                <p><strong>Created At:</strong> {{ new Date(selectedEmployee.created_at).toLocaleString() }}</p>
                <p><strong>Updated At:</strong> {{ new Date(selectedEmployee.updated_at).toLocaleString() }}</p>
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

type Employee = {
  id: number
  name: string
  surname: string
  birthday: string
  email: string
  email_verified_at: string | null
  created_at: string
  updated_at: string
  role: 'admin' | 'employee'
}

export default defineComponent({
  name: 'EmployeesListPage',

  // Sadece sayfa metası için setup kullanıyoruz (Options API ile birlikte çalışır)
  setup() {
    definePageMeta({ layout: 'sidebar' })
    return {}
  },

  data() {
    return {
      pending: true as boolean,
      errorMsg: '' as string,
      employees: [] as Employee[],

      showModal: false as boolean,
      selectedEmployee: null as Employee | null
    }
  },

  mounted() {
    this.fetchEmployees()
  },

  methods: {
    async fetchEmployees() {
      this.pending = true
      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}

        const res = await $fetch<Employee[]>('http://localhost:8080/api/users/employees', { headers })
        this.employees = res
        this.errorMsg = ''
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'Çalışan verileri alınırken bir hata oluştu.'
        }
      } finally {
        this.pending = false
      }
    },

    refresh() {
      this.fetchEmployees()
    },

    showEmployeeDetails(employee: Employee) {
      this.selectedEmployee = employee
      this.showModal = true
    },

    async deleteEmployee(id: number) {
      if (!confirm('Bu çalışanı silmek istediğinizden emin misiniz?')) return

      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}

        await $fetch(`http://localhost:8080/api/users/${id}`, {
          method: 'DELETE',
          headers
        })

        this.employees = this.employees.filter(e => e.id !== id)
        alert('Çalışan başarıyla silindi!')
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'Çalışan silinirken bir hata oluştu.'
        }
      }
    }
  }
})
</script>

  
  <style scoped>
  @import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
  .modal-backdrop.show { opacity: .5; }
  </style>