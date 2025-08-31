<template>
  <button class="btn btn-outline-secondary" @click="emitRefresh">
    <i class="bi bi-arrow-clockwise me-1"></i> Refresh
  </button>
</template>

<script setup>
// Bu component'in dışarıya bir olay yayımlayacağını tanımlıyoruz
const emit = defineEmits(['refresh']);

const emitRefresh = () => {
  // refresh adında bir olayı (event) tetikliyoruz
  emit('refresh');
};
</script>