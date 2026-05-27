<script setup lang="ts">
// 1. 자식 컴포넌트를 import 하세요.
import test1234 from '@/components/tasks/Task6_1ChildStudy.vue'

//    가져올 파일 이름: Task6_1ChildStudy.vue


// 2. 아래에서 자식 컴포넌트 태그를 직접 작성하세요.


// 3. 제목 문자열 하나를 props 로 넘겨보세요.
const title = 'title1234'

</script>

<template>
  <section class="task-card">
    <h2>Task 6-1 Study</h2>
    <p>문자열 props 하나를 자식 컴포넌트에 넘겨보세요.</p>
    <div class="study-box">여기에 자식 컴포넌트 태그를 작성
      <test1234
        :title="title"

      />

    </div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.study-box { padding: 16px; border: 1px dashed #fdba74; border-radius: 12px; background: #fff7ed; color: #9a3412; }
</style>
