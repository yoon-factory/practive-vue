<script setup lang="ts">
// 1. title 문자열 props 하나를 선언하세요.
defineProps({
  title: String,
})


</script>

<template>
  <article class="card">
    <!-- 2. title props 를 출력하세요. -->
    <h3>{{ title }}</h3>
  </article>
</template>

<style scoped>
.card { padding: 16px; border-radius: 12px; background: #fff7ed; color: #9a3412; }
h3 { margin: 0; }
</style>
