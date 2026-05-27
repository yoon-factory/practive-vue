<script setup lang="ts">
// 1. ref 를 import 하세요.
import { ref } from 'vue'

// 2. name 상태를 빈 문자열로 시작하게 만드세요.
const name = ref('')

</script>

<template>
  <section class="task-card">
    <h2>Task 3 Study. v-model</h2>
    <p>입력창과 상태를 연결해보세요.</p>
    <input
      class="name-input"
      v-model="name"
      placeholder="이름을 입력하세요"
    />
    <div class="result-box">
      <!-- 3. input 에 v-model 을 연결하세요. -->
      <!-- 4. name 상태를 출력하세요. -->
      입력한 이름: {{ name }}
    </div>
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
  background: #fff7ed;
  color: #9a3412;
}
</style>
