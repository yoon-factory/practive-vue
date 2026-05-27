<script setup lang="ts">
const emit = defineEmits<{
  increase: []
}>()

const sendIncrease = () => {
  emit('increase')
}
</script>

<template>
  <button class="action-button" @click="sendIncrease">자식 컴포넌트 버튼</button>
</template>

<style scoped>
.action-button {
  padding: 10px 16px;
  border: 1px solid #bfdbfe;
  border-radius: 10px;
  background: #dbeafe;
  cursor: pointer;
}
</style>
