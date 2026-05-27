<script setup lang="ts">
import Task6_3ChildView from './Task6_3ChildView.vue'
</script>

<template>
  <section class="task-card">
    <h2>Task 6-3. 숫자와 불리언 props</h2>
    <p>문자열 외의 타입도 props 로 전달할 수 있습니다.</p>
    <Task6_3ChildView :score="87" :is-active="true" />
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
</style>
