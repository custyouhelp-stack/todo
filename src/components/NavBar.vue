<template>
  <div class="nav-bar">
    <CreateForm v-if="toShow" @to-close="toClose" @create="create"></CreateForm>
    <CustomButton @click="toShow = true">Создать</CustomButton>
    <CustomButton @click="deleteCompleted" style="width: 170px;">Удалить завершенные</CustomButton>
    <Filter v-model="filter" :options="options"></Filter>
    <Sort v-model="sortBy" :options="sortOptions"></Sort>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import CreateForm from './CreateForm.vue';
import Filter from './UI/Filter.vue';
import CustomButton from './UI/CustomButton.vue';
import Sort from './UI/Sort.vue';

const emit = defineEmits(['create, changeFilter', 'deleteCompleted, sortChanged'])

const toShow = ref(false)
const sortBy = ref('date-desc')
const filter = ref('all')

const options = [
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

const toClose = () => {
  toShow.value = false
}

const create = (task) => {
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
.nav-bar {
  display: flex;
  gap: 12px;
}
</style>