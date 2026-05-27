<script setup lang="ts">
defineProps<{ tags: string[] }>()
</script>

<template>
  <ul class="tag-list">
    <li v-for="tag in tags" :key="tag">{{ tag }}</li>
  </ul>
</template>

<style scoped>
.tag-list { margin: 0; padding-left: 0; list-style: none; display: flex; gap: 8px; flex-wrap: wrap; }
li { padding: 6px 10px; border-radius: 999px; background: #dbeafe; color: #1d4ed8; font-size: 13px; }
</style>
