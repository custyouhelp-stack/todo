<template>
  <NavBar
  @create="create"
  @change-filter="changeFilter"
  @delete-completed="deleteCompleted"
  @sort-changed="changeSort"
  ></NavBar>
  <TaskList 
  :tasks="sortedAndFilteredTasks"
  @delete-task="deleteTask"
  @toggle-task-completion="toggleTaskCompletion"
  @update="update"
  ></TaskList>
</template>

<script setup>
import NavBar from './components/NavBar.vue';
import TaskList from './components/TaskList.vue';
import { ref, computed, watch, onMounted } from 'vue';

const emit = defineEmits(['deleteTask', 'toggleTaskCompletion', 'update', 'create', 'changeFilter', 'deleteCompleted, sortChanged'])

const currentFilter = ref('all')
const currentSort = ref('date-desc')

const update = (updatedTask) => {
  const taskIndex = tasks.value.findIndex(task => task.id === updatedTask.id)
  
  if (taskIndex !== -1) {
    tasks.value[taskIndex] = updatedTask
  }
}

const deleteTask = (taskId) => {
  tasks.value = tasks.value.filter(task => task.id !== taskId)
}

const toggleTaskCompletion = (taskId) => {
  const task = tasks.value.find(task => task.id === taskId)
  if (task) {
       task.complete = !task.complete 
  }
}
const filteredTasks = computed(() => {
  const now = new Date().toISOString().split('T')[0]
  switch (currentFilter.value) {
    case 'active':
      return tasks.value.filter(task => !task.complete)
    case 'completed':
      return tasks.value.filter(task => task.complete)
    case 'today':
      return tasks.value.filter(task => task.dateTo === now)
    case 'beforeNow':
      return tasks.value.filter(task => task.dateTo < now)
    case 'afterNow':
      return tasks.value.filter(task => task.dateTo > now)
    default:
      return tasks.value
  }
})


const changeSort = (option) => {
  currentSort.value = option
}

const sortedAndFilteredTasks = computed(() => {
  const tasksToSort = [...filteredTasks.value]
  
  const parseDate = (dateString) => {
    const parts = dateString.split('.')
    if (parts.length === 3) {
      const day = parts[0]   
      const month = parts[1]  
      const year = parts[2]  
      const normalizedDate = `${year}-${month}-${day}`
      return new Date(normalizedDate).getTime()
    }
    return 0
  }

  
  switch (currentSort.value) {
    case 'date-desc':
      return tasksToSort.sort((a, b) => parseDate(b.dateTo) - parseDate(a.dateTo))
    case 'date-asc':
      return tasksToSort.sort((a, b) => parseDate(a.dateTo) - parseDate(b.dateTo))
    case 'title-asc':
      return tasksToSort.sort((a, b) => a.title.localeCompare(b.title))
    case 'title-desc':
      return tasksToSort.sort((a, b) => b.title.localeCompare(a.title))
    default:
      return tasksToSort
  }
})
const changeFilter = (option) => {
  currentFilter.value = option 
}

const create = (task) => {
  tasks.value.push(task)
}

const deleteCompleted = () => {
   tasks.value = tasks.value.filter(task => !task.complete)
}

const loadTasksFromStorage = () => {
  const savedTasks = localStorage.getItem('tasks')
  if (savedTasks) {
    try {
      return JSON.parse(savedTasks)
    } catch (e) {
      return getDefaultTasks()
    }
  }
  return getDefaultTasks()
}

const getDefaultTasks = () => [
  {
    id: 1,
    title: "Встреча с клиентом",
    description: "Обсуждение нового проекта и требований",
    dateTo: "2024.01.15",
    complete: false,
  },
  {
    id: 2,
    title: "Технический воркшоп",
    description: "Воркшоп по Vue 3 и Composition API",
    dateTo: "2024.01.21",
    complete: false,
  },
]

const tasks = ref(loadTasksFromStorage())

const saveTasksToStorage = () => {
    localStorage.setItem('tasks', JSON.stringify(tasks.value))
}

watch(tasks, () => {
  saveTasksToStorage()
}, { deep: true }) 

onMounted(() => {
  saveTasksToStorage()
  window.addEventListener('beforeunload', saveTasksToStorage)
})


</script>

<style>
  * {
    padding: 0;
    margin: 0;
    box-sizing: border-box;
    color: white;
  }
  #app {
    display: flex;
    flex-direction: column;
    padding: 30px;
    background-image: url("./assets/vk1776.webp");
    background-size: cover;
    background-repeat: no-repeat;
    min-height: 900px;
  }
</style>
