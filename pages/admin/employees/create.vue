<template>
    <div>
      <!-- Header -->
      <header class="d-flex align-items-center justify-content-between pb-3 mb-4 border-bottom">
        <div>
          <h2 class="h4 mb-0 fw-bold">Create New Employee</h2>
          <small class="text-muted">Add a new employee to the system.</small>
        </div>
        <NuxtLink to="/admin/employees" class="btn btn-outline-secondary">
          <i class="bi bi-arrow-left me-1"></i> Go Back
        </NuxtLink>
      </header>
  
      <!-- Status Messages -->
      <div v-if="errorMsg" class="alert alert-danger text-center shadow-sm" role="alert">
        <strong>Error!</strong> {{ errorMsg }}
      </div>
  
      <!-- Create Employee Form -->
      <div class="card shadow-sm border-0">
        <div class="card-body p-4">
          <form @submit.prevent="createEmployee">
            <div class="row g-3">
              <div class="col-md-6">
                <label for="name" class="form-label fw-bold">First Name</label>
                <input v-model="employeeData.name" type="text" class="form-control" id="name" required>
              </div>
              <div class="col-md-6">
                <label for="surname" class="form-label fw-bold">Last Name</label>
                <input v-model="employeeData.surname" type="text" class="form-control" id="surname" required>
              </div>
  
              <div class="col-md-6">
                <label for="birthday" class="form-label fw-bold">Date of Birth</label>
                <input v-model="employeeData.birthday" type="date" class="form-control" id="birthday" required>
              </div>
  
              <div class="col-md-6">
                <label for="email" class="form-label fw-bold">Email</label>
                <input v-model="employeeData.email" type="email" class="form-control" id="email" required>
              </div>
  
              <div class="col-md-6">
                <label for="password" class="form-label fw-bold">Password</label>
                <input v-model="employeeData.password" type="password" class="form-control" id="password" required>
              </div>
  
              <div class="col-md-6">
                <label for="password_confirmation" class="form-label fw-bold">Confirm Password</label>
                <input v-model="employeeData.password_confirmation" type="password" class="form-control" id="password_confirmation" required>
              </div>
  
              <div class="col-12 d-flex justify-content-end gap-2 mt-4">
                <button type="button" class="btn btn-outline-secondary" @click="navigateTo('/admin/employees')">Cancel</button>
                <button type="submit" class="btn btn-primary" :disabled="isSubmitting">
                  <span v-if="isSubmitting" class="spinner-border spinner-border-sm me-2" role="status" aria-hidden="true"></span>
                  Create Employee
                </button>
              </div>
            </div>
          </form>
        </div>
      </div>
    </div>
  </template>

  
  <script setup lang="ts">
  import { ref } from 'vue'
  import { useRouter } from 'vue-router'
  
  definePageMeta({ layout: 'sidebar' })
  
  const router = useRouter()
  const isSubmitting = ref(false)
  const errorMsg = ref('')
  
  // Form verileri
  const employeeData = ref({
    name: '',
    surname: '',
    birthday: '',
    email: '',
    password: '',
    password_confirmation: ''
  })
  
  // Çalışan oluşturma
  const createEmployee = async () => {
    isSubmitting.value = true
    errorMsg.value = ''
  
    try {
      const token = localStorage.getItem('access_token')
      
      // Doğum tarihi YYYY-MM-DD olarak API'ye gönderilecek, bu format doğru.
      const payload = {
        name: employeeData.value.name,
        surname: employeeData.value.surname,
        birthday: employeeData.value.birthday,
        email: employeeData.value.email,
        password: employeeData.value.password,
        password_confirmation: employeeData.value.password_confirmation
      }
      
      await $fetch('http://localhost:8080/api/users', {
        method: 'POST',
        headers: token ? { 
          Authorization: `Bearer ${token}`,
          'Content-Type': 'application/json' 
        } : {},
        body: payload
      })
  
      alert('Çalışan başarıyla oluşturuldu!')
      router.push('/admin/employees')
  
    } catch (err: any) {
      if (err?.response?.status === 401) {
        router.push('/login')
      } else {
        errorMsg.value = err?.response?._data?.message || 'Çalışan oluşturulurken bir hata oluştu.'
      }
    } finally {
      isSubmitting.value = false
    }
  }
  </script>
  
  <style scoped>
  @import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
  </style>