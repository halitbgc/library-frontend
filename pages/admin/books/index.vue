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
      <RefreshButton @refresh="refresh" />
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
          <BookTable :data="books" @delete-book="deleteBook" />
        </div>
      </div>
    </div>

    <!-- Pagination Controls -->
    <nav v-if="lastPage > 1" class="d-flex justify-content-center mt-3">
      <ul class="pagination">
        <li class="page-item" :class="{ disabled: currentPage === 1 }">
          <button class="page-link" @click="changePage(currentPage - 1)">Previous</button>
        </li>

        <li
          v-for="page in lastPage"
          :key="page"
          class="page-item"
          :class="{ active: currentPage === page }"
        >
          <button class="page-link" @click="changePage(page)">{{ page }}</button>
        </li>

        <li class="page-item" :class="{ disabled: currentPage === lastPage }">
          <button class="page-link" @click="changePage(currentPage + 1)">Next</button>
        </li>
      </ul>
    </nav>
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

  setup() {
    definePageMeta({ layout: 'sidebar' })
    return {}
  },

  data() {
    return {
      books: [] as Book[],
      pending: true as boolean,
      errorMsg: '' as string,
      currentPage: 1 as number,
      lastPage: 1 as number
    }
  },

  mounted() {
    this.fetchBooks()
  },

  methods: {
    async fetchBooks(page = 1) {
      this.pending = true
      try {
        const response = await this.$api.get(`/books?page=${page}`)

        this.books = response.data.data
        this.currentPage = response.data.meta.current_page
        this.lastPage = response.data.meta.last_page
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
      this.fetchBooks(this.currentPage)
    },

    changePage(page: number) {
      if (page >= 1 && page <= this.lastPage) {
        this.fetchBooks(page)
      }
    },

    createBook() {
      navigateTo('/admin/books/create')
    },

    async deleteBook(id: number) {
      try {
        // Confirmation popup
        const result = await this.$swal.fire({
          title: 'Are you sure?',
          text: 'Do you really want to delete this book? This action cannot be undone.',
          icon: 'warning',
          showCancelButton: true,
          confirmButtonText: 'Yes, Delete',
          cancelButtonText: 'Cancel'
        });

        // If user cancels
        if (!result.isConfirmed) return;

        // API request
        await this.$api.delete(`/books/${id}`);

        // Success popup
        await this.$swal.fire({
          title: 'Deleted!',
          text: 'The book has been deleted successfully.',
          icon: 'success',
          confirmButtonText: 'OK'
        });

        this.refresh();
      } catch (err: any) {
        if (err?.response?.status === 401) {
          navigateTo('/login');
        } else {
          const errorMessage = err?.response?.data?.message || 'An error occurred while deleting the book.';
          this.$swal.fire({
            title: 'Error!',
            text: errorMessage,
            icon: 'error',
            confirmButtonText: 'OK'
          });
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
