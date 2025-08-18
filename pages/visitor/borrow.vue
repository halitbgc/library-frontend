<template>
  <div class="container py-5">
    <button class="btn btn-link text-decoration-none mb-3" @click="goBack">
      ← Go Back
    </button>
    <h3 class="mb-4">Borrow a Book</h3>

    <!-- Message -->
    <div v-if="message" :class="['alert', success ? 'alert-success' : 'alert-danger']">
      {{ message }}
    </div>

    <!-- Form -->
    <form @submit.prevent="submitBorrow">
      <!-- Book Selection -->
      <div class="mb-3">
        <label class="form-label">Select Book</label>
        <select v-model="selectedBookId" class="form-select" required>
          <option disabled value="">Please select a book</option>
          <option v-for="book in books" :key="book.id" :value="book.id">
            {{ book.name }} — {{ book.author?.name || 'No Author' }}
          </option>
        </select>
      </div>

      <!-- Due Date -->
      <div class="mb-3">
        <label class="form-label">Due Date (within 14 days)</label>
        <input
          type="date"
          v-model="dueDate"
          class="form-control"
          :min="today"
          :max="maxDueDate"
          required
        />
        <small class="text-muted">Can be selected up to {{ maxDueDateReadable }}.</small>
      </div>

      <button class="btn btn-success" :disabled="pending">Borrow</button>
    </form>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

type Author = { id: number; name: string }
type Book    = { id: number; name: string; author?: Author | null }

export default defineComponent({
  name: 'BorrowBookPage',

  data() {
    const todayDate = new Date()
    const maxDate = new Date()
    maxDate.setDate(todayDate.getDate() + 14)

    const formatDate = (d: Date) => d.toISOString().split('T')[0]
    const formatReadable = (d: Date) => d.toLocaleDateString('en-US')

    return {
      // ui state
      pending: false as boolean,
      message: '' as string,
      success: false as boolean,

      // lists & form
      books: [] as Book[],
      selectedBookId: '' as string | number,
      dueDate: '' as string,

      // date constraints
      today: formatDate(todayDate),
      maxDueDate: formatDate(maxDate),
      maxDueDateReadable: formatReadable(maxDate)
    }
  },

  mounted() {
    // sadece client'ta localStorage erişilebilir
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
        this.message = ''
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.success = false
          this.message = err?.response?._data?.message || 'Failed to load books.'
        }
      } finally {
        this.pending = false
      }
    },

    async submitBorrow() {
      if (!this.selectedBookId || !this.dueDate) return
      this.pending = true
      try {
        const token = process.client ? localStorage.getItem('access_token') : null
        const headers = token ? { Authorization: `Bearer ${token}` } : {}

        await $fetch('http://localhost:8080/api/loans', {
          method: 'POST',
          headers,
          body: {
            book_id: this.selectedBookId,
            due_date: this.dueDate
          }
        })

        this.success = true
        this.message = 'Loan request sent successfully.'
        this.selectedBookId = ''
        this.dueDate = ''
      } catch (err: any) {
        if (err?.response?.status === 401) {
          this.$router.push('/login')
        } else {
          this.success = false
          this.message = err?.response?._data?.message || 'Operation failed.'
        }
      } finally {
        this.pending = false
      }
    },

    goBack() {
      this.$router.back()
    }
  }
})
</script>
