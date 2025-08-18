<template>
  <div class="container py-5">
    <div class="d-flex align-items-center justify-content-between mb-3">
      <h3 class="mb-0">Books</h3>
      <div class="d-flex gap-2">
        <NuxtLink to="/visitor/loans" class="btn btn-outline-primary btn-sm">My Loans</NuxtLink>
        <NuxtLink to="/visitor/borrow" class="btn btn-primary btn-sm">Borrow a Book</NuxtLink>
        <button class="btn btn-outline-secondary btn-sm" @click="refresh">Refresh</button>
        <button class="btn btn-danger btn-sm" @click="logout">Logout</button>
      </div>
    </div>

    <div v-if="pending" class="d-flex justify-content-center align-items-center py-5">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Loading...</span>
      </div>
      <p class="ms-3 text-muted">Loading books...</p>
    </div>

    <div v-else-if="errorMsg" class="alert alert-danger text-center shadow-sm" role="alert">
      <strong>Error!</strong> {{ errorMsg }}
    </div>

    <div v-else-if="books.length === 0" class="alert alert-info text-center shadow-sm" role="alert">
      No books found.
    </div>

    <div class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 g-4" v-else>
      <div class="col" v-for="b in books" :key="b.id">
        <NuxtLink :to="`/visitor/books/${b.id}`" class="text-decoration-none h-100">
          <div class="card h-100 shadow-sm border-0 transition-3d-hover">
            <div class="card-body d-flex flex-column p-4">
              <h5 class="card-title fw-bold text-truncate text-primary mb-1">{{ b.name }}</h5>

              <div class="d-flex align-items-center text-muted mb-2">
                <i class="bi bi-person me-1"></i>
                <small>{{ b.author?.name || 'Unknown Author' }}</small>
                <span class="mx-2">•</span>
                <i class="bi bi-tag me-1"></i>
                <small>{{ b.genre?.name || 'No genre' }}</small>
              </div>

              <hr class="my-2" />
              <p class="card-text text-muted flex-grow-1 text-truncate-3-lines">{{ b.description }}</p>

              <div class="d-flex justify-content-between align-items-end mt-auto pt-3">
                <span class="badge bg-light text-dark fw-normal rounded-pill">
                  <i class="bi bi-calendar me-1"></i>
                  {{ formatYear(b.published_year) }}
                </span>
                <span class="badge bg-primary fw-bold rounded-pill">
                  {{ b.pages }} pages
                </span>
              </div>
            </div>
          </div>
        </NuxtLink>
      </div>
    </div>
  </div>
</template>

<style scoped>
@import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");

.transition-3d-hover {
  transition: transform 0.25s ease-in-out, box-shadow 0.25s ease-in-out;
}
.transition-3d-hover:hover {
  transform: translateY(-5px);
  box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.15) !important;
}
.text-truncate-3-lines {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  text-overflow: ellipsis;
}
</style>

<script lang="ts">
import { defineComponent } from 'vue'

type Author = { id: number; name: string }
type Genre = { id: number; name: string }
type Book = {
  id: number
  name: string
  description?: string
  author?: Author | null
  genre?: Genre | null
  pages: number
  // API bazen "YYYY-MM-DD" ya da "DD.MM.YYYY" gönderebilir → string tutuyoruz
  published_year?: string
}

export default defineComponent({
  name: 'VisitorBooksPage',

  data() {
    return {
      books: [] as Book[],
      pending: true as boolean,
      errorMsg: '' as string
    }
  },

  mounted() {
    // yalnızca istemci tarafında localStorage var → mounted'ta çekiyoruz
    this.fetchBooks()
  },

  methods: {
    async fetchBooks() {
      this.pending = true
      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}

        const res = await $fetch<Book[]>('http://localhost:8080/api/books', {
          headers
        })
        this.books = res.data
        this.errorMsg = ''
      } catch (err: any) {
        const status = err?.response?.status
        if (status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'An error occurred while fetching the list.'
        }
      } finally {
        this.pending = false
      }
    },

    refresh() {
      this.fetchBooks()
    },

    logout() {
      if (process.client) {
        localStorage.removeItem('access_token')
        localStorage.removeItem('token_type')
        localStorage.removeItem('role')
      }
      this.$router.push('/login')
    },

    // "1994-09-22" | "22.09.1994" | "1994" → sadece yılı döndür
    formatYear(input?: string) {
      if (!input) return '—'
      // 4 haneli yıl ara
      const match = input.match(/(\d{4})/)
      return match ? match[1] : '—'
    }
  }
})
</script>
