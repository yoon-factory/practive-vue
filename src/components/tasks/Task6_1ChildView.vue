<script setup lang="ts">
defineProps<{ title: string }>()
</script>

<template>
  <article class="card"><h3>{{ title }}</h3></article>
</template>

<style scoped>
.card { padding: 16px; border-radius: 12px; background: #f8fafc; }
h3 { margin: 0; }
</style>
