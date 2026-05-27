<script setup lang="ts">
import { ref } from 'vue'

const name = ref('')
</script>

<template>
  <section class="task-card">
    <h2>Task 3. v-model</h2>
    <p>입력한 값이 바로 아래에 반영됩니다.</p>
    <input v-model="name" class="name-input" placeholder="이름을 입력하세요" />
    <div class="result-box">입력한 이름: {{ name }}</div>
  </section>
</template>

<style scoped>
.task-card {
  padding: 24px;
  border: 1px solid #d8dee9;
  border-radius: 16px;
  background: #ffffff;
}

.name-input {
  width: 100%;
  max-width: 320px;
  padding: 10px 12px;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
}

.result-box {
  margin-top: 16px;
  padding: 16px;
  border-radius: 12px;
  background: #f8fafc;
}
</style>
