<script setup lang="ts">
// 1. title, description, level props 를 선언하세요.
</script>

<template>
  <article class="card">
    <h3>제목</h3>
    <p>설명</p>
    <span class="level">난이도</span>
  </article>
</template>

<style scoped>
.card { padding: 16px; border-radius: 12px; background: #fff7ed; color: #9a3412; }
h3 { margin: 0 0 8px; }
p { margin: 0 0 10px; }
.level { display: inline-block; padding: 4px 10px; border-radius: 999px; background: #fed7aa; font-size: 13px; }
</style>
