<script setup lang="ts">
import { ref } from 'vue'
import Task7ChildView from './Task7ChildView.vue'

const count = ref(0)

const handleIncrease = () => {
  count.value++
}
</script>

<template>
  <section class="task-card">
    <h2>Task 7. emit</h2>
    <p>자식 컴포넌트가 이벤트를 올리고, 부모 컴포넌트가 그 이벤트를 받아 숫자를 바꿉니다.</p>
    <div class="result-box">부모 숫자: {{ count }}</div>
    <Task7ChildView @increase="handleIncrease" />
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.result-box { margin: 16px 0; padding: 16px; border-radius: 12px; background: #eff6ff; color: #1d4ed8; font-weight: 700; }
</style>
