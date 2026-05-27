<script setup lang="ts">
defineProps<{ label: string; value: string }>()
</script>

<template>
  <article class="metric">
    <span>{{ label }}</span>
    <strong>{{ value }}</strong>
  </article>
</template>

<style scoped>
.metric { padding: 16px; border-radius: 12px; background: #f8fafc; display: grid; gap: 6px; }
span { color: #64748b; font-size: 13px; }
strong { font-size: 22px; }
</style>
