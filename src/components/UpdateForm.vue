<template>
  <div class="blur" @click="handleBackdropClick">
    <div class="form-container" @click.stop>
      <form @submit.prevent="update">
        <input
          placeholder="Введите название"
          type="text" 
          v-model="title"
        >
        <textarea 
          placeholder="Добавьте описание" 
          style="height: 250px;"
          v-model="description"
        ></textarea>
        <DatePicker 
          @date-selected="handleDateChange"
          :model-value="dateTo"
        ></DatePicker>
        <CustomButton 
          type="submit" 
          style="margin-top: auto;"
        >Изменить</CustomButton>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import DatePicker from './UI/DatePicker.vue';
import CustomButton from './UI/CustomButton.vue';

const props = defineProps({
  task: {  
    type: Object,
    required: true,
  },
})

const title = ref(props.task?.title || '')
const description = ref(props.task?.description || '')
const dateTo = ref(props.task?.dateTo || '')

const emit = defineEmits(['toClose', 'update'])

watch(() => props.task, (newTask) => {
  if (newTask) {
    title.value = newTask.title || ''
    description.value = newTask.description || ''
    dateTo.value = newTask.dateTo || ''
  }
}, { immediate: true })

const handleBackdropClick = (event) => {
  if (event.target.classList.contains('blur')) {
    toClose()
  }
}

const handleDateChange = (date) => {
  dateTo.value = date
}

const update = () => {
  const updatedTask = {
    id: props.task.id, 
    title: title.value, 
    description: description.value,
    dateTo: dateTo.value, 
    completed: props.task.completed || false,
  }
  
  emit('update', updatedTask)
  toClose()
}

const toClose = () => {
  emit('toClose') 
}
</script>

<style scoped>
.blur {
  position: fixed;
  display: flex;
  bottom: 0;
  top: 0;
  left: 0;
  right: 0;
  background-color: rgba(0, 0, 0, 0.5);
  z-index: 1;
  justify-content: center;
  align-items: center;
}

.form-container {
  background: white;
  border: 2px solid #f0002c;
  border-radius: 25px;
  padding: 30px;
}

form {
  width: 400px;
  height: 500px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

input, textarea {
  width: 100%;
  border-radius: 15px;
  border: 1px solid #f0002c;
  padding: 10px;
  color: black;
}

input {
  height: 30px;
}

textarea {
  resize: vertical;
  min-height: 100px;
}
</style>