<script setup lang="ts">
// 1. ref 를 import 하세요.
import {ref} from 'vue'
// 2. isVisible 상태를 true 로 시작하게 만드세요.
const isVisible = ref(true)

// 3. toggleVisible 함수를 만들어 true/false 를 바꾸세요.
const toggleVisible = () => {
  isVisible.value = !isVisible.value
}

</script>

<template>
  <section class="task-card">
    <h2>Task 4 Study. v-if</h2>
    <p>조건에 따라 문장을 보이거나 숨기게 만들어보세요.</p>
    <button class="action-button" @click="toggleVisible">
      <!-- 4. @click 으로 toggleVisible 을 연결하세요. -->

      안내문 토글
    </button>
    <div class="message-box" v-if="isVisible">
      <!-- 5. v-if 를 사용해서 isVisible 이 true 일 때만 보이게 하세요. -->
      이 문장을 조건부로 보여주세요.
    </div>
  </section>
</template>

<style scoped>
.task-card {
  padding: 24px;
  border: 1px solid #d8dee9;
  border-radius: 16px;
  background: #ffffff;
}

.action-button {
  padding: 10px 16px;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  background: #fff7ed;
}

.message-box {
  margin-top: 16px;
  padding: 16px;
  border-radius: 12px;
  background: #fff7ed;
  color: #9a3412;
}
</style>
