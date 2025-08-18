<template>
  <header class="d-flex align-items-center justify-content-between pb-3 mb-4 border-bottom">
    <div>
      <h2 class="h4 mb-0 fw-bold">Books</h2>
      <small class="text-muted">List of all books in the library</small>
    </div>
    <div class="d-flex gap-2">
      <button class="btn btn-primary" @click="createBook">
        <i class="bi bi-plus-lg me-1"></i> Create Book
      </button>
      <button class="btn btn-outline-secondary" @click="refresh">
        <i class="bi bi-arrow-clockwise me-1"></i> Refresh
      </button>
    </div>
  </header>

  <section>
    <!-- Status Messages -->
    <div v-if="pending" class="d-flex justify-content-center align-items-center py-5">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Loading...</span>
      </div>
      <p class="ms-3 text-muted">Loading books, please wait...</p>
    </div>
    <div v-else-if="errorMsg" class="alert alert-danger text-center shadow-sm" role="alert">
      <strong>Error!</strong> {{ errorMsg }}
    </div>
    <div v-else-if="books.length === 0" class="alert alert-info text-center shadow-sm" role="alert">
      No books found.
    </div>

    <!-- Books Table -->
    <div v-else class="card shadow-sm border-0">
      <div class="card-body p-0">
        <div class="table-responsive">
          <table class="table table-hover align-middle mb-0">
            <thead class="table-light">
              <tr>
                <th scope="col" style="width: 5%">ID</th>
                <th scope="col" style="width: 25%">Book Name</th>
                <th scope="col" style="width: 15%">Author</th>
                <th scope="col" style="width: 15%">Genre</th>
                <th scope="col" style="width: 10%">Pages</th>
                <th scope="col" style="width: 10%">Published Year</th>
                <th scope="col" style="width: 20%">Actions</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="book in books" :key="book.id">
                <th scope="row">{{ book.id }}</th>
                <td>{{ book.name }}</td>
                <td>{{ book.author}}</td>
                <td>{{ book.genre}}</td>
                <td>{{ book.pages }}</td>
                <td>{{ book.published_year }}</td>
                <td>
                  <div class="d-flex gap-2">
                    <NuxtLink :to="`/admin/books/edit/${book.id}`" class="btn btn-sm btn-warning">
                      <i class="bi bi-pencil"></i>
                    </NuxtLink>
                    <button class="btn btn-sm btn-danger" @click="deleteBook(book.id)">
                      <i class="bi bi-trash"></i>
                    </button>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

type Book = {
  id: number
  name: string
  author: { name: string } | null
  genre: { name: string } | null
  pages: number
  published_year: number
}

export default defineComponent({
  name: 'BooksPage',

  // Options API ile birlikte setup kullanılabilir; burada sadece meta tanımlıyoruz.
  setup() {
    definePageMeta({ layout: 'sidebar' })
    return {}
  },

  data() {
    return {
      books: [] as Book[],
      pending: true as boolean,
      errorMsg: '' as string
    }
  },

  mounted() {
    this.fetchBooks()
  },

  methods: {
    async fetchBooks() {
      this.pending = true
      try {
        const token = localStorage.getItem('access_token')
        const res = await $fetch<Book[]>('http://localhost:8080/api/books', {
          headers: token ? { Authorization: `Bearer ${token}` } : {}
        })
        this.books = res.data
        this.errorMsg = ''
      } catch (err: any) {
        if (err?.response?.status === 401) {
          navigateTo('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'An error occurred while fetching book data.'
        }
      } finally {
        this.pending = false
      }
    },

    refresh() {
      this.fetchBooks()
    },

    createBook() {
      navigateTo('/admin/books/create')
    },

    async deleteBook(id: number) {
      if (confirm('Are you sure you want to delete this book?')) {
        try {
          const token = localStorage.getItem('access_token')
          await $fetch(`http://localhost:8080/api/books/${id}`, {
            method: 'DELETE',
            headers: token ? { Authorization: `Bearer ${token}` } : {}
          })
          this.books = this.books.filter(b => b.id !== id)
          alert('Book deleted successfully!')
        } catch (err: any) {
          if (err?.response?.status === 401) {
            navigateTo('/login')
          } else {
            this.errorMsg = err?.response?._data?.message || 'An error occurred while deleting the book.'
          }
        }
      }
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
