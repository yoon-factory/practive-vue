<script setup lang="ts">
// 1. Task6CardStudy 컴포넌트를 import 하세요.
import Task6CardStudy from './Task6CardStudy.vue'
 // 2. 아래 template 안에서 Task6CardStudy 태그를 직접 작성하세요.

 // 3. title, description, level 값을 props 로 넘겨보세요.

// 4. 같은 자식 컴포넌트를 2번 쓰되, 서로 다른 값을 넘겨보세요.

const asdf = 'test'

</script>

<template>
  <section class="task-card">
    <h2>Task 6 Study. props</h2>
    <p>부모에서 자식으로 값을 넘겨서 같은 자식 컴포넌트를 다른 내용으로 렌더링해보세요.</p>

    <div class="card-grid">
      <!-- 5. 첫 번째 Task6CardStudy 태그를 직접 작성하세요. -->
      <div class="study-box">첫 번째 자식 컴포넌트를 여기에 작성
        <Task6CardStudy
          title="tttttttest"
          :description="asdf"
          :level="3"
        />
      </div>

      <!-- 6. 두 번째 Task6CardStudy 태그를 직접 작성하세요. -->
      <div class="study-box">두 번째 자식 컴포넌트를 여기에 작성
        <Task6CardStudy
          title="test2"
        />

      </div>
    </div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.card-grid { display: grid; gap: 16px; margin-top: 16px; }
.study-box {
  padding: 16px;
  border: 1px dashed #fdba74;
  border-radius: 12px;
  background: #fff7ed;
  color: #9a3412;
}
</style>
