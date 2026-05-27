<script setup lang="ts">
defineProps<{
  title: string
  description: string
  level: string
}>()
</script>

<template>
  <article class="child-card">
    <h3>{{ title }}</h3>
    <p>{{ description }}</p>
    <span class="level">{{ level }}</span>
  </article>
</template>

<style scoped>
.child-card {
  padding: 16px;
  border-radius: 12px;
  background: #f8fafc;
}

.child-card h3 {
  margin: 0 0 8px;
}

.child-card p {
  margin: 0 0 10px;
  color: #475569;
}

.level {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 999px;
  background: #dbeafe;
  color: #1d4ed8;
  font-size: 13px;
}
</style>
