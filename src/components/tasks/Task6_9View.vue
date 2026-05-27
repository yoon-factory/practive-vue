<script setup lang="ts">
import Task6_9MetricView from './Task6_9MetricView.vue'
</script>

<template>
  <section class="task-card">
    <h2>Task 6-9. 여러 자식에 서로 다른 props 전달</h2>
    <p>부모는 여러 자식을 배치하고, 각 자식마다 다른 값을 넘길 수 있습니다.</p>
    <div class="grid">
      <Task6_9MetricView label="완료 과제" value="12개" />
      <Task6_9MetricView label="오늘 공부 시간" value="90분" />
      <Task6_9MetricView label="현재 주제" value="Props" />
    </div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.grid { display: grid; gap: 16px; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); }
</style>
