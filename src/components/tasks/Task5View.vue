<script setup lang="ts">
const fruits = ['사과', '바나나', '포도']
</script>

<template>
  <section class="task-card">
    <h2>Task 5. v-for</h2>
    <p>배열을 반복해서 목록을 만듭니다.</p>
    <ul class="fruit-list">
      <li v-for="fruit in fruits" :key="fruit">{{ fruit }}</li>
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
}

.fruit-list li + li {
  margin-top: 8px;
}
</style>
