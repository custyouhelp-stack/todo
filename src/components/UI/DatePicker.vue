<template>
  <div class="date-picker">
    <label class="date-picker-label">Выберите дату:</label>
    <input 
      type="date" 
      v-model="selectedDate"
      @change="handleDateChange"
      placeholder="formattedDate"
      class="date-picker-input"
    />
    <div v-if="selectedDate" class="date-picker-preview">
      Выбрано: {{ formattedDate }}
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const emit = defineEmits(['handleDateChange'])

const selectedDate = ref('')

const formattedDate = computed(() => {
  if (!selectedDate.value) return ''
  return new Date(selectedDate.value).toLocaleDateString('ru-RU')
})

const handleDateChange = () => {
  emit('handleDateChange', formattedDate)
}
</script>

<style scoped>
.date-picker {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.date-picker-label {
  font-weight: 500;
  color: #333;
}

.date-picker-input {
  padding: 10px;
  border: 1px solid #f0002c;
  border-radius: 15px;
  font-size: 16px;
  outline: none;
}

.date-picker-input:focus {
  border-color: #d00026;
  box-shadow: 0 0 0 2px rgba(240, 0, 44, 0.1);
}

.date-picker-preview {
  font-size: 14px;
  color: #666;
}
</style>