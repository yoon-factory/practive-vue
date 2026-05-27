<script setup lang="ts">
defineProps<{ name: string; role: string }>()
</script>

<template>
  <article class="profile">
    <h3>{{ name }}</h3>
    <p>{{ role }}</p>
  </article>
</template>

<style scoped>
.profile { padding: 16px; border-radius: 12px; background: #f8fafc; }
h3 { margin: 0 0 6px; }
p { margin: 0; color: #475569; }
</style>
