<script setup lang="ts">
defineProps<{ score: number; isActive: boolean }>()
</script>

<template>
  <article class="card">
    <h3>점수: {{ score }}</h3>
    <p>{{ isActive ? '활성 상태입니다.' : '비활성 상태입니다.' }}</p>
  </article>
</template>

<style scoped>
.card { padding: 16px; border-radius: 12px; background: #f8fafc; }
h3 { margin: 0 0 8px; }
p { margin: 0; color: #475569; }
</style>
