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
        <button @click="router.push('/register')" class="btn btn-link">Hesabın yok mu? Kayıt ol</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const email = ref('')
const password = ref('')
const message = ref('')
const success = ref(false)
const router = useRouter()

const login = async () => {
  try {
    const { data, error } = await useFetch('http://localhost:8080/api/login', {
      method: 'POST',
      body: {
        email: email.value,
        password: password.value
      }
    })

    if (error.value) {
      success.value = false
      message.value = error.value?.data?.message || 'Giriş başarısız'
    } else {
      success.value = true
      message.value = 'Giriş başarılı!'

      // Token ve kullanıcı rolünü localStorage'a kaydet
      localStorage.setItem('access_token', data.value.access_token)
      localStorage.setItem('token_type', data.value.token_type)
      localStorage.setItem('role', data.value.role)

      // Örnek: admin paneline yönlendirme (rol'e göre)
      if (data.value.role === 'admin') {
        router.push('/admin')
      } else {
        router.push('/visitor/books')
      }
    }
  } catch (err) {
    success.value = false
    message.value = 'Bir hata oluştu'
  }
}
</script>

<style scoped>
@import url("https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css");
</style>