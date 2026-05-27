<script setup lang="ts">
import Task6CardView from './Task6CardView.vue'
</script>

<template>
  <section class="task-card">
    <h2>Task 6. props</h2>
    <p>부모 컴포넌트가 자식 컴포넌트에 `title`, `description`, `level` 값을 전달합니다.</p>

    <div class="card-grid">
      <Task6CardView
        title="Vue 입문"
        description="ref 와 템플릿 출력 연습"
        level="쉬움"
      />
      <Task6CardView
        title="Vue 응용"
        description="컴포넌트 데이터 전달 이해"
        level="보통"
      />
    </div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.card-grid { display: grid; gap: 16px; margin-top: 16px; }
</style>
