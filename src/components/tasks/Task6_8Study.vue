<script setup lang="ts">
// 1. 자식 컴포넌트를 import 하세요.
//    가져올 파일 이름: Task6_8ProfileTagsStudy.vue
// 2. 객체 하나와 배열 하나를 부모에서 준비하세요.
// 3. 두 값을 같은 자식 컴포넌트에 동시에 넘겨보세요.
</script>

<template>
  <section class="task-card">
    <h2>Task 6-8 Study</h2>
    <p>객체와 배열을 같이 넘기는 연습입니다.</p>
    <div class="study-box">여기에 자식 컴포넌트 태그를 작성</div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.study-box { padding: 16px; border: 1px dashed #fdba74; border-radius: 12px; background: #fff7ed; color: #9a3412; }
</style>
