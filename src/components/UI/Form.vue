<template>
  <form class="task-form" @submit.prevent="handleSubmit">
    <input
      placeholder="Введите название"
      type="text" 
      v-model="formData.title"
      required
    >
    <textarea 
      placeholder="Добавьте описание" 
      v-model="formData.description"
    ></textarea>
    <DatePicker 
      @date-selected="handleDateChange"
      :model-value="formData.dateTo"
    ></DatePicker>
    <CustomButton 
      type="submit" 
      class="submit-button"
      @click="handleSubmit"
    >{{ submitButtonText }}</CustomButton>
  </form>
</template>

<script setup>
import { reactive, watch } from 'vue'
import DatePicker from './DatePicker.vue'
import CustomButton from './CustomButton.vue'

const props = defineProps({
  task: {
    type: Object,
    default: null
  },
  submitButtonText: {
    type: String,
    default: 'Сохранить'
  }
})

const emit = defineEmits(['submit', 'update:modelValue'])

const formData = reactive({
  title: '',
  description: '',
  dateTo: ''
})

watch(() => props.task, (newTask) => {
  if (newTask) {
    formData.title = newTask.title || ''
    formData.description = newTask.description || ''
    formData.dateTo = newTask.dateTo || ''
  }
}, { immediate: true })

const handleDateChange = (date) => {
  formData.dateTo = date
}

const handleSubmit = () => {
  emit('submit', {
    ...formData,
    ...(props.task && { id: props.task.id }),
    ...(!props.task && { id: Date.now() }),
    ...(props.task && { completed: props.task.completed }),
    ...(!props.task && { completed: false })
  })
}
</script>

<style scoped>
.task-form {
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
  height: 250px;
  resize: vertical;
  min-height: 100px;
}

.submit-button {
  margin-top: auto;
}
</style>