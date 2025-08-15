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
                <input v-model="bookData.name" type="text" class="form-control" id="bookName" required>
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
                <input v-model="bookData.published_year" type="date" class="form-control" id="published_year" required>
              </div>
  
              <div class="col-md-6">
                <label for="bookPages" class="form-label fw-bold">Number of Pages</label>
                <input v-model="bookData.pages" type="number" class="form-control" id="bookPages" min="1" required>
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
                <button type="button" class="btn btn-outline-secondary" @click="navigateTo('/admin/books')">Cancel</button>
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

  
  <script setup lang="ts">
  import { ref, onMounted } from 'vue'
  import { useRoute, useRouter } from 'vue-router'
  
  definePageMeta({ layout: 'sidebar' })
  
  const route = useRoute()
  const router = useRouter()
  const isSubmitting = ref(false)
  const pending = ref(true)
  const errorMsg = ref('')
  
  type Author = { id: number; name: string }
  type Genre = { id: number; name: string }
  
  // Yazar ve tür listeleri
  const authors = ref<Author[]>([])
  const genres = ref<Genre[]>([])
  
  // Form verileri
  const bookData = ref({
    name: '',
    description: '',
    author_id: '',
    published_year: '', // Tarih burada YYYY-MM-DD formatında tutulacak
    genre_id: '',
    pages: null as number | null,
    created_at: '',
    updated_at: ''
  })
  
  /**
   * API'den gelen DD.MM.YYYY formatındaki tarihi,
   * <input type="date"> için gerekli olan YYYY-MM-DD formatına çevirir.
   * @param dateStr "12.01.2004"
   * @returns "2004-01-12"
   */
  const formatDateForInput = (dateStr: string): string => {
    if (!dateStr) return '';
    const parts = dateStr.split('.');
    if (parts.length === 3) {
      const [day, month, year] = parts;
      return `${year}-${month}-${day}`;
    }
    return dateStr;
  }
  
  /**
   * Formdan gelen YYYY-MM-DD formatındaki tarihi,
   * API'nin beklediği DD.MM.YYYY formatına çevirir.
   * @param dateStr "2004-01-12"
   * @returns "12.01.2004"
   */
  const formatDateForAPI = (dateStr: string): string => {
    if (!dateStr) return '';
    const parts = dateStr.split('-');
    if (parts.length === 3) {
      const [year, month, day] = parts;
      return `${day}.${month}.${year}`;
    }
    return dateStr;
  }
  
  // Kitap, yazar ve tür bilgilerini API'den çekme
  const fetchInitialData = async () => {
    try {
      const token = localStorage.getItem('access_token')
      const headers = token ? { Authorization: `Bearer ${token}` } : {}
      const bookId = route.params.id
  
      const [bookRes, authorsRes, genresRes] = await Promise.all([
        $fetch<any>(`http://localhost:8080/api/books/${bookId}`, { headers }),
        $fetch<Author[]>('http://localhost:8080/api/authors', { headers }),
        $fetch<Genre[]>('http://localhost:8080/api/genres', { headers })
      ])
  
      // Kitap bilgilerini form alanlarına doldur
      bookData.value.name = bookRes.name
      bookData.value.description = bookRes.description
      bookData.value.author_id = bookRes.author_id
      bookData.value.genre_id = bookRes.genre_id
      bookData.value.pages = bookRes.pages
      
      // Tarih formatını input için uygun hale getir
      bookData.value.published_year = formatDateForInput(bookRes.published_year)
  
      // Bilgi amaçlı tarihleri doldurma
      bookData.value.created_at = new Date(bookRes.created_at).toLocaleString()
      bookData.value.updated_at = new Date(bookRes.updated_at).toLocaleString()
  
      authors.value = authorsRes
      genres.value = genresRes
    } catch (err: any) {
      if (err?.response?.status === 401) {
        router.push('/login')
      } else {
        errorMsg.value = err?.response?._data?.message || 'Veriler alınırken bir hata oluştu.'
      }
    } finally {
      pending.value = false
    }
  }
  
  onMounted(fetchInitialData)
  
  // Kitap güncelleme
  const updateBook = async () => {
    isSubmitting.value = true
    try {
      const token = localStorage.getItem('access_token')
      
      // Tarihi API formatına dönüştür
      const payload = {
        name: bookData.value.name,
        description: bookData.value.description,
        author_id: bookData.value.author_id,
        published_year: formatDateForAPI(bookData.value.published_year),
        genre_id: bookData.value.genre_id,
        pages: bookData.value.pages
      }
      
      await $fetch(`http://localhost:8080/api/books/${route.params.id}`, {
        method: 'PUT',
        headers: token ? { 
          Authorization: `Bearer ${token}`,
          'Content-Type': 'application/json' 
        } : {},
        body: payload
      })
  
      alert('Kitap başarıyla güncellendi!')
      router.push('/admin/books')
  
    } catch (err: any) {
      if (err?.response?.status === 401) {
        router.push('/login')
      } else {
        errorMsg.value = err?.response?._data?.message || 'Kitap güncellenirken bir hata oluştu.'
      }
    } finally {
      isSubmitting.value = false
    }
  }
  </script>
  
  <style scoped>
  @import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
  </style>