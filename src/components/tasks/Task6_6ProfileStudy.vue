<script setup lang="ts">
// 1. profile 객체 props 하나를 선언하세요.
// 2. 객체 안에 name, role, intro 같은 값이 있다고 가정하고 출력하세요.
</script>

<template>
  <article class="card">
    <h3>이름</h3>
    <strong>역할</strong>
    <p>소개</p>
  </article>
</template>

<style scoped>
.card { padding: 16px; border-radius: 12px; background: #fff7ed; color: #9a3412; }
h3 { margin: 0 0 6px; }
strong { display: block; margin-bottom: 8px; }
p { margin: 0; }
</style>
