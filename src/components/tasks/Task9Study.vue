<script setup lang="ts">
// 1. vue 에서 ref 와 watch 를 import 하세요.
// 2. 이름 입력값을 담을 상태를 하나 만드세요.
// 3. 안내 문구를 담을 상태를 하나 만드세요.
// 4. watch 를 사용해서 이름 상태가 바뀌는 순간을 감지하세요.
// 5. 입력이 비어 있을 때의 문구를 정해보세요.
// 6. 입력 길이가 짧을 때의 문구를 정해보세요.
// 7. 입력 길이가 충분할 때의 문구를 정해보세요.
</script>

<template>
  <section class="task-card">
    <h2>Task 9 Study. watch</h2>
    <p>값이 바뀔 때만 실행되는 코드를 만들어보세요.</p>
    <!-- input 과 이름 상태를 연결하세요. -->
    <input class="name-input" placeholder="이름을 입력하세요" />
    <div class="message-box">
      <!-- 안내 문구 상태를 출력하세요. -->
      메시지 영역
    </div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.name-input { width: 100%; max-width: 320px; padding: 10px 12px; border: 1px solid #cbd5e1; border-radius: 10px; }
.message-box { margin-top: 16px; padding: 16px; border-radius: 12px; background: #fff7ed; color: #9a3412; }
</style>
