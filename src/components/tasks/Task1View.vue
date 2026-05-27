<script setup lang="ts">
import { ref } from 'vue'

const message = ref('안녕하세요, Vue!')
</script>

<template>
  <section class="task-card">
    <h2>Task 1. ref 와 화면 출력</h2>
    <p>아래 문장은 `ref` 값을 화면에 출력한 결과입니다.</p>
    <div class="result-box">{{ message }}</div>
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
  margin-top: 16px;
  padding: 16px;
  border-radius: 12px;
  background: #f8fafc;
  font-size: 20px;
  font-weight: 700;
}
</style>
