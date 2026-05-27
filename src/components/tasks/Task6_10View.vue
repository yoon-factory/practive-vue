<script setup lang="ts">
import Task6_10ProfileView from './Task6_10ProfileView.vue'
import Task6_10TagsView from './Task6_10TagsView.vue'

const tags = ['props', '컴포넌트 조합', '집중 학습']
</script>

<template>
  <section class="task-card">
    <h2>Task 6-10. props 기반 작은 화면 조합</h2>
    <p>여러 자식 컴포넌트를 조합해도, 데이터 흐름은 여전히 부모에서 자식으로만 이동합니다.</p>
    <div class="grid">
      <Task6_10ProfileView name="최Props" role="컴포넌트 조합 연습 중" />
      <Task6_10TagsView :tags="tags" />
    </div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.grid { display: grid; gap: 16px; }
</style>
