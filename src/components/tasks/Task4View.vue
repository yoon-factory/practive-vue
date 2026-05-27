<script setup lang="ts">
import { ref } from 'vue'

const isVisible = ref(true)

const toggleVisible = () => {
  isVisible.value = !isVisible.value
}
</script>

<template>
  <section class="task-card">
    <h2>Task 4. v-if</h2>
    <p>버튼을 누르면 안내 문장이 보였다가 사라집니다.</p>
    <button class="action-button" @click="toggleVisible">안내문 토글</button>
    <div v-if="isVisible" class="message-box">이 문장은 현재 보이는 상태입니다.</div>
  </section>
</template>

<style scoped>
.task-card {
  padding: 24px;
  border: 1px solid #d8dee9;
  border-radius: 16px;
  background: #ffffff;
}

.action-button {
  padding: 10px 16px;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  background: #eff6ff;
  cursor: pointer;
}

.message-box {
  margin-top: 16px;
  padding: 16px;
  border-radius: 12px;
  background: #ecfeff;
  color: #155e75;
}
</style>
