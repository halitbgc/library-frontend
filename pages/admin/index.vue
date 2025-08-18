<!-- pages/admin/index.vue -->
<template>
  <header class="d-flex align-items-center justify-content-between pb-3 mb-4 border-bottom">
    <div>
      <h2 class="h4 mb-0 fw-bold">Dashboard</h2>
      <small class="text-muted">General summary and metrics</small>
    </div>
    <button class="btn btn-outline-secondary" @click="refresh">
      <i class="bi bi-arrow-clockwise me-1"></i> Refresh
    </button>
  </header>

  <section class="p-3 p-lg-4">
    <div v-if="pending" class="d-flex justify-content-center align-items-center py-5">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Loading...</span>
      </div>
      <p class="ms-3 text-muted">Loading data, please wait...</p>
    </div>

    <div v-else-if="errorMsg" class="alert alert-danger text-center shadow-sm" role="alert">
      <strong>Error!</strong> {{ errorMsg }}
    </div>

    <div v-else>
      <div class="row g-4 mb-4">
        <div class="col-12 col-md-6 col-lg-4">
          <div class="card h-100 border-0 shadow-sm rounded-3">
            <div class="card-body p-4">
              <div class="d-flex align-items-center">
                <div class="flex-shrink-0 me-3">
                  <div class="bg-primary bg-opacity-10 text-primary rounded-circle p-3">
                    <i class="bi bi-journal-bookmark-fill fs-4"></i>
                  </div>
                </div>
                <div>
                  <div class="text-muted fw-bold text-uppercase small">Total Books</div>
                  <div class="h2 fw-bold mb-0 mt-1">{{ dashboard.countBooks ?? '—' }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="col-12 col-md-6 col-lg-4">
          <div class="card h-100 border-0 shadow-sm rounded-3">
            <div class="card-body p-4">
              <div class="d-flex align-items-center">
                <div class="flex-shrink-0 me-3">
                  <div class="bg-success bg-opacity-10 text-success rounded-circle p-3">
                    <i class="bi bi-person-check-fill fs-4"></i>
                  </div>
                </div>
                <div>
                  <div class="text-muted fw-bold text-uppercase small">Total Loans</div>
                  <div class="h2 fw-bold mb-0 mt-1">{{ dashboard.countLoans ?? '—' }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="col-12 col-md-6 col-lg-4">
          <div class="card h-100 border-0 shadow-sm rounded-3">
            <div class="card-body p-4">
              <div class="d-flex align-items-center">
                <div class="flex-shrink-0 me-3">
                  <div class="bg-info bg-opacity-10 text-info rounded-circle p-3">
                    <i class="bi bi-people-fill fs-4"></i>
                  </div>
                </div>
                <div>
                  <div class="text-muted fw-bold text-uppercase small">Total Users</div>
                  <div class="h2 fw-bold mb-0 mt-1">{{ dashboard.countUsers ?? '—' }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="row g-4 mt-1">
        <div class="col-12 col-md-6 col-lg-4">
          <NuxtLink to="/admin/books" class="text-decoration-none card h-100 shadow-sm border-0 rounded-3 quick-link-card">
            <div class="card-body p-4">
              <h5 class="card-title fw-bold text-dark">Book Management</h5>
              <p class="card-text text-muted">Add, edit, and delete books in the library.</p>
            </div>
          </NuxtLink>
        </div>
        <div class="col-12 col-md-6 col-lg-4">
          <NuxtLink to="/admin/loans" class="text-decoration-none card h-100 shadow-sm border-0 rounded-3 quick-link-card">
            <div class="card-body p-4">
              <h5 class="card-title fw-bold text-dark">Loan Requests</h5>
              <p class="card-text text-muted">Manage loan and return requests from users.</p>
            </div>
          </NuxtLink>
        </div>
        <div class="col-12 col-md-6 col-lg-4">
          <NuxtLink to="/admin/users" class="text-decoration-none card h-100 shadow-sm border-0 rounded-3 quick-link-card">
            <div class="card-body p-4">
              <h5 class="card-title fw-bold text-dark">Users</h5>
              <p class="card-text text-muted">View users and their permissions in the system.</p>
            </div>
          </NuxtLink>
        </div>
      </div>
    </div>
  </section>
</template>
<script lang="ts">
import { defineComponent } from 'vue'

type DashboardRes = {
  countBooks: number
  countLoans: number
  countUsers: number
}

export default defineComponent({
  name: 'AdminDashboardPage',

  // Sadece sayfa metası için setup kullanıyoruz (Options API ile birlikte çalışır)
  setup() {
    definePageMeta({ layout: 'sidebar' })
    return {}
  },

  data() {
    return {
      errorMsg: '' as string,
      dashboardData: null as DashboardRes | null,
      pending: true as boolean
    }
  },

  computed: {
    dashboard(): DashboardRes {
      return this.dashboardData ?? {
        countBooks: 0,
        countLoans: 0,
        countUsers: 0
      }
    }
  },

  mounted() {
    this.fetchDashboard()
  },

  methods: {
    async fetchDashboard() {
      this.pending = true
      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const res = await $fetch<DashboardRes>('http://localhost:8080/api/dashboard', {
          headers: token ? { Authorization: `Bearer ${token}` } : {}
        })
        this.dashboardData = res
        this.errorMsg = ''
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'An error occurred while fetching dashboard data.'
        }
      } finally {
        this.pending = false
      }
    },

    refresh() {
      this.fetchDashboard()
    }
  }
})
</script>


<style scoped>
.quick-link-card { transition: transform .2s ease-in-out, box-shadow .2s ease-in-out; }
.quick-link-card:hover { transform: translateY(-5px); box-shadow: 0 .5rem 1rem rgba(0,0,0,.15) !important; }
</style>
