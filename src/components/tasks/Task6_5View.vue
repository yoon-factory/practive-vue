<script setup lang="ts">
import Task6_5CardView from './Task6_5CardView.vue'
</script>

<template>
  <section class="task-card">
    <h2>Task 6-5. 같은 자식 컴포넌트 재사용</h2>
    <p>같은 자식 컴포넌트를 두 번 쓰되, 전달하는 props 값만 바꿉니다.</p>
    <div class="grid">
      <Task6_5CardView title="초급 카드" description="가장 기본적인 카드입니다." level="쉬움" />
      <Task6_5CardView title="중급 카드" description="조금 더 많은 정보를 담습니다." level="보통" />
    </div>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.grid { display: grid; gap: 16px; }
</style>
