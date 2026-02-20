<template>
  <div
    class="md:w-38 md:h-21 w-18 h-11 p-3 border flex justify-center items-center border-dashed"
  >
    <img :src="`/images/client/${img}.webp`" :alt="img" />
  </div>
</template>
<script setup>
defineProps({
  img: String,
});
</script>
