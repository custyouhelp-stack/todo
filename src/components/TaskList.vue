<template>
  <div class="task-list">
    <UpdateForm v-if="show" @to-close="toClose" @update="update" :task="task"></UpdateForm>
    <h1>{{ tasks && tasks.length ? 'Твои Задачи' : 'Задачи не найдены'}}</h1>
    <TransitionGroup name="list" tag="div" class="task-container">
      <Task 
        v-for="task in tasks"
        :key="task.id"
        :task="task"
        :class="{ 'new-task': task.isNew }"
        :show="show"
        @delete-task="deleteTask"
        @toggle-task-completion="toggleTaskCompletion"
        @open-update="openUpdate"
      ></Task>
    </TransitionGroup>
  </div>
</template>

<script setup>
import { nextTick, ref } from 'vue'
import Task from './Task.vue'
import UpdateForm from './UpdateForm.vue'

const props = defineProps({
  tasks: {
    type: Array,
    required: true,
    default: () => [],
  },
})

const show = ref(false)

const task = ref({})

const emit = defineEmits(['deleteTask', 'toggleTaskCompletion, openUpdate, update'])

const deleteTask = (taskId) => {
  emit('deleteTask', taskId)
}

const toggleTaskCompletion = (taskId) => {
  emit('toggleTaskCompletion', taskId)
}

const openUpdate = (taskD) => {
  task.value = taskD
  show.value = true
}

const update = (taskD) => {
   emit('update', taskD)
}

const markAsNew = (taskId) => {
  const task = props.tasks.find(t => t.id === taskId)
  if (task) {
    task.isNew = true
    nextTick(() => {
      setTimeout(() => {
        task.isNew = false
      }, 500)
    })
  }
}

const toClose = () => {
  show.value = false
}

defineExpose({
  markAsNew
})
</script>

<style scoped>
.task-list {
  width: 100%;
}

.task-container {
  width: 100%;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
  position: relative;
}

h1 {
  color: #f0002c;
  padding: 10px;
}

/* Анимации для TransitionGroup */
.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}

.list-move {
  transition: transform 0.5s ease;
}

.list-enter-from {
  opacity: 0;
  transform: translateY(30px) scale(0.8);
}

.list-enter-to {
  opacity: 1;
  transform: translateY(0) scale(1);
}

.list-leave-to {
  opacity: 0;
  transform: translateX(-30px) scale(0.8);
}

.list-leave-active {
  position: absolute;
  width: 100%;
}

.new-task {
  animation: highlight 0.5s ease;
}

@keyframes highlight {
  0% {
    background-color: rgba(240, 0, 44, 0.1);
    box-shadow: 0 0 0 2px rgba(240, 0, 44, 0.3);
  }
  100% {
    background-color: transparent;
    box-shadow: none;
  }
}
</style>