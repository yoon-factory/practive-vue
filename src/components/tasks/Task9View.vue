<script setup lang="ts">
import { ref, watch } from 'vue'

const name = ref('')
const message = ref('이름을 입력하면 안내문이 바뀝니다.')

watch(name, (newValue) => {
  if (newValue.length >= 5) {
    message.value = '5글자 이상 입력했습니다.'
    return
  }

  if (newValue.length === 0) {
    message.value = '이름을 입력하면 안내문이 바뀝니다.'
    return
  }

  message.value = '조금 더 입력해보세요.'
})
</script>

<template>
  <section class="task-card">
    <h2>Task 9. watch</h2>
    <p>값이 바뀌는 순간을 감지해서 다른 상태를 갱신합니다.</p>
    <input v-model="name" class="name-input" placeholder="이름을 입력하세요" />
    <div class="message-box">{{ message }}</div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.name-input { width: 100%; max-width: 320px; padding: 10px 12px; border: 1px solid #cbd5e1; border-radius: 10px; }
.message-box { margin-top: 16px; padding: 16px; border-radius: 12px; background: #ecfeff; color: #155e75; }
</style>
