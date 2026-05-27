<script setup lang="ts">
// 1. vue 에서 ref 와 computed 를 import 하세요.
// 2. 이름 입력값을 담을 상태를 하나 만드세요.
// 3. 숫자를 담을 상태를 하나 만드세요. 시작값은 0으로 해보세요.
// 4. 이름 글자 수를 계산하는 값을 만드세요.
// 5. 숫자가 짝수인지 홀수인지 판단하는 값을 만드세요.
// 6. 숫자를 1 증가시키는 함수도 하나 만드세요.
</script>

<template>
  <section class="task-card">
    <h2>Task 8 Study. computed</h2>
    <p>원본 값을 직접 저장하지 말고 계산된 값을 만들어보세요.</p>
    <!-- input 과 이름 상태를 연결하세요. -->
    <input class="name-input" placeholder="이름을 입력하세요" />
    <div class="result-box">
      <!-- 계산한 글자 수를 출력하세요. -->
      글자 수:
    </div>
    <div class="counter-row">
      <!-- 버튼 클릭 시 숫자가 증가하게 연결하세요. -->
      <button class="action-button">숫자 증가</button>
      <!-- 현재 숫자와 짝수/홀수 계산값을 같이 출력하세요. -->
      <span>현재 숫자:</span>
    </div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.name-input { width: 100%; max-width: 320px; padding: 10px 12px; border: 1px solid #cbd5e1; border-radius: 10px; }
.result-box { margin: 16px 0; padding: 16px; border-radius: 12px; background: #fff7ed; color: #9a3412; }
.counter-row { display: flex; gap: 12px; align-items: center; flex-wrap: wrap; }
.action-button { padding: 10px 16px; border: 1px solid #fdba74; border-radius: 10px; background: #ffedd5; }
</style>
