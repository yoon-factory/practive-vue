<script setup lang="ts">
import { ref } from 'vue'
// 1. fruits 배열을 만드세요.
const fruits = ref<string[]>([])

// 2. 예시 값으로 '사과', '바나나', '포도'를 넣어보세요.
fruits.value.push('사과')
fruits.value.push('바나나')
fruits.value.push('포도12222')





</script>

<template>
  <section class="task-card">
    <h2>Task 5 Study. v-for</h2>
    <p>배열을 반복해서 목록을 만들어보세요.</p>
    <ul class="fruit-list">
      <li :key="index" v-for="(value, index) in fruits">
        <!-- 3. v-for 로 fruits 를 반복하세요. -->
         {{ value }}
        <!-- 4. :key 도 같이 넣어보세요. -->
      </li>
    </ul>
  </section>
</template>

<style scoped>
.task-card {
  padding: 24px;
  border: 1px solid #d8dee9;
  border-radius: 16px;
  background: #ffffff;
}

.fruit-list {
  margin: 16px 0 0;
  padding-left: 20px;
  color: #9a3412;
}
</style>
