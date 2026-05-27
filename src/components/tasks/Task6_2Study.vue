<script setup lang="ts">
// 1. 자식 컴포넌트를 import 하세요.
//    가져올 파일 이름: Task6_2ChildStudy.vue
// 2. 자식 컴포넌트 태그를 직접 작성하세요.
// 3. title 과 description 을 props 로 넘겨보세요.
</script>

<template>
  <section class="task-card">
    <h2>Task 6-2 Study</h2>
    <p>문자열 props 두 개를 자식에게 전달해보세요.</p>
    <div class="study-box">여기에 자식 컴포넌트 태그를 작성</div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.study-box { padding: 16px; border: 1px dashed #fdba74; border-radius: 12px; background: #fff7ed; color: #9a3412; }
</style>
