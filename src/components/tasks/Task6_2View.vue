<script setup lang="ts">
import Task6_2ChildView from './Task6_2ChildView.vue'
</script>

<template>
  <section class="task-card">
    <h2>Task 6-2. 문자열 props 여러 개</h2>
    <p>이번에는 제목과 설명을 같이 넘깁니다.</p>
    <Task6_2ChildView title="학습 카드" description="부모가 자식에게 두 개의 문자열 값을 전달합니다." />
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
</style>
