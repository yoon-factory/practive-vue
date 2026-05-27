<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)

const increase = () => {
  count.value++
}
</script>

<template>
  <section class="task-card">
    <h2>Task 2. 클릭 이벤트</h2>
    <p>버튼을 누르면 숫자가 증가합니다.</p>
    <div class="result-box">현재 숫자: {{ count }}</div>
    <button class="action-button" @click="increase">증가</button>
  </section>
</template>

<style scoped>
.task-card {
  padding: 24px;
  border: 1px solid #d8dee9;
  border-radius: 16px;
  background: #ffffff;
}

.result-box {
  margin: 16px 0;
  padding: 16px;
  border-radius: 12px;
  background: #f8fafc;
  font-weight: 700;
}

.action-button {
  padding: 10px 16px;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  background: #eff6ff;
  cursor: pointer;
}
</style>
