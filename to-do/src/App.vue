<template>
  <div class="app" :class="{ 'dark-theme': isDark }">
    <!-- Шапка -->
    <header class="header">
      <div class="header-content">
        <h1>🎯 GoalQuest</h1>
        <div class="header-actions">
          <button @click="toggleTheme" class="theme-btn">
            {{ isDark ? '☀️' : '🌙' }}
          </button>
          <button @click="saveToFile" class="export-btn">💾 Сохранить в файл</button>
          <button @click="loadFromFile" class="import-btn">📂 Загрузить из файла</button>
        </div>
      </div>
    </header>

    <main class="container">
      <!-- Форма добавления цели -->
      <div class="add-goal-section">
        <input 
          v-model="newGoalTitle" 
          @keyup.enter="addGoal"
          placeholder="Новая глобальная цель..."
          class="goal-input"
        >
        <button @click="addGoal" class="add-btn">+ Добавить цель</button>
      </div>

      <!-- Список целей -->
      <div class="goals-grid">
        <div v-for="goal in goals" :key="goal.id" class="goal-card">
          <div class="goal-header">
            <h2>{{ goal.title }}</h2>
            <span v-if="goal.isCompleted" class="completed-badge">✓ Выполнена</span>
          </div>

          <!-- Задачи -->
          <div class="tasks-list">
            <div v-for="task in goal.tasks" :key="task.id" class="task-item">
              <div class="task-header">
                <label class="checkbox">
                  <input 
                    type="checkbox" 
                    :checked="task.completed"
                    @change="toggleTask(goal.id, task.id)"
                  >
                  <span :class="{ 'completed-text': task.completed }">
                    {{ task.title }}
                  </span>
                </label>
                <button @click="addSubtask(goal.id, task.id)" class="add-subtask-btn">
                  + Подзадача
                </button>
              </div>

              <!-- Подзадачи -->
              <div v-if="task.subtasks?.length" class="subtasks-list">
                <div v-for="subtask in task.subtasks" :key="subtask.id" class="subtask-item">
                  <label class="checkbox">
                    <input 
                      type="checkbox" 
                      :checked="subtask.completed"
                      @change="toggleSubtask(goal.id, task.id, subtask.id)"
                    >
                    <span :class="{ 'completed-text': subtask.completed }">
                      {{ subtask.title }}
                    </span>
                  </label>
                </div>
              </div>

              <!-- Форма добавления подзадачи -->
              <div v-if="activeSubtaskForm === `${goal.id}-${task.id}`" class="subtask-form">
                <input 
                  v-model="newSubtaskTitle" 
                  @keyup.enter="saveSubtask(goal.id, task.id)"
                  placeholder="Название подзадачи..."
                  class="subtask-input"
                >
                <button @click="saveSubtask(goal.id, task.id)" class="save-subtask-btn">Сохранить</button>
                <button @click="activeSubtaskForm = null" class="cancel-btn">✕</button>
              </div>
            </div>

            <!-- Форма добавления задачи -->
            <div class="add-task-form">
              <input 
                v-model="newTaskTitles[goal.id]" 
                @keyup.enter="addTask(goal.id)"
                placeholder="Новая задача..."
                class="task-input"
              >
              <button @click="addTask(goal.id)" class="add-task-btn">+</button>
            </div>
          </div>

          <!-- Прогресс -->
          <div class="progress-bar">
            <div 
              class="progress-fill" 
              :style="{ width: calculateProgress(goal) + '%' }"
            ></div>
            <span class="progress-text">{{ calculateProgress(goal) }}%</span>
          </div>
        </div>
      </div>

      <!-- Выполненные задачи -->
      <div class="completed-section">
        <h2>✓ Выполненные задачи</h2>
        <div class="completed-list">
          <div v-for="task in completedTasks" :key="task.id" class="completed-item">
            <span class="completed-title">{{ task.taskTitle || task.subtaskTitle }}</span>
            <span class="completed-from">из "{{ task.originalGoalTitle }}"</span>
            <span class="completed-date">{{ formatDate(task.completedAt) }}</span>
          </div>
          <div v-if="!completedTasks.length" class="empty-state">
            Пока нет выполненных задач
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, reactive, watch } from 'vue'  // ← ВАЖНО: добавил watch
import { v4 as uuidv4 } from 'uuid'

// ============ СОСТОЯНИЕ ============
const goals = ref([])
const completedTasks = ref([])
const settings = ref({ theme: 'light' })
const isDark = ref(false)

// Формы
const newGoalTitle = ref('')
const newTaskTitles = reactive({})
const newSubtaskTitle = ref('')
const activeSubtaskForm = ref(null)

// ============ РАБОТА С ФАЙЛОМ ============

// Сохранение в файл
async function saveToFile() {
  const data = {
    goals: goals.value,
    completedTasks: completedTasks.value,
    settings: settings.value
  }

  try {
    const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' })
    const url = URL.createObjectURL(blob)
    const link = document.createElement('a')
    link.href = url
    link.download = 'data_work.json'
    link.click()
    URL.revokeObjectURL(url)
    
    alert('✅ Данные сохранены в data_work.json')
  } catch (error) {
    alert('❌ Ошибка при сохранении: ' + error.message)
  }
}

// Загрузка из файла
async function loadFromFile() {
  try {
    const input = document.createElement('input')
    input.type = 'file'
    input.accept = '.json'
    
    input.onchange = async (event) => {
      const file = event.target.files[0]
      if (!file) return
      
      const text = await file.text()
      const data = JSON.parse(text)
      
      if (data.goals && data.completedTasks && data.settings) {
        goals.value = data.goals
        completedTasks.value = data.completedTasks
        settings.value = data.settings
        isDark.value = settings.value.theme === 'dark'
        
        if (isDark.value) {
          document.body.classList.add('dark-theme')
        }
        
        alert('✅ Данные загружены из ' + file.name)
      } else {
        alert('❌ Неверный формат файла')
      }
    }
    
    input.click()
  } catch (error) {
    alert('❌ Ошибка при загрузке: ' + error.message)
  }
}

// ============ ЛОГИКА ЦЕЛЕЙ ============
function addGoal() {
  if (!newGoalTitle.value.trim()) return
  
  const newGoal = {
    id: uuidv4(),
    title: newGoalTitle.value,
    createdAt: new Date().toISOString(),
    completedAt: null,
    isCompleted: false,
    tasks: []
  }
  
  goals.value.push(newGoal)
  newGoalTitle.value = ''
}

// ============ ЛОГИКА ЗАДАЧ ============
function addTask(goalId) {
  const taskTitle = newTaskTitles[goalId]
  if (!taskTitle?.trim()) return
  
  const goal = goals.value.find(g => g.id === goalId)
  if (goal) {
    goal.tasks.push({
      id: uuidv4(),
      title: taskTitle,
      completed: false,
      subtasks: []
    })
    
    newTaskTitles[goalId] = ''
  }
}

function toggleTask(goalId, taskId) {
  const goal = goals.value.find(g => g.id === goalId)
  const task = goal?.tasks.find(t => t.id === taskId)
  
  if (task) {
    task.completed = !task.completed
    
    if (task.completed) {
      const completedTask = {
        id: uuidv4(),
        originalGoalId: goalId,
        originalGoalTitle: goal.title,
        taskId: task.id,
        taskTitle: task.title,
        completedAt: new Date().toISOString(),
        type: 'task'
      }
      completedTasks.value.push(completedTask)
    }
    
    checkGoalCompletion(goal)
  }
}

// ============ ЛОГИКА ПОДЗАДАЧ ============
function addSubtask(goalId, taskId) {
  activeSubtaskForm.value = `${goalId}-${taskId}`
  newSubtaskTitle.value = ''
}

function saveSubtask(goalId, taskId) {
  if (!newSubtaskTitle.value.trim()) return
  
  const goal = goals.value.find(g => g.id === goalId)
  const task = goal?.tasks.find(t => t.id === taskId)
  
  if (task) {
    task.subtasks.push({
      id: uuidv4(),
      title: newSubtaskTitle.value,
      completed: false
    })
    
    activeSubtaskForm.value = null
    newSubtaskTitle.value = ''
  }
}

function toggleSubtask(goalId, taskId, subtaskId) {
  const goal = goals.value.find(g => g.id === goalId)
  const task = goal?.tasks.find(t => t.id === taskId)
  const subtask = task?.subtasks.find(s => s.id === subtaskId)
  
  if (subtask) {
    subtask.completed = !subtask.completed
    
    if (subtask.completed) {
      const completedSubtask = {
        id: uuidv4(),
        originalGoalId: goalId,
        originalGoalTitle: goal.title,
        taskId: task.id,
        taskTitle: task.title,
        subtaskId: subtask.id,
        subtaskTitle: subtask.title,
        completedAt: new Date().toISOString(),
        type: 'subtask'
      }
      completedTasks.value.push(completedSubtask)
    }
    
    checkGoalCompletion(goal)
  }
}

// ============ ВСПОМОГАТЕЛЬНЫЕ ФУНКЦИИ ============
function checkGoalCompletion(goal) {
  if (goal.tasks.length === 0) return
  
  const allTasksCompleted = goal.tasks.every(task => 
    task.completed && task.subtasks.every(st => st.completed)
  )
  
  if (allTasksCompleted && !goal.isCompleted) {
    goal.isCompleted = true
    goal.completedAt = new Date().toISOString()
  } else if (!allTasksCompleted && goal.isCompleted) {
    goal.isCompleted = false
    goal.completedAt = null
  }
}

function calculateProgress(goal) {
  if (!goal.tasks.length) return 0
  
  let total = 0
  let completed = 0
  
  goal.tasks.forEach(task => {
    if (task.subtasks.length) {
      task.subtasks.forEach(subtask => {
        total++
        if (subtask.completed) completed++
      })
    } else {
      total++
      if (task.completed) completed++
    }
  })
  
  return Math.round((completed / total) * 100)
}

function formatDate(dateString) {
  const date = new Date(dateString)
  return date.toLocaleString('ru-RU', {
    day: '2-digit',
    month: '2-digit',
    year: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  })
}

// ============ ТЕМА ============
function toggleTheme() {
  isDark.value = !isDark.value
  settings.value.theme = isDark.value ? 'dark' : 'light'
  
  if (isDark.value) {
    document.body.classList.add('dark-theme')
  } else {
    document.body.classList.remove('dark-theme')
  }
}

// ============ СОХРАНЕНИЕ В LOCALSTORAGE ============
function saveToLocalStorage() {
  const data = {
    goals: goals.value,
    completedTasks: completedTasks.value,
    settings: settings.value
  }
  localStorage.setItem('goalQuest', JSON.stringify(data))
}

// Загружаем из localStorage при старте
onMounted(() => {
  const saved = localStorage.getItem('goalQuest')
  if (saved) {
    try {
      const data = JSON.parse(saved)
      goals.value = data.goals || []
      completedTasks.value = data.completedTasks || []
      settings.value = data.settings || { theme: 'light' }
      isDark.value = settings.value.theme === 'dark'
      
      if (isDark.value) {
        document.body.classList.add('dark-theme')
      }
    } catch (e) {
      console.error('Ошибка загрузки из localStorage')
    }
  }
})

// Автосохранение в localStorage при любых изменениях
watch([goals, completedTasks, settings], () => {
  saveToLocalStorage()
}, { deep: true })

</script>

<style scoped>
/* ============ ОСНОВНЫЕ СТИЛИ ============ */
.app {
  min-height: 100vh;
  background-color: #f3f4f6;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  margin: 0px;
}

.app.dark-theme {
  background-color: #111827;
  color: #f9fafb;
}

/* ============ ШАПКА ============ */
.header {
  background-color: white;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  padding: 1rem 0;
  position: sticky;
  top: 0;
  z-index: 100;
}

.dark-theme .header {
  background-color: #1f2937;
  box-shadow: 0 2px 4px rgba(0,0,0,0.3);
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header h1 {
  color: #3b82f6;
  font-size: 1.8rem;
  margin: 0;
}

.header-actions {
  display: flex;
  gap: 0.5rem;
}

.theme-btn {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 8px;
  background-color: #e5e7eb;
  cursor: pointer;
  font-size: 1.2rem;
}

.dark-theme .theme-btn {
  background-color: #374151;
  color: #f9fafb;
}

.export-btn, .import-btn {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 8px;
  background-color: #3b82f6;
  color: white;
  cursor: pointer;
  font-weight: 500;
  transition: background-color 0.2s;
}

.export-btn:hover, .import-btn:hover {
  background-color: #2563eb;
}

/* ============ КОНТЕЙНЕР ============ */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

/* ============ ФОРМА ДОБАВЛЕНИЯ ЦЕЛИ ============ */
.add-goal-section {
  margin-bottom: 2rem;
  display: flex;
  gap: 1rem;
}

.goal-input {
  flex: 1;
  padding: 0.75rem 1rem;
  border: 2px solid #e5e7eb;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.2s;
}

.dark-theme .goal-input {
  background-color: #374151;
  border-color: #4b5563;
  color: white;
}

.goal-input:focus {
  outline: none;
  border-color: #3b82f6;
}

.add-btn {
  padding: 0.75rem 1.5rem;
  background-color: #3b82f6;
  color: white;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

.add-btn:hover {
  background-color: #2563eb;
}

/* ============ СЕТКА ЦЕЛЕЙ ============ */
.goals-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.goal-card {
  background-color: white;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}

.dark-theme .goal-card {
  background-color: #1f2937;
  box-shadow: 0 4px 6px rgba(0,0,0,0.3);
}

.goal-card:hover {
  transform: translateY(-2px);
}

.goal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.goal-header h2 {
  font-size: 1.3rem;
  color: #1f2937;
}

.dark-theme .goal-header h2 {
  color: #f9fafb;
}

.completed-badge {
  background-color: #10b981;
  color: white;
  padding: 0.25rem 0.5rem;
  border-radius: 9999px;
  font-size: 0.8rem;
  font-weight: 600;
}

/* ============ ЗАДАЧИ ============ */
.tasks-list {
  margin: 1rem 0;
}

.task-item {
  margin-bottom: 0.75rem;
  padding: 0.5rem;
  border-radius: 6px;
  background-color: #f9fafb;
}

.dark-theme .task-item {
  background-color: #374151;
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.checkbox {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
}

.checkbox input[type="checkbox"] {
  width: 1.2rem;
  height: 1.2rem;
  cursor: pointer;
}

.completed-text {
  text-decoration: line-through;
  color: #9ca3af;
}

.add-subtask-btn {
  padding: 0.25rem 0.5rem;
  background-color: #e5e7eb;
  border: none;
  border-radius: 4px;
  font-size: 0.8rem;
  cursor: pointer;
  color: #4b5563;
}

.dark-theme .add-subtask-btn {
  background-color: #4b5563;
  color: #e5e7eb;
}

.add-subtask-btn:hover {
  background-color: #d1d5db;
}

/* ============ ПОДЗАДАЧИ ============ */
.subtasks-list {
  margin-left: 2rem;
  margin-top: 0.5rem;
}

.subtask-item {
  padding: 0.25rem 0;
}

.subtask-form {
  margin-top: 0.5rem;
  display: flex;
  gap: 0.5rem;
}

.subtask-input {
  flex: 1;
  padding: 0.4rem;
  border: 1px solid #e5e7eb;
  border-radius: 4px;
}

.dark-theme .subtask-input {
  background-color: #4b5563;
  border-color: #6b7280;
  color: white;
}

.save-subtask-btn {
  padding: 0.4rem 0.8rem;
  background-color: #10b981;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.cancel-btn {
  padding: 0.4rem 0.8rem;
  background-color: #ef4444;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

/* ============ ФОРМА ДОБАВЛЕНИЯ ЗАДАЧИ ============ */
.add-task-form {
  display: flex;
  gap: 0.5rem;
  margin-top: 1rem;
}

.task-input {
  flex: 1;
  padding: 0.5rem;
  border: 1px solid #e5e7eb;
  border-radius: 4px;
}

.dark-theme .task-input {
  background-color: #4b5563;
  border-color: #6b7280;
  color: white;
}

.add-task-btn {
  padding: 0.5rem 1rem;
  background-color: #3b82f6;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}

.add-task-btn:hover {
  background-color: #2563eb;
}

/* ============ ПРОГРЕСС ============ */
.progress-bar {
  margin-top: 1rem;
  height: 20px;
  background-color: #e5e7eb;
  border-radius: 10px;
  position: relative;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #3b82f6, #8b5cf6);
  border-radius: 10px;
  transition: width 0.3s ease;
}

.progress-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: rgb(66, 66, 66);
  font-size: 0.8rem;
  font-weight: bold;
  text-shadow: 0 1px 2px rgba(0,0,0,0.3);
}

/* ============ ВЫПОЛНЕННЫЕ ЗАДАЧИ ============ */
.completed-section {
  background-color: white;
  border-radius: 12px;
  padding: 1.5rem;
  margin-top: 2rem;
}

.dark-theme .completed-section {
  background-color: #1f2937;
}

.completed-section h2 {
  color: #10b981;
  margin-bottom: 1rem;
}

.completed-list {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.completed-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem;
  background-color: #f9fafb;
  border-left: 4px solid #10b981;
  border-radius: 4px;
}

.dark-theme .completed-item {
  background-color: #374151;
}

.completed-title {
  font-weight: 500;
}

.completed-from {
  color: #6b7280;
  font-size: 0.9rem;
}

.completed-date {
  color: #9ca3af;
  font-size: 0.8rem;
}

.empty-state {
  text-align: center;
  color: #9ca3af;
  padding: 2rem;
}

/* ============ МОДАЛЬНОЕ ОКНО ============ */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0,0,0,0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background-color: white;
  padding: 2rem;
  border-radius: 12px;
  max-width: 400px;
  width: 90%;
}

.dark-theme .modal-content {
  background-color: #1f2937;
}

.modal-content h3 {
  margin-bottom: 1rem;
  color: #1f2937;
}

.dark-theme .modal-content h3 {
  color: #f9fafb;
}

.file-input {
  margin: 1rem 0;
  width: 100%;
  padding: 0.5rem;
}

.close-btn {
  width: 100%;
  padding: 0.75rem;
  background-color: #6b7280;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 500;
}

.close-btn:hover {
  background-color: #4b5563;
}

/* ============ АДАПТИВНОСТЬ ============ */
@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    gap: 1rem;
  }
  
  .add-goal-section {
    flex-direction: column;
  }
  
  .goals-grid {
    grid-template-columns: 1fr;
  }
  
  .completed-item {
    flex-direction: column;
    gap: 0.5rem;
    text-align: center;
  }
}
</style>