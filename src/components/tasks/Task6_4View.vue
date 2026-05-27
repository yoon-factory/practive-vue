<script setup lang="ts">
import Task6_4BadgeView from './Task6_4BadgeView.vue'
</script>

<template>
  <section class="task-card">
    <h2>Task 6-4. props 기반 상태 표현</h2>
    <p>같은 자식 컴포넌트라도 props 값에 따라 문구와 스타일이 달라질 수 있습니다.</p>
    <div class="badge-row">
      <Task6_4BadgeView status="success" />
      <Task6_4BadgeView status="warning" />
      <Task6_4BadgeView status="error" />
    </div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.badge-row { display: flex; gap: 10px; flex-wrap: wrap; }
</style>
