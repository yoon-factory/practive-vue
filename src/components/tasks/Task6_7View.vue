<script setup lang="ts">
import Task6_7TagsView from './Task6_7TagsView.vue'

const tags = ['Vue', 'TypeScript', 'Props']
</script>

<template>
  <section class="task-card">
    <h2>Task 6-7. 배열 props</h2>
    <p>목록 데이터도 자식에게 넘긴 뒤, 자식 내부에서 렌더링할 수 있습니다.</p>
    <Task6_7TagsView :tags="tags" />
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
</style>
