<script setup lang="ts">
defineProps<{ title: string; description: string }>()
</script>

<template>
  <article class="card">
    <h3>{{ title }}</h3>
    <p>{{ description }}</p>
  </article>
</template>

<style scoped>
.card { padding: 16px; border-radius: 12px; background: #f8fafc; }
h3 { margin: 0 0 8px; }
p { margin: 0; color: #475569; }
</style>
