<template>
  <select :value="modelValue" @change="selectValue">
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

const selectValue = (event) => {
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
  background: white;
  cursor: pointer;
  outline: none;
}

select:focus {
  border-color: #d00026;
  box-shadow: 0 0 0 2px rgba(240, 0, 44, 0.1);
}
</style>