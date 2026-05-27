<script setup lang="ts">
defineProps<{
  profile: {
    name: string
    role: string
    intro: string
  }
}>()
</script>

<template>
  <article class="card">
    <h3>{{ profile.name }}</h3>
    <strong>{{ profile.role }}</strong>
    <p>{{ profile.intro }}</p>
  </article>
</template>

<style scoped>
.card { padding: 16px; border-radius: 12px; background: #f8fafc; }
h3 { margin: 0 0 6px; }
strong { display: block; margin-bottom: 8px; color: #1d4ed8; }
p { margin: 0; color: #475569; }
</style>
