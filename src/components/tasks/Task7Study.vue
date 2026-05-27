<script setup lang="ts">
// 1. vue 에서 ref 를 import 하세요.
import { ref } from 'vue'

// 2. Task7ChildStudy 컴포넌트를 import 하세요.
import Task7ChildStudy from './Task7ChildStudy.vue'

// 3. 부모에서 숫자 상태를 하나 만드세요. 시작값은 0으로 해보세요.
const count = ref(0)

// 4. 숫자를 1 증가시키는 함수를 하나 만드세요.
const increaseCount = () => {
  count.value++
}

// 5. 아래 template 에서 숫자 상태를 화면에 출력하세요.

// 6. 아래 template 에서 Task7ChildStudy 태그를 직접 작성하세요.

// 7. 자식 컴포넌트가 보내는 이벤트를 부모의 증가 함수와 연결하세요.

</script>

<template>
  <section class="task-card">
    <h2>Task 7 Study. emit</h2>
    <p>부모와 자식 컴포넌트를 나눠서, 자식이 보낸 이벤트를 부모가 받게 만들어보세요.</p>
    <div class="result-box">
      <!-- 부모가 가지고 있는 숫자 상태를 출력하세요. -->
      부모 숫자: {{ count }}
    </div>
    <!-- 자식 컴포넌트 태그를 직접 작성하세요. -->
    <!-- 자식이 보낸 이벤트를 부모 함수와 연결하세요. -->
    <div class="study-box">
      <Task7ChildStudy 
        @increase = "increaseCount"
      />
    </div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.result-box { margin: 16px 0; padding: 16px; border-radius: 12px; background: #fff7ed; color: #9a3412; }
.study-box { padding: 16px; border: 1px dashed #fdba74; border-radius: 12px; background: #fff7ed; color: #9a3412; }
</style>
