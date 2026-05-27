<script setup lang="ts">
// 1. vue 에서 ref 와 computed 를 import 하세요.
// 2. 입력창의 현재 값을 담을 상태를 하나 만드세요.
// 3. 할 일 목록을 담을 배열 상태를 하나 만드세요.
// 4. 추가 버튼을 눌렀을 때 실행할 함수를 만드세요.
// 5. 입력값이 비어 있으면 추가하지 않게 처리해보세요.
// 6. 추가가 끝나면 입력창 값을 다시 비워보세요.
// 7. 목록에서 하나를 지우는 함수를 만드세요.
// 8. 현재 전체 개수를 계산하는 값을 만드세요.
</script>

<template>
  <section class="task-card">
    <h2>Task 10 Study. Mini Todo</h2>
    <p>여러 문법을 합쳐 작은 Todo 기능을 직접 완성해보세요.</p>

    <div class="todo-form">
      <!-- input 과 입력 상태를 연결하세요. -->
      <input class="name-input" placeholder="할 일을 입력하세요" />
      <!-- 추가 버튼과 추가 함수를 연결하세요. -->
      <button class="action-button">추가</button>
    </div>

    <p class="count-text">
      <!-- 계산한 전체 개수를 출력하세요. -->
      전체 할 일 수:
    </p>

    <p class="empty-text">
      <!-- 목록이 비어 있을 때만 이 안내문이 보이게 하세요. -->
      아직 등록된 할 일이 없습니다.
    </p>

    <ul class="todo-list">
      <li>
        <!-- 목록 배열을 반복해서 항목을 출력하세요. -->
        <!-- 삭제 버튼은 클릭 시 해당 항목을 지우게 하세요. -->
        <span>할 일 항목</span>
        <button class="remove-button">삭제</button>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.todo-form { display: flex; gap: 10px; flex-wrap: wrap; }
.name-input { flex: 1 1 260px; padding: 10px 12px; border: 1px solid #cbd5e1; border-radius: 10px; }
.action-button, .remove-button { padding: 10px 16px; border: 1px solid #fdba74; border-radius: 10px; background: #ffedd5; }
.count-text { margin: 16px 0 10px; font-weight: 700; color: #9a3412; }
.empty-text { color: #9a3412; }
.todo-list { margin: 0; padding-left: 0; list-style: none; display: grid; gap: 10px; color: #9a3412; }
.todo-list li { display: flex; justify-content: space-between; gap: 12px; align-items: center; padding: 12px 14px; border-radius: 12px; background: #fff7ed; }
</style>
