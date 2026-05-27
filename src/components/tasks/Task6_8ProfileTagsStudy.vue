<script setup lang="ts">
// 1. 객체 props 하나와 배열 props 하나를 선언하세요.
// 2. 객체의 이름/역할과 배열의 목록을 같이 출력하세요.
</script>

<template>
  <article class="card">
    <h3>이름</h3>
    <p>역할</p>
    <ul class="tag-list">
      <li>태그</li>
    </ul>
  </article>
</template>

<style scoped>
.card { padding: 16px; border-radius: 12px; background: #fff7ed; color: #9a3412; }
h3 { margin: 0 0 6px; }
p { margin: 0 0 10px; }
.tag-list { margin: 0; padding-left: 0; list-style: none; display: flex; gap: 8px; flex-wrap: wrap; }
li { padding: 6px 10px; border-radius: 999px; background: #fed7aa; font-size: 13px; }
</style>
