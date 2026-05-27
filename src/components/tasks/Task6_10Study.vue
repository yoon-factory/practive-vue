<script setup lang="ts">
// 1. 자식 컴포넌트 두 개를 import 하세요.
//    첫 번째 파일 이름: Task6_10ProfileStudy.vue
//    두 번째 파일 이름: Task6_10TagsStudy.vue
// 2. 첫 번째 자식에는 이름/역할 같은 문자열 props 를 넘겨보세요.
// 3. 두 번째 자식에는 배열 props 를 넘겨보세요.
// 4. 부모에서 여러 자식을 배치하는 흐름을 직접 완성해보세요.
</script>

<template>
  <section class="task-card">
    <h2>Task 6-10 Study</h2>
    <p>작은 화면을 props 만으로 조합해보세요.</p>
    <div class="study-box">여기에 두 종류의 자식 컴포넌트를 배치</div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.study-box { padding: 16px; border: 1px dashed #fdba74; border-radius: 12px; background: #fff7ed; color: #9a3412; }
</style>
