<template>
  <div class="container my-5">
    <div v-if="pending" class="d-flex justify-content-center align-items-center" style="min-height: 300px;">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Loading...</span>
      </div>
      <p class="ms-3 text-muted">Loading book...</p>
    </div>

    <div v-else-if="errorMsg" class="alert alert-danger shadow-sm" role="alert">
      <strong>Error!</strong> {{ errorMsg }}
    </div>

    <div v-else-if="book" class="card shadow-lg border-0 rounded-3">
      <div class="card-body p-4 p-md-5">
        <h2 class="card-title fw-bold mb-3 text-primary">{{ book.name }}</h2>
        <hr class="my-4" />

        <div class="d-flex flex-column gap-3">
          <div class="d-flex align-items-center">
            <i class="bi bi-person-circle fs-5 text-secondary me-3"></i>
            <div>
              <p class="mb-0 text fw-bold">Author:</p>
              <p class="lead mb-0">{{ book.author }}</p>
            </div>
          </div>

          <div class="d-flex align-items-center">
            <i class="bi bi-bookmark fs-5 text-secondary me-3"></i>
            <div>
              <p class="mb-0 text fw-bold">Genre:</p>
              <p class="lead mb-0">{{ book.genre }}</p>
            </div>
          </div>

          <div class="d-flex align-items-center">
            <i class="bi bi-calendar-event fs-5 text-secondary me-3"></i>
            <div>
              <p class="mb-0 text fw-bold">Published Year:</p>
              <p class="lead mb-0">{{ book.published_year }}</p>
            </div>
          </div>
        </div>

        <div class="mt-4">
          <h5 class="fw-bold text-dark">Description:</h5>
          <p class="card-text text-muted">{{ book.description }}</p>
        </div>

        <div class="mt-5 d-flex gap-3 align-items-center">
          <button @click="borrowBook(book.id)" class="btn btn-primary" :disabled="borrowing">
            <span v-if="borrowing" class="spinner-border spinner-border-sm me-2" role="status" aria-hidden="true"></span>
            {{ borrowing ? 'Sending Request...' : 'Borrow This Book' }}
          </button>
          <button @click="$router.back()" class="btn btn-outline-primary">Back</button>
        </div>

        <div v-if="borrowMessage" class="mt-3 alert" :class="{'alert-success': borrowSuccess, 'alert-danger': !borrowSuccess}">
          {{ borrowMessage }}
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  name: 'VisitorBookDetailPage',

  setup() {
    const router = useRouter();
    const { $api, $swal } = useNuxtApp(); // $swal'ı enjekte et
    return {
      router,
      $api,
      $swal // $swal'ı return et
    };
  },
  data() {
    return {
      book: null as Book,
      errorMsg: '' as string,
      pending: true as boolean,
      borrowing: false as boolean,
      borrowMessage: '' as string,
      borrowSuccess: false as boolean
    }
  },

  mounted() {
    this.fetchBookDetails()
  },

  methods: {
    async fetchBookDetails() {
      this.pending = true
      try {
        const id = this.$route.params.id
        const res = await this.$api.get(`books/${id}`)
        this.book = res.data.data
        this.errorMsg = ''
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.errorMsg = err?.response?._data?.message || 'An error occurred while fetching book details.'
        }
      } finally {
        this.pending = false
      }
    },

    // 14 gün sonrası YYYY-MM-DD
    calculateDueDate() {
      const today = new Date()
      const due = new Date(today.getTime() + 14 * 24 * 60 * 60 * 1000)
      const y = due.getFullYear()
      const m = String(due.getMonth() + 1).padStart(2, '0')
      const d = String(due.getDate()).padStart(2, '0')
      return `${y}-${m}-${d}`
    },

    // Yayın tarihini güvenli biçimde göster (örn: 1994, 22.09.1994, 1994-09-22)
    formatDate(input?: string) {
      if (!input) return '—'
      // Önce ISO tarih denenir
      const iso = Date.parse(input)
      if (!Number.isNaN(iso)) return new Date(iso).toLocaleDateString()
      // DD.MM.YYYY gibi ise direkt göster
      const match = input.match(/^(\d{2})\.(\d{2})\.(\d{4})$/)
      if (match) return input
      // Sadece yıl ise
      const year = input.match(/^\d{4}$/)
      if (year) return year[0]
      return input
    },

    async borrowBook(bookId: number) {
      this.borrowing = true;

      try {
      const dueDate = this.calculateDueDate();

      // Onay popup
      const result = await this.$swal.fire({
        title: 'Borrow Confirmation',
        text: `Are you sure you want to borrow this book? The due date is ${new Date(dueDate).toLocaleDateString()}.`,
        icon: 'warning',
        showCancelButton: true,
        confirmButtonText: 'Yes, Borrow',
        cancelButtonText: 'Cancel'
      });

      if (!result.isConfirmed) {
        this.borrowing = false;
        return;
      }

      // Token kontrolü
      const token = process.client ? localStorage.getItem('access_token') : null;
      if (!token) {
        this.$router.push('/login');
        return;
      }

      // API isteği
      await this.$api.post('/loans', { book_id: bookId, due_date: dueDate });

      // Başarı popup
      await this.$swal.fire('Başarılı!', 'Ödünç alma talebiniz başarıyla gönderildi.', 'success');

      // Loans sayfasına yönlendir
      this.$router.push('/visitor/loans');
    } catch (err: any) {
      const errorMessage = err?.response?.data?.message || 'İstek gönderilirken bir hata oluştu.';
      this.$swal.fire('Hata!', errorMessage, 'error');
    } finally {
      this.borrowing = false;
    }
  }
}
})
</script>

<style scoped>
@import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css");
</style>
