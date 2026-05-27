<script setup lang="ts">
import { computed, ref } from 'vue'

const newTodo = ref('')
const todos = ref<string[]>([])

const addTodo = () => {
  const value = newTodo.value.trim()
  if (!value) return

  todos.value.push(value)
  newTodo.value = ''
}

const removeTodo = (index: number) => {
  todos.value.splice(index, 1)
}

const todoCount = computed(() => todos.value.length)
</script>

<template>
  <section class="task-card">
    <h2>Task 10. Mini Todo</h2>
    <p>지금까지 배운 문법을 합쳐 작은 기능을 완성합니다.</p>

    <div class="todo-form">
      <input v-model="newTodo" class="name-input" placeholder="할 일을 입력하세요" />
      <button class="action-button" @click="addTodo">추가</button>
    </div>

    <p class="count-text">전체 할 일 수: {{ todoCount }}</p>

    <p v-if="todos.length === 0" class="empty-text">아직 등록된 할 일이 없습니다.</p>

    <ul v-else class="todo-list">
      <li v-for="(todo, index) in todos" :key="`${todo}-${index}`">
        <span>{{ todo }}</span>
        <button class="remove-button" @click="removeTodo(index)">삭제</button>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.task-card { padding: 24px; border: 1px solid #d8dee9; border-radius: 16px; background: #ffffff; }
.todo-form { display: flex; gap: 10px; flex-wrap: wrap; }
.name-input { flex: 1 1 260px; padding: 10px 12px; border: 1px solid #cbd5e1; border-radius: 10px; }
.action-button, .remove-button { padding: 10px 16px; border: 1px solid #cbd5e1; border-radius: 10px; background: #eff6ff; cursor: pointer; }
.count-text { margin: 16px 0 10px; font-weight: 700; }
.empty-text { color: #64748b; }
.todo-list { margin: 0; padding-left: 0; list-style: none; display: grid; gap: 10px; }
.todo-list li { display: flex; justify-content: space-between; gap: 12px; align-items: center; padding: 12px 14px; border-radius: 12px; background: #f8fafc; }
</style>
