<!-- layouts/admin.vue -->
<template>
  <div class="container-fluid bg-light">
    <div class="row flex-nowrap">
      <!-- SIDEBAR -->
      <aside class="col-auto col-md-3 col-xl-2 px-sm-2 px-0 bg-dark sidebar-height">
        <div class="d-flex flex-column align-items-center align-items-sm-start px-3 pt-2 text-white min-vh-100">
          <NuxtLink to="/" class="d-flex align-items-center pb-3 mb-md-0 me-md-auto text-white text-decoration-none">
            <i class="bi bi-book-half fs-4 me-2 text-primary"></i>
            <span class="fs-5 d-none d-sm-inline fw-bold">Library Admin Panel</span>
          </NuxtLink>

          <hr>

          <ul class="nav nav-pills flex-column mb-sm-auto mb-0 align-items-center align-items-sm-start">
            <li class="nav-item w-100">
              <NuxtLink :class="linkClass('/admin')" to="/admin" class="nav-link text-white">
                <i class="fs-4 bi-grid me-2"></i> <span class="ms-1 d-none d-sm-inline">Dashboard</span>
              </NuxtLink>
            </li>
            <li class="nav-item w-100">
              <NuxtLink :class="linkClass('/admin/books')" to="/admin/books" class="nav-link text-white">
                <i class="fs-4 bi-journal-bookmark me-2"></i> <span class="ms-1 d-none d-sm-inline">Books</span>
              </NuxtLink>
            </li>
            <li class="nav-item w-100">
              <NuxtLink :class="linkClass('/admin/loans')" to="/admin/loans" class="nav-link text-white">
                <i class="fs-4 bi-person-check me-2"></i> <span class="ms-1 d-none d-sm-inline">Loan Request</span>
              </NuxtLink>
            </li>
            <li class="nav-item w-100">
              <NuxtLink :class="linkClass('/admin/employees')" to="/admin/employees" class="nav-link text-white">
                <i class="fs-4 bi-people me-2"></i> <span class="ms-1 d-none d-sm-inline">Employees</span>
              </NuxtLink>
            </li>
            <li class="nav-item w-100">
              <NuxtLink :class="linkClass('/admin/visitors')" to="/admin/visitors" class="nav-link text-white">
                <i class="fs-4 bi-people me-2"></i> <span class="ms-1 d-none d-sm-inline">Visitors</span>
              </NuxtLink>
            </li>
            <li class="nav-item w-100">
              <NuxtLink :class="linkClass('/admin/loans/approved_loans')" to="/admin/loans/approved_loans" class="nav-link text-white">
                <i class="fs-4 bi-people me-2"></i> <span class="ms-1 d-none d-sm-inline">Borrow</span>
              </NuxtLink>
            </li>
            <li class="nav-item w-100">
              <NuxtLink :class="linkClass('/admin/loans/receiving')" to="/admin/loans/receiving" class="nav-link text-white">
                <i class="fs-4 bi-people me-2"></i> <span class="ms-1 d-none d-sm-inline">Receiving</span>
              </NuxtLink>
            </li>
          </ul>

          <hr>

          <div class="pb-4 w-100 d-none d-sm-block">
            <button class="btn btn-danger w-100" @click="logout">
              <i class="bi bi-box-arrow-right me-2"></i> Logout</button>
          </div>
        </div>
      </aside>

      <!-- SAYFA İÇERİĞİ -->
      <main class="col py-3">
        <slot />
      </main>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router'
import { onMounted } from 'vue'

const route = useRoute()
const router = useRouter()

// Basit role guard (client-side)
onMounted(() => {
  const role = localStorage.getItem('role')
  if (role !== 'admin') router.push('/login')
})

const logout = () => {
  localStorage.removeItem('access_token')
  localStorage.removeItem('token_type')
  localStorage.removeItem('role')
  router.push('/login')
}

const linkClass = (path: string) =>
  ['nav-link', route.path.startsWith(path) ? 'active' : ''].join(' ')
</script>

<style scoped>
@import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");

.sidebar-height { min-height: 100vh; }
.nav-link { border-radius: 0.5rem; }
.nav-link.active { background-color: var(--bs-primary); color: var(--bs-white) !important; }
</style>
