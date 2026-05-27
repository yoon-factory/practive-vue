<script setup lang="ts">
const props = defineProps<{ status: 'success' | 'warning' | 'error' }>()

const textMap = {
  success: '정상',
  warning: '주의',
  error: '오류',
}
</script>

<template>
  <span :class="['badge', status]">{{ textMap[props.status] }}</span>
</template>

<style scoped>
.badge { display: inline-block; padding: 6px 12px; border-radius: 999px; font-size: 13px; font-weight: 700; }
.success { background: #dcfce7; color: #166534; }
.warning { background: #fef3c7; color: #92400e; }
.error { background: #fee2e2; color: #991b1b; }
</style>
