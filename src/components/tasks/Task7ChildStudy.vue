<script setup lang="ts">
// 1. defineEmits 를 사용하세요.
const emit = defineEmits(['increase'])

// 2. 부모에게 알려줄 이벤트 이름을 하나 정하세요.
const increaseClick = () => {
  emit('increase')
}

//    예: increase, add, up 중 하나처럼 직접 정하면 됩니다.

// 3. 버튼 클릭 때 실행할 함수를 하나 만드세요.

// 4. 그 함수 안에서 방금 정한 이벤트를 emit 하세요.
</script>

<template>
  <!-- 버튼 클릭 시 방금 만든 함수를 연결하세요. -->
  <button class="action-button"
  @click="increaseClick">자식 컴포넌트 버튼</button>
</template>

<style scoped>
.action-button {
  padding: 10px 16px;
  border: 1px solid #fdba74;
  border-radius: 10px;
  background: #ffedd5;
}
</style>
