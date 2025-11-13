<template>
  <div class="task-block" :class="{
    'completed': task.complete,
    'todo': !task.complete
  }">
    <div class="content-task">        
        <h1>{{ task.title }}</h1>
        <p>{{ task.description }}</p>
    </div>
    <div class="info-actions-task">
        <div class="date-container">
            <span> date: {{ task.dateTo < new Date().toISOString().split('T')[0] ? "ПРОСРОЧЕНА" : task.dateTo }}</span>
        </div>
        <div class="task-btns-container">  
            <CustomButton @click="toggleTaskCompletion">{{ task.complete ? "ToDo" : "Complete" }}</CustomButton>
            <CustomButton @click="deleteTask">Delete</CustomButton>
            <CustomButton @click="openUpdate">Change</CustomButton>
        </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue'
import CustomButton from './UI/CustomButton.vue'


const props = defineProps({
  task: {
    type: Object,
    required: true
  },
  show: {
    type: Boolean,
    required: true
  },
})

const openUpdate = () => {
  emit('openUpdate', props.task)
}

const emit = defineEmits(['deleteTask', 'toggleTaskCompletion'])

const deleteTask = () => {
  emit('deleteTask', props.task.id)
}

const toggleTaskCompletion = () => {
  emit('toggleTaskCompletion', props.task.id)
}

</script>

<style scoped>

.completed {
    border: 2px solid #00b41b;
    background-color: rgba(119, 192, 130, 0.4);
}

.todo {
    border: 2px solid #f0002c;
    background-color: rgba(255, 166, 182, 0.4);
}

.task-block {
    position: relative;
    width: 350px;
    height: 400px;
    padding: 20px;
    border-radius: 30px;
    backdrop-filter: blur(10px);
}
.info-actions-task {
    position: absolute;
    bottom: 20px;
}
.task-btns-container {
    display: flex;
    gap: 5px;
}
.date-container {
    display: flex;
    flex-direction: column;
    padding-bottom: 10px;
}

</style>