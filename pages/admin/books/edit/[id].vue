<template>
  <div>
    <header class="d-flex align-items-center justify-content-between pb-3 mb-4 border-bottom">
      <div>
        <h2 class="h4 mb-0 fw-bold">Edit Book</h2>
        <small class="text-muted">Update the book information.</small>
      </div>
      <NuxtLink to="/admin/books" class="btn btn-outline-secondary">
        <i class="bi bi-arrow-left me-1"></i> Go Back
      </NuxtLink>
    </header>

    <div v-if="pending" class="d-flex justify-content-center align-items-center py-5">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Loading...</span>
      </div>
      <p class="ms-3 text-muted">Loading book information, please wait...</p>
    </div>

    <div v-else-if="errorMsg" class="alert alert-danger text-center shadow-sm" role="alert">
      <strong>Error!</strong> {{ errorMsg }}
    </div>

    <div v-else class="card shadow-sm border-0">
      <div class="card-body p-4">
        <form @submit.prevent="updateBook">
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
              <input v-model="bookData.published_year" type="date" class="form-control" id="published_year" required />
            </div>

            <div class="col-md-6">
              <label for="bookPages" class="form-label fw-bold">Number of Pages</label>
              <input v-model.number="bookData.pages" type="number" class="form-control" id="bookPages" min="1" required />
            </div>

            <div class="col-md-6">
              <label class="form-label">Created At</label>
              <input v-model="bookData.created_at" type="text" class="form-control" disabled />
            </div>

            <div class="col-md-6">
              <label class="form-label">Updated At</label>
              <input v-model="bookData.updated_at" type="text" class="form-control" disabled />
            </div>

            <div class="col-12 d-flex justify-content-end gap-2 mt-4">
              <button type="button" class="btn btn-outline-secondary" @click="$router.push('/admin/books')">Cancel</button>
              <button type="submit" class="btn btn-primary" :disabled="isSubmitting">
                <span v-if="isSubmitting" class="spinner-border spinner-border-sm me-2" role="status" aria-hidden="true"></span>
                Update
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
type Genre  = { id: number; name: string }

type BookForm = {
  name: string
  description: string
  author_id: number | ''
  published_year: string   // YYYY-MM-DD (input türü için)
  genre_id: number | ''
  pages: number | null
  created_at: string
  updated_at: string
}

export default defineComponent({
  name: 'EditBookPage',

  // Sadece meta için setup kullanımı (Options API ile birlikte kullanılabilir)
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
        published_year: '',
        genre_id: '',
        pages: null,
        created_at: '',
        updated_at: ''
      } as BookForm
    }
  },

  mounted() {
    this.fetchInitialData()
  },

  methods: {
    /**
     * "12.01.2004" -> "2004-01-12"
     */
    formatDateForInput(dateStr: string): string {
      if (!dateStr) return ''
      const parts = dateStr.split('.')
      if (parts.length === 3) {
        const [day, month, year] = parts
        return `${year}-${month}-${day}`
      }
      return dateStr
    },

    /**
     * "2004-01-12" -> "12.01.2004"
     */
    formatDateForAPI(dateStr: string): string {
      if (!dateStr) return ''
      const parts = dateStr.split('-')
      if (parts.length === 3) {
        const [year, month, day] = parts
        return `${day}.${month}.${year}`
      }
      return dateStr
    },

    async fetchInitialData() {
      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}
        const bookId = this.$route.params.id

        const [bookRes, authorsRes, genresRes] = await Promise.all([
          $fetch<any>(`http://localhost:8080/api/books/${bookId}`, { headers }),
          $fetch<Author[]>('http://localhost:8080/api/authors', { headers }),
          $fetch<Genre[]>('http://localhost:8080/api/genres', { headers })
        ])
        
        const book = bookRes.data 

        this.bookData.name = book.name
        this.bookData.description = book.description
        this.bookData.author_id = book.author_id
        this.bookData.genre_id = book.genre_id
        this.bookData.pages = book.pages

        // input için tarih formatı
        this.bookData.published_year = this.formatDateForInput(book.published_year)

        // bilgi amaçlı alanlar
        this.bookData.created_at = new Date(book.created_at).toLocaleString()
        this.bookData.updated_at = new Date(book.updated_at).toLocaleString()

        this.authors = authorsRes
        this.genres  = genresRes
        this.errorMsg = ''
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'Veriler alınırken bir hata oluştu.'
        }
      } finally {
        this.pending = false
      }
    },

    async updateBook() {
      this.isSubmitting = true
      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token
          ? { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' }
          : {}

        const payload = {
          name: this.bookData.name,
          description: this.bookData.description,
          author_id: this.bookData.author_id,
          published_year: this.formatDateForAPI(this.bookData.published_year),
          genre_id: this.bookData.genre_id,
          pages: this.bookData.pages
        }

        await $fetch(`http://localhost:8080/api/books/${this.$route.params.id}`, {
          method: 'PUT',
          headers,
          body: payload
        })

        alert('Kitap başarıyla güncellendi!')
        this.$router.push('/admin/books')
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'Kitap güncellenirken bir hata oluştu.'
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
