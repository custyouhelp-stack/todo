<template>
  <button class="btn">
   <slot></slot>
  </button>
</template>

<script setup>

</script>

<style scoped>
    .btn{
        height: 30px;
        width: 80px;
        border-radius: 15px;
        text-align: center;
        font-weight: 700;
        color: #f71111;
        border: none;
        cursor: pointer;
    }
</style>