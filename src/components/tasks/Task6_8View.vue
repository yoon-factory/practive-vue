<script setup lang="ts">
import Task6_8ProfileTagsView from './Task6_8ProfileTagsView.vue'

const profile = { name: '박프로', role: '컴포넌트 조합 연습' }
const tags = ['객체 props', '배열 props', '조합']
</script>

<template>
  <section class="task-card">
    <h2>Task 6-8. 객체와 배열 props 조합</h2>
    <p>하나의 자식 컴포넌트가 여러 종류의 props 를 동시에 받을 수 있습니다.</p>
    <Task6_8ProfileTagsView :profile="profile" :tags="tags" />
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
</style>
