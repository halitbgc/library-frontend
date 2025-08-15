<template>
  <div class="container d-flex justify-content-center align-items-center vh-100">
    <div class="card p-4 shadow" style="max-width: 400px; width: 100%;">
      <h2 class="card-title text-center mb-4">Kayıt Ol</h2>
      
      <div v-if="message" :class="{'alert-success': success, 'alert-danger': !success}" class="alert text-center">
        {{ message }}
      </div>

      <form @submit.prevent="register">
        <div class="mb-3">
          <label for="name" class="form-label">Ad</label>
          <input v-model="name" type="text" class="form-control" id="name" required>
        </div>
        <div class="mb-3">
          <label for="surname" class="form-label">Soyad</label>
          <input v-model="surname" type="text" class="form-control" id="surname" required>
        </div>
        <div class="mb-3">
          <label for="birthday" class="form-label">Doğum Tarihi</label>
          <input v-model="birthday" type="date" class="form-control" id="birthday" required>
        </div>
        <div class="mb-3">
          <label for="email" class="form-label">E-posta</label>
          <input v-model="email" type="email" class="form-control" id="email" required>
        </div>
        <div class="mb-3">
          <label for="password" class="form-label">Şifre</label>
          <input v-model="password" type="password" class="form-control" id="password" required>
        </div>
        <div class="mb-3">
          <label for="passwordConfirmation" class="form-label">Şifre (Tekrar)</label>
          <input v-model="passwordConfirmation" type="password" class="form-control" id="passwordConfirmation" required>
        </div>
        <button type="submit" class="btn btn-primary w-100 mb-3">Kayıt Ol</button>
      </form>

      <div class="text-center mt-3">
        <button @click="router.push('/login')" class="btn btn-link">Zaten hesabın var mı? Giriş yap</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const name = ref('')
const surname = ref('')
const birthday = ref('')
const email = ref('')
const password = ref('')
const passwordConfirmation = ref('')
const message = ref('')
const success = ref(false)

const register = async () => {
  try {
    const { data, error } = await useFetch('http://localhost:8080/api/register', {
      method: 'POST',
      body: {
        name: name.value,
        surname: surname.value,
        birthday: birthday.value,
        email: email.value,
        password: password.value,
        password_confirmation: passwordConfirmation.value
      }
    })

    if (error.value) {
      success.value = false
      message.value = error.value.data?.message || 'Hata oluştu'
    } else {
      success.value = true
      message.value = 'Kayıt başarılı! Giriş sayfasına yönlendiriliyorsunuz...'
      setTimeout(() => {
        router.push('/login')
      }, 1200)
    }
  } catch (err) {
    success.value = false
    message.value = 'İstek hatası'
  }
}
</script>

<style scoped>
@import url("https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css");
</style>