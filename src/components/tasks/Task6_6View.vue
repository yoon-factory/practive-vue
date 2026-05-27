<script setup lang="ts">
import Task6_6ProfileView from './Task6_6ProfileView.vue'

const profile = {
  name: '김뷰',
  role: '프론트엔드 학습자',
  intro: 'props 를 집중적으로 공부하고 있습니다.',
}
</script>

<template>
  <section class="task-card">
    <h2>Task 6-6. 객체 props</h2>
    <p>관련된 값을 하나의 객체로 묶어서 자식에게 전달할 수 있습니다.</p>
    <Task6_6ProfileView :profile="profile" />
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
</style>
