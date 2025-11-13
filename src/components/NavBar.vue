<template>
  <div class="nav-bar">
    <h1>ToDo</h1>
    <Dialog v-if="toShow" @close="close">
      <Form 
      submit-button-text="Добавить"
      @submit="submit">
    </Form>
    </Dialog>
    <CustomButton @click="toShow = true">Создать</CustomButton>
    <CustomButton @click="deleteCompleted" style="width: 170px;">Удалить завершенные</CustomButton>
    <Select v-model="filter" :options="filterOptions"></Select>
    <Select v-model="sortBy" :options="sortOptions"></Select>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import CustomButton from './UI/CustomButton.vue';
import Select from './UI/Select.vue';
import Dialog from './UI/Dialog.vue';
import Form from './UI/Form.vue';

const emit = defineEmits(['submit, changeFilter', 'deleteCompleted, sortChanged'])

const toShow = ref(false)
const sortBy = ref('date-desc')
const filter = ref('all')

const filterOptions = [
  {value: 'all', name: "все"},
  {value: 'active', name: "активные"},
  {value: 'completed', name: "завершенные"},
  {value: 'today', name: "сегодня"},
  {value: 'beforeNow', name: "просроченные"},
  {value: 'afterNow', name: "предстоит"},
]
const sortOptions = [
  {value: 'date-desc', name: "новые сначала"},
  {value: 'date-asc', name: "старые сначала"},
  {value: 'title-asc', name: "по названию (А-Я)"},
  {value: 'title-desc', name: "по названию (Я-А)"},
]

watch(sortBy, (newSort) => {
  emit('sortChanged', newSort)
})

const close = () => {
  toShow.value = false
}

const submit = (task) => {
  console.log(task)
   emit('create', task)
   toShow.value = false 
}

const deleteCompleted = () => {
   emit('deleteCompleted')
}

watch(filter, (newFilter) => {
  emit('changeFilter', newFilter)
})
</script>

<style scope>
h1 {
  color: #f0002c;
}
.nav-bar {
  z-index: 30;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  display: flex;
  gap: 12px;
  justify-content: start;
  align-items: center;
  border-bottom: 2px solid #f0002c;
  padding: 12px;
  background-color: rgba(255, 166, 182, 0.4);
}
</style>