<script setup lang="ts">
// 1. 자식 컴포넌트를 import 하세요.
//    가져올 파일 이름: Task6_6ProfileStudy.vue
// 2. 부모에서 객체 하나를 준비하세요.
// 3. 그 객체를 자식에게 props 로 넘겨보세요.
</script>

<template>
  <section class="task-card">
    <h2>Task 6-6 Study</h2>
    <p>여러 관련 값을 하나의 객체로 묶어 전달해보세요.</p>
    <div class="study-box">여기에 객체 props 를 넘기는 자식 태그를 작성</div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.study-box { padding: 16px; border: 1px dashed #fdba74; border-radius: 12px; background: #fff7ed; color: #9a3412; }
</style>
