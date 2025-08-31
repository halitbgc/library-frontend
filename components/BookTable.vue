<template>
  <table class="table table-hover align-middle mb-0">
    <thead class="table-light">
      <tr>
        <!-- Burada data[0] ile çalışmanız doğru ancak veri gelene kadar hata verebilir. -->
        <!-- Alternatif olarak, eğer API'den gelen verinin anahtar adları sabitse manuel de yazabilirsiniz. -->
        <th v-for="(value, key) in data[0]" :key="key">{{ key }}</th>
        <th>İşlemler</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(item, index) in data" :key="index">
        <td v-for="(value, key) in item" :key="key">{{ value }}</td>
        <td>
          <div class="d-flex gap-2">
            <!-- NuxtLink içindeki book.id yerine item.id kullanın -->
            <NuxtLink :to="`/admin/books/edit/${item.id}`" class="btn btn-sm btn-warning">
              <i class="bi bi-pencil"></i>
            </NuxtLink>
            <!-- @click olayında book.id yerine item.id kullanın ve olayı yollayın -->
            <button class="btn btn-sm btn-danger" @click="$emit('delete-book', item.id)">
              <i class="bi bi-trash"></i>
            </button>
          </div>
        </td>
      </tr>
    </tbody>
  </table>
</template>

<script setup>
// Component'in yayımlayacağı olayları (events) belirtiyoruz
const emit = defineEmits(['delete-book']);

// Dışarıdan alınacak prop'ları tanımlıyoruz
defineProps({
  title: {
    type: String,
    required: true
  },
  data: {
    type: Array,
    required: true
  }
});
</script>
