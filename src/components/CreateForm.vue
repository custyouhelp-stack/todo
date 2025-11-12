<template>
  <div class="blur" @click="handleBackdropClick">
    <div class="form-container" @click.stop>
      <form>
        <input
          placeholder="Введите название"
          type="text" 
          v-model="title"
         ></input>
        <input 
          placeholder="Добавьте описание" 
          style="height: 250px;"
          type="text" 
          v-model="description"
        ></input>
        <DatePicker 
          @handle-date-change="handleDateChange"></DatePicker>
        <CustomButton 
          type="button" 
          style="margin-top: auto;"
          @click="create"
        >Добавить</CustomButton>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue'
import DatePicker from './UI/DatePicker.vue';
import CustomButton from './UI/CustomButton.vue';

const title = ref('')
const description = ref('')
const dateTo = ref('')


const emit = defineEmits(['toClose', 'handleDateChange', 'create'])

const handleBackdropClick = (event) => {
  if (event.target.classList.contains('blur')) {
    toClose()
  }
}

const handleDateChange = (date) => {
  dateTo.value = date
}

const create = () => {
   const task = {
    id: Date.now(),
    title: title.value,
    description: description.value,
    dateTo: dateTo.value, 
    completed: false, 
  }
  emit('create', task)
  toClose()
}
const toClose = () => {
  emit('toClose', false)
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
  form {
    width: 400px;
    height: 500px;
    background: white;
    border: 2px solid #f0002c;
    border-radius: 25px;
    padding: 30px;
    display: flex;
    flex-direction: column;
    gap: 20px;
    z-index: 10;
  }
  input {
    height: 30px;
    width: 100%;
    border-radius: 15px;
    border: 1px solid #f0002c;
    padding: 10px;
    color: black;
  }
  
</style>