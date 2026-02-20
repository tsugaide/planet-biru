<template>
  <div class="md:mx-20 mx-3 cursor-pointer flex flex-col text-black">
    <div
      class="flex items-center justify-between bg-white z-20 relative overflow-hidden"
      @click="isOpen = !isOpen"
    >
      <h1
        class="font-poppins font-bold md:t-7xl text-4xl -translate-y-50"
        ref="title"
      >
        {{ props.judul }}
      </h1>
      <Icon
        name="line-md:arrow-small-right"
        class="md:w-20 w-10 h-10 md:h-20 transition-all duration-500"
        :class="[isOpen ? 'rotate-90' : 'rotate-0']"
      />
    </div>
    <div
      class="overflow-hidden border-b border-black pb-4 transition-all duration-1500"
      :class="[isOpen ? 'max-h-96' : 'max-h-0']"
    >
      <p class="font-poppins md:text-xl text-sm pt-3 pr-15">
        {{ props.desc }}
      </p>
    </div>
  </div>
</template>
<script setup>
import { ref, onMounted } from "vue";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

const title = ref(null);
const isOpen = ref(false);

const props = defineProps({
  judul: String,
  desc: String,
});

onMounted(() => {
  gsap.to(title.value, {
    y: 0,
    duration: 0.9,
    ease: "power4.out",
    scrollTrigger: {
      trigger: title.value,
      start: "top 80%",
    },
  });
});
</script>
