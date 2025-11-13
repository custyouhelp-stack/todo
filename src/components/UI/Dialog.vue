<template>
  <div class="blur" @click="handleBackdropClick">
    <div class="form-container" @click.stop>
      <slot></slot>
    </div>
  </div>
</template>

<script setup>
const emit = defineEmits(['close'])

const handleBackdropClick = (event) => {
  if (event.target.classList.contains('blur')) {
    emit('close')
  }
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
  z-index: 50;
  justify-content: center;
  align-items: center;
}

.form-container {
  background: white;
  border: 2px solid #f0002c;
  border-radius: 25px;
  padding: 30px;
}
</style>