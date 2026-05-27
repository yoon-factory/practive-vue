<script setup lang="ts">
// 1. 배열 props 하나를 선언하세요.
// 2. 받은 배열을 반복해서 화면에 출력하세요.
</script>

<template>
  <ul class="tag-list">
    <li>태그</li>
  </ul>
</template>

<style scoped>
.tag-list { margin: 0; padding-left: 0; list-style: none; display: flex; gap: 8px; flex-wrap: wrap; color: #9a3412; }
li { padding: 6px 10px; border-radius: 999px; background: #fff7ed; }
</style>
