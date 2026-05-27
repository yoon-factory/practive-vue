<script setup lang="ts">
// 1. ref 를 import 하세요.
import { ref } from 'vue'

// 2. count 상태를 0으로 시작하게 만드세요.
const count = ref(0)

// 3. increase 함수를 만들고 count 값을 1 증가시키세요.
const increase = () => {
  count.value++
}

</script>

<template>
  <section class="task-card">
    <h2>Task 2 Study. 클릭 이벤트</h2>
    <p>버튼을 누르면 숫자가 증가하도록 직접 작성해보세요.</p>
    <div class="result-box">
      <!-- 4. count 상태를 출력하세요. -->
      현재 숫자:{{ count }}
    </div>
    <button class="action-button" @click="increase">
      <!-- 5. @click 으로 increase 함수를 연결하세요. -->
      증가
    </button>
  </section>
</template>

<style scoped>
.task-card {
  padding: 24px;
  border: 1px solid #d8dee9;
  border-radius: 16px;
  background: #ffffff;
}

.result-box {
  margin: 16px 0;
  padding: 16px;
  border-radius: 12px;
  background: #fff7ed;
  color: #9a3412;
}

.action-button {
  padding: 10px 16px;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  background: #fff7ed;
}
</style>
