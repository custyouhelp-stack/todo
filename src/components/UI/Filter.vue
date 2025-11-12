<template>
  <select :value="modelValue" @change="changeFilter">
    <option v-for="option in options" :key="option.value" :value="option.value">
      {{ option.name }}
    </option>
  </select>
</template>

<script setup>
const emit = defineEmits(['update:modelValue'])

const props = defineProps({
  modelValue: {
    type: String,
    required: true
  },
  options: {
    type: Array,
    required: true
  },
})

const changeFilter = (event) => {
  emit('update:modelValue', event.target.value) 
}
</script>

<style scoped>
  * {
    color: black;
  }
  select {
    height: 30px;
    border-radius: 15px;
    border: 1px solid #f0002c;
    color: black;
    padding-left: 10px;
  }
</style>