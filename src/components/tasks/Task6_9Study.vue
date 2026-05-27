<script setup lang="ts">
// 1. 자식 컴포넌트를 import 하세요.
//    가져올 파일 이름: Task6_9MetricStudy.vue
// 2. 같은 자식 컴포넌트를 세 번 정도 배치해보세요.
// 3. 각 자식마다 다른 props 값을 넘겨보세요.
</script>

<template>
  <section class="task-card">
    <h2>Task 6-9 Study</h2>
    <p>부모가 여러 자식에게 서로 다른 값을 전달하는 연습입니다.</p>
    <div class="study-box">여기에 여러 개의 자식 컴포넌트 태그를 작성</div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.study-box { padding: 16px; border: 1px dashed #fdba74; border-radius: 12px; background: #fff7ed; color: #9a3412; }
</style>
