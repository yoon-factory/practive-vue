<script setup lang="ts">
import { computed, ref } from 'vue'
import Task1Study from './components/tasks/Task1Study.vue'
import Task1View from './components/tasks/Task1View.vue'
import Task2Study from './components/tasks/Task2Study.vue'
import Task2View from './components/tasks/Task2View.vue'
import Task3Study from './components/tasks/Task3Study.vue'
import Task3View from './components/tasks/Task3View.vue'
import Task4Study from './components/tasks/Task4Study.vue'
import Task4View from './components/tasks/Task4View.vue'
import Task5Study from './components/tasks/Task5Study.vue'
import Task5View from './components/tasks/Task5View.vue'
import Task6Study from './components/tasks/Task6Study.vue'
import Task6View from './components/tasks/Task6View.vue'
import Task6_1Study from './components/tasks/Task6_1Study.vue'
import Task6_1View from './components/tasks/Task6_1View.vue'
import Task6_2Study from './components/tasks/Task6_2Study.vue'
import Task6_2View from './components/tasks/Task6_2View.vue'
import Task6_3Study from './components/tasks/Task6_3Study.vue'
import Task6_3View from './components/tasks/Task6_3View.vue'
import Task6_4Study from './components/tasks/Task6_4Study.vue'
import Task6_4View from './components/tasks/Task6_4View.vue'
import Task6_5Study from './components/tasks/Task6_5Study.vue'
import Task6_5View from './components/tasks/Task6_5View.vue'
import Task6_6Study from './components/tasks/Task6_6Study.vue'
import Task6_6View from './components/tasks/Task6_6View.vue'
import Task6_7Study from './components/tasks/Task6_7Study.vue'
import Task6_7View from './components/tasks/Task6_7View.vue'
import Task6_8Study from './components/tasks/Task6_8Study.vue'
import Task6_8View from './components/tasks/Task6_8View.vue'
import Task6_9Study from './components/tasks/Task6_9Study.vue'
import Task6_9View from './components/tasks/Task6_9View.vue'
import Task6_10Study from './components/tasks/Task6_10Study.vue'
import Task6_10View from './components/tasks/Task6_10View.vue'
import Task7Study from './components/tasks/Task7Study.vue'
import Task7View from './components/tasks/Task7View.vue'
import Task8Study from './components/tasks/Task8Study.vue'
import Task8View from './components/tasks/Task8View.vue'
import Task9Study from './components/tasks/Task9Study.vue'
import Task9View from './components/tasks/Task9View.vue'
import Task10Study from './components/tasks/Task10Study.vue'
import Task10View from './components/tasks/Task10View.vue'

type TaskKey =
  | 'task1'
  | 'task2'
  | 'task3'
  | 'task4'
  | 'task5'
  | 'task6'
  | 'task6_1'
  | 'task6_2'
  | 'task6_3'
  | 'task6_4'
  | 'task6_5'
  | 'task6_6'
  | 'task6_7'
  | 'task6_8'
  | 'task6_9'
  | 'task6_10'
  | 'task7'
  | 'task8'
  | 'task9'
  | 'task10'
type ModeKey = 'view' | 'study'

const currentTask = ref<TaskKey>('task1')
const currentMode = ref<ModeKey>('view')

const taskLabels: Record<TaskKey, string> = {
  task1: 'Task 1. ref',
  task2: 'Task 2. @click',
  task3: 'Task 3. v-model',
  task4: 'Task 4. v-if',
  task5: 'Task 5. v-for',
  task6: 'Task 6. props 개요',
  task6_1: 'Task 6-1. 문자열 1개',
  task6_2: 'Task 6-2. 문자열 여러 개',
  task6_3: 'Task 6-3. 숫자/불리언',
  task6_4: 'Task 6-4. 상태 표현',
  task6_5: 'Task 6-5. 재사용',
  task6_6: 'Task 6-6. 객체 props',
  task6_7: 'Task 6-7. 배열 props',
  task6_8: 'Task 6-8. 객체+배열',
  task6_9: 'Task 6-9. 여러 자식',
  task6_10: 'Task 6-10. 화면 조합',
  task7: 'Task 7. emit',
  task8: 'Task 8. computed',
  task9: 'Task 9. watch',
  task10: 'Task 10. mini todo',
}

const componentMap = {
  task1: { view: Task1View, study: Task1Study },
  task2: { view: Task2View, study: Task2Study },
  task3: { view: Task3View, study: Task3Study },
  task4: { view: Task4View, study: Task4Study },
  task5: { view: Task5View, study: Task5Study },
  task6: { view: Task6View, study: Task6Study },
  task6_1: { view: Task6_1View, study: Task6_1Study },
  task6_2: { view: Task6_2View, study: Task6_2Study },
  task6_3: { view: Task6_3View, study: Task6_3Study },
  task6_4: { view: Task6_4View, study: Task6_4Study },
  task6_5: { view: Task6_5View, study: Task6_5Study },
  task6_6: { view: Task6_6View, study: Task6_6Study },
  task6_7: { view: Task6_7View, study: Task6_7Study },
  task6_8: { view: Task6_8View, study: Task6_8Study },
  task6_9: { view: Task6_9View, study: Task6_9Study },
  task6_10: { view: Task6_10View, study: Task6_10Study },
  task7: { view: Task7View, study: Task7Study },
  task8: { view: Task8View, study: Task8Study },
  task9: { view: Task9View, study: Task9Study },
  task10: { view: Task10View, study: Task10Study },
} as const

const currentComponent = computed(() => componentMap[currentTask.value][currentMode.value])
</script>

<template>
  <main class="container">
    <header class="hero">
      <p class="eyebrow">Vue Basic Study</p>
      <h1>단계별 Vue 연습장</h1>
      <p class="description">
        완성 화면을 먼저 보고, 따라하기 화면에서 직접 코드를 작성해보세요.
      </p>
    </header>

    <section class="panel">
      <div class="toolbar">
        <div class="group">
          <span class="group-label">Task</span>
          <div class="button-wrap">
            <button
              v-for="(label, key) in taskLabels"
              :key="key"
              :class="['toolbar-button', { active: currentTask === key }]"
              @click="currentTask = key"
            >
              {{ label }}
            </button>
          </div>
        </div>

        <div class="group">
          <span class="group-label">Mode</span>
          <div class="button-wrap">
            <button
              class="toolbar-button"
              :class="{ active: currentMode === 'view' }"
              @click="currentMode = 'view'"
            >
              화면 보기용
            </button>
            <button
              class="toolbar-button"
              :class="{ active: currentMode === 'study' }"
              @click="currentMode = 'study'"
            >
              따라하기용
            </button>
          </div>
        </div>
      </div>

      <div class="status-card">
        <strong>{{ taskLabels[currentTask] }}</strong>
        <p>
          현재 모드:
          {{ currentMode === 'view' ? '완성 화면 보기' : '코드 따라 만들기' }}
        </p>
      </div>

      <component :is="currentComponent" />
    </section>
  </main>
</template>

<style scoped>
.container {
  max-width: 960px;
  margin: 0 auto;
  padding: 40px 20px 80px;
}

.hero {
  margin-bottom: 24px;
}

.eyebrow {
  margin: 0 0 8px;
  color: #2563eb;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

h1 {
  margin: 0;
  font-size: 40px;
  line-height: 1.1;
}

.description {
  margin-top: 12px;
  color: #475569;
  line-height: 1.6;
}

.panel {
  padding: 24px;
  border: 1px solid #d8dee9;
  border-radius: 24px;
  background: linear-gradient(180deg, #ffffff 0%, #f8fbff 100%);
}

.toolbar {
  display: grid;
  gap: 20px;
  margin-bottom: 20px;
}

.group {
  display: grid;
  gap: 10px;
}

.group-label {
  font-size: 14px;
  font-weight: 700;
  color: #334155;
}

.button-wrap {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.toolbar-button {
  padding: 10px 14px;
  border: 1px solid #cbd5e1;
  border-radius: 999px;
  background: #ffffff;
  color: #334155;
  font: inherit;
  cursor: pointer;
}

.toolbar-button.active {
  border-color: #2563eb;
  background: #2563eb;
  color: #ffffff;
}

.status-card {
  margin-bottom: 20px;
  padding: 16px 18px;
  border-radius: 16px;
  background: #eef6ff;
  color: #1e3a8a;
}

.status-card p {
  margin: 6px 0 0;
}
</style>
