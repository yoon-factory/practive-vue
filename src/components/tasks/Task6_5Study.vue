<script setup lang="ts">
// 1. 자식 컴포넌트를 import 하세요.
//    가져올 파일 이름: Task6_5CardStudy.vue
// 2. 같은 자식 컴포넌트 태그를 두 번 작성하세요.
// 3. 두 태그의 props 값을 서로 다르게 넣어보세요.
</script>

<template>
  <section class="task-card">
    <h2>Task 6-5 Study</h2>
    <p>재사용의 핵심은 구조는 같고 props 값만 다르다는 점입니다.</p>
    <div class="study-box">여기에 두 개의 자식 컴포넌트 태그를 작성</div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.study-box { padding: 16px; border: 1px dashed #fdba74; border-radius: 12px; background: #fff7ed; color: #9a3412; }
</style>
