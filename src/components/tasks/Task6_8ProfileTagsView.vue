<script setup lang="ts">
defineProps<{
  profile: { name: string; role: string }
  tags: string[]
}>()
</script>

<template>
  <article class="card">
    <h3>{{ profile.name }}</h3>
    <p>{{ profile.role }}</p>
    <ul class="tag-list">
      <li v-for="tag in tags" :key="tag">{{ tag }}</li>
    </ul>
  </article>
</template>

<style scoped>
.card { padding: 16px; border-radius: 12px; background: #f8fafc; }
h3 { margin: 0 0 6px; }
p { margin: 0 0 10px; color: #475569; }
.tag-list { margin: 0; padding-left: 0; list-style: none; display: flex; gap: 8px; flex-wrap: wrap; }
li { padding: 6px 10px; border-radius: 999px; background: #dbeafe; color: #1d4ed8; font-size: 13px; }
</style>
