<script setup lang="ts">
// 1. defineProps 를 사용하세요.
defineProps<{
  title: string,
  description?: string,
  level?: number,
}>()

// 2. title, description, level 을 문자열 props 로 선언하세요.
</script>

<template>
  <article class="child-card">
    <!-- 3. title props 를 출력하세요. -->
    <h3>{{ title }}</h3>
    <!-- 4. description props 를 출력하세요. -->
    <p>{{ description ?? 'no'}}</p>
    <!-- 5. level props 를 출력하세요. -->
    <span class="level">{{ level ?? 'ff' }}</span>
  </article>
</template>

<style scoped>
.child-card {
  padding: 16px;
  border-radius: 12px;
  background: #fff7ed;
  color: #9a3412;
}

.child-card h3 {
  margin: 0 0 8px;
}

.child-card p {
  margin: 0 0 10px;
}

.level {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 999px;
  background: #fed7aa;
  font-size: 13px;
}
</style>
