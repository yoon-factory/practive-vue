<script setup lang="ts">
// 1. 자식 컴포넌트를 import 하세요.
//    가져올 파일 이름: Task6_4BadgeStudy.vue
// 2. 같은 자식 컴포넌트를 여러 번 써보세요.
// 3. status 값을 다르게 넘겨보세요.
</script>

<template>
  <section class="task-card">
    <h2>Task 6-4 Study</h2>
    <p>상태 props 값을 바꿔서 다른 결과를 만들어보세요.</p>
    <div class="study-box">여기에 자식 컴포넌트 태그들을 작성</div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.study-box { padding: 16px; border: 1px dashed #fdba74; border-radius: 12px; background: #fff7ed; color: #9a3412; }
</style>
