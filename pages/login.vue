<template>
  <div class="container d-flex justify-content-center align-items-center vh-100">
    <div class="card p-4 shadow" style="max-width: 400px; width: 100%;">
      <h2 class="card-title text-center mb-4">Giriş Yap</h2>

      <div v-if="message" class="alert mt-3" :class="success ? 'alert-success' : 'alert-danger'">
        {{ message }}
      </div>

      <form @submit.prevent="login">
        <div class="mb-3">
          <label for="email" class="form-label">E-posta</label>
          <input v-model="email" type="email" class="form-control" id="email" required />
        </div>
        <div class="mb-3">
          <label for="password" class="form-label">Şifre</label>
          <input v-model="password" type="password" class="form-control" id="password" required />
        </div>
        <button type="submit" class="btn btn-success w-100 mb-3">Giriş Yap</button>
      </form>

      <div class="text-center mt-3">
        <button @click="goToRegister" class="btn btn-link">Hesabın yok mu? Kayıt ol</button>
      </div>
    </div>
  </div>
</template>

<script>
import { useRouter } from 'vue-router'

export default {
  data() {
    return {
      email: '',
      password: '',
      message: '',
      success: false,
      router: useRouter()
    }
  },
  methods: {
    async login() {
      try {
        const response = await this.$api.post('/login', {
          email: this.email,
          password: this.password
        })

        // Axios'ta başarılı yanıt verisi response.data içinde gelir
        const data = response.data;

        this.success = true
        this.message = 'Giriş başarılı!'

        localStorage.setItem('access_token', data.access_token)
        localStorage.setItem('token_type', data.token_type)
        localStorage.setItem('role', data.role)

        if (data.role === 'admin') {
          this.router.push('/admin')
        } else {
          this.router.push('/visitor/books')
        }
      } catch (error) {
        // Axios'ta hata yanıtları error.response içinde gelir
        this.success = false
        this.message = error.response?.data?.message || 'Giriş başarısız'
      }
    },
    goToRegister() {
      this.router.push('/register')
    }
  }
}
</script>