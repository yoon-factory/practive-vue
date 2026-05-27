<script setup lang="ts">
// 1. 자식 컴포넌트를 import 하세요.
//    가져올 파일 이름: Task6_7TagsStudy.vue
// 2. 부모에서 문자열 배열 하나를 준비하세요.
// 3. 그 배열을 자식에게 props 로 넘겨보세요.
</script>

<template>
  <section class="task-card">
    <h2>Task 6-7 Study</h2>
    <p>배열을 자식에게 전달하고, 자식 내부에서 반복 출력해보세요.</p>
    <div class="study-box">여기에 배열 props 를 넘기는 자식 태그를 작성</div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.study-box { padding: 16px; border: 1px dashed #fdba74; border-radius: 12px; background: #fff7ed; color: #9a3412; }
</style>
