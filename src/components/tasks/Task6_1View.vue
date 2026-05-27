<script setup lang="ts">
import Task6_1ChildView from './Task6_1ChildView.vue'
</script>

<template>
  <section class="task-card">
    <h2>Task 6-1. 문자열 props 1개</h2>
    <p>가장 단순한 props 전달입니다. 부모가 제목 문자열 하나를 자식에게 넘깁니다.</p>
    <Task6_1ChildView title="Vue props 시작하기" />
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
</style>
