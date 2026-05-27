<script setup lang="ts">
// 1. ref 를 vue 에서 import 하세요.
import { ref } from 'vue';

// 2. message 상태를 만들고 '안녕하세요, Vue!' 문자열을 넣으세요.
const message = ref('안녕하세요');

</script>

<template>
  <section class="task-card">
    <h2>Task 1 Study. ref 와 화면 출력</h2>
    <p>힌트를 보고 직접 상태를 만들어 화면에 출력해보세요.</p>
    <div class="result-box">
      <!-- 3. message 상태를 {{ }} 로 출력하세요. -->
      {{ message }}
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

.result-box {
  margin-top: 16px;
  padding: 16px;
  border-radius: 12px;
  background: #fff7ed;
  color: #9a3412;
  min-height: 60px;
}
</style>
