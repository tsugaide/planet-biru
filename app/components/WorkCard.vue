<template>
  <div
    class="w-full flex flex-col gap-5"
    :class="[props.isReverse ? 'lg:flex-row-reverse' : 'lg:flex-row']"
  >
    <div class="lg:w-110 w-full h-100 lg:h-screen bg-primary px-8 py-5">
      <h1
        class="text-white w-full font-climate text-6xl pt-30 h-full border-b-4 whitesp"
      >
        {{ props.title1 }} <br />{{ props.title2 }}
      </h1>
    </div>

    <div
      ref="imageContainer"
      class="bg-white lg:columns-4 columns-2 lg:gap-8 gap-2 px-2 flex-1"
    >
      <img
        v-for="img in props.image"
        :key="img"
        :src="`/images/work/${img}`"
        alt=""
        class="object-cover mb-4 w-full work-image"
      />
    </div>
  </div>
</template>

<script setup>
import { onMounted, ref } from "vue";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

const imageContainer = ref(null);

const props = defineProps({
  title1: String,
  title2: String,
  image: Array,
  isReverse: {
    default: false,
    type: Boolean,
  },
});

onMounted(() => {
  const images = imageContainer.value.querySelectorAll(".work-image");

  gsap.from(images, {
    opacity: 0,
    duration: 0.8,
    stagger: 0.2,
    ease: "power2.out",
    scrollTrigger: {
      trigger: imageContainer.value,
      start: "top 80%",
      toggleActions: "play none none none",
    },
  });
});
</script>
