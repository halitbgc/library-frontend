<template>
  <div>
    <header class="d-flex align-items-center justify-content-between pb-3 mb-4 border-bottom">
      <div>
        <h2 class="h4 mb-0 fw-bold">Create New Book</h2>
        <small class="text-muted">Add a new book to the library.</small>
      </div>
      <NuxtLink to="/admin/books" class="btn btn-outline-secondary">
        <i class="bi bi-arrow-left me-1"></i> Go Back
      </NuxtLink>
    </header>

    <div v-if="pending" class="d-flex justify-content-center align-items-center py-5">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Loading...</span>
      </div>
      <p class="ms-3 text-muted">Loading data, please wait...</p>
    </div>

    <div v-else-if="errorMsg" class="alert alert-danger text-center shadow-sm" role="alert">
      <strong>Error!</strong> {{ errorMsg }}
    </div>

    <div v-else class="card shadow-sm border-0">
      <div class="card-body p-4">
        <form @submit.prevent="createBook">
          <div class="row g-3">
            <div class="col-12">
              <label for="bookName" class="form-label fw-bold">Book Name</label>
              <input v-model="bookData.name" type="text" class="form-control" id="bookName" required />
            </div>

            <div class="col-12">
              <label for="bookDescription" class="form-label fw-bold">Description</label>
              <textarea v-model="bookData.description" class="form-control" id="bookDescription" rows="3" required></textarea>
            </div>

            <div class="col-md-6">
              <label for="authorSelect" class="form-label fw-bold">Author</label>
              <select v-model="bookData.author_id" id="authorSelect" class="form-select" required>
                <option value="" disabled>Select Author</option>
                <option v-for="author in authors" :key="author.id" :value="author.id">{{ author.name }}</option>
              </select>
            </div>

            <div class="col-md-6">
              <label for="genreSelect" class="form-label fw-bold">Genre</label>
              <select v-model="bookData.genre_id" id="genreSelect" class="form-select" required>
                <option value="" disabled>Select Genre</option>
                <option v-for="genre in genres" :key="genre.id" :value="genre.id">{{ genre.name }}</option>
              </select>
            </div>

            <div class="col-md-6">
              <label for="publishedYear" class="form-label fw-bold">Published Year</label>
              <input v-model="bookData.published_date" type="date" class="form-control" id="publishedYear" required />
            </div>

            <div class="col-md-6">
              <label for="bookPages" class="form-label fw-bold">Number of Pages</label>
              <input v-model.number="bookData.pages" type="number" class="form-control" id="bookPages" min="1" required />
            </div>

            <div class="col-12 d-flex justify-content-end gap-2 mt-4">
              <button type="button" class="btn btn-outline-secondary" @click="$router.push('/admin/books')">Cancel</button>
              <button type="submit" class="btn btn-primary" :disabled="isSubmitting">
                <span v-if="isSubmitting" class="spinner-border spinner-border-sm me-2" role="status" aria-hidden="true"></span>
                Create Book
              </button>
            </div>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

type Author = { id: number; name: string }
type Genre = { id: number; name: string }
type BookForm = {
  name: string
  description: string
  author_id: number | '' // select başlangıcı için '' tutuyoruz
  genre_id: number | ''
  published_date: string // YYYY-MM-DD
  pages: number | null
}

export default defineComponent({
  name: 'CreateBookPage',

  // Options API ile birlikte setup sadece meta tanımı için kullanılıyor.
  setup() {
    definePageMeta({ layout: 'sidebar' })
    return {}
  },

  data() {
    return {
      isSubmitting: false as boolean,
      pending: true as boolean,
      errorMsg: '' as string,
      authors: [] as Author[],
      genres: [] as Genre[],
      bookData: {
        name: '',
        description: '',
        author_id: '',
        genre_id: '',
        published_date: '',
        pages: null
      } as BookForm
    }
  },

  mounted() {
    this.fetchDataForForm()
  },

  methods: {
    async fetchDataForForm() {
      try {
        const token = localStorage.getItem('access_token')
        const headers = token ? { Authorization: `Bearer ${token}` } : {}

        const [authorsRes, genresRes] = await Promise.all([
          $fetch<Author[]>('http://localhost:8080/api/authors', { headers }),
          $fetch<Genre[]>('http://localhost:8080/api/genres', { headers })
        ])

        this.authors = authorsRes
        this.genres = genresRes
        this.errorMsg = ''
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'Yazar ve tür listeleri alınırken bir hata oluştu.'
        }
      } finally {
        this.pending = false
      }
    },

    async createBook() {
      this.isSubmitting = true
      try {
        const token = localStorage.getItem('access_token')

        // YYYY-MM-DD -> DD.MM.YYYY
        const [year, month, day] = (this.bookData.published_date || '').split('-')
        const formattedDate = day && month && year ? `${day}.${month}.${year}` : ''

        const payload = {
          name: this.bookData.name,
          description: this.bookData.description,
          author_id: this.bookData.author_id,
          published_year: formattedDate,
          genre_id: this.bookData.genre_id,
          pages: this.bookData.pages
        }

        await $fetch('http://localhost:8080/api/books', {
          method: 'POST',
          headers: token
            ? {
                Authorization: `Bearer ${token}`,
                'Content-Type': 'application/json'
              }
            : {},
          body: payload
        })

        alert('Kitap başarıyla oluşturuldu!')
        this.$router.push('/admin/books')
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'Kitap oluşturulurken bir hata oluştu.'
        }
      } finally {
        this.isSubmitting = false
      }
    }
  }
})
</script>

<style scoped>
@import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
</style>
