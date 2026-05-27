<script setup lang="ts">
// 1. title, description 두 개의 문자열 props 를 선언하세요.
</script>

<template>
  <article class="card">
    <!-- 2. title props 를 출력하세요. -->
    <h3>제목</h3>
    <!-- 3. description props 를 출력하세요. -->
    <p>설명</p>
  </article>
</template>

<style scoped>
.card { padding: 16px; border-radius: 12px; background: #fff7ed; color: #9a3412; }
h3 { margin: 0 0 8px; }
p { margin: 0; }
</style>
