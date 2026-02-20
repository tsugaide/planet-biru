<template>
  <div
    class="fixed hidden lg:block w-3 h-3 bg-white rounded-full mix-blend-difference z-50 translate-full"
    ref="cursor"
  ></div>
</template>
<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import gsap from "gsap";

const cursor = ref(null);

let xTo;
let yTo;

const move = (e) => {
  xTo(e.clientX);
  yTo(e.clientY);
};

onMounted(() => {
  xTo = gsap.quickTo(cursor.value, "x", {
    duration: 0.4,
    ease: "power4.out",
  });

  yTo = gsap.quickTo(cursor.value, "y", {
    duration: 0.4,
    ease: "power4.out",
  });

  window.addEventListener("mousemove", move);
});

onUnmounted(() => {
  window.removeEventListener("mousemove", move);
});
</script>
