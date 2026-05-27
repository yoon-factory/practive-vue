<script setup lang="ts">
import { computed, ref } from 'vue'

const name = ref('')
const count = ref(0)

const nameLength = computed(() => name.value.length)
const countType = computed(() => (count.value % 2 === 0 ? '짝수' : '홀수'))
</script>

<template>
  <section class="task-card">
    <h2>Task 8. computed</h2>
    <p>원본 상태를 바탕으로 계산된 값을 만듭니다.</p>
    <input v-model="name" class="name-input" placeholder="이름을 입력하세요" />
    <div class="result-box">글자 수: {{ nameLength }}</div>
    <div class="counter-row">
      <button class="action-button" @click="count++">숫자 증가</button>
      <span>현재 숫자: {{ count }} / {{ countType }}</span>
    </div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.name-input { width: 100%; max-width: 320px; padding: 10px 12px; border: 1px solid #cbd5e1; border-radius: 10px; }
.result-box { margin: 16px 0; padding: 16px; border-radius: 12px; background: #f8fafc; }
.counter-row { display: flex; gap: 12px; align-items: center; flex-wrap: wrap; }
.action-button { padding: 10px 16px; border: 1px solid #cbd5e1; border-radius: 10px; background: #eef2ff; cursor: pointer; }
</style>
