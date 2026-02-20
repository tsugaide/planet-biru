<template>
  <section
    class="w-full h-screen bg-primary flex justify-center relative"
    ref="container"
  >
    <div class="md:mt-50 mt-30">
      <div class="leading-none flex flex-col gap-4 items-center">
        <div class="overflow-hidden">
          <h1
            class="font-climate text-white md:text-9xl text-6xl text-center translate-y-full"
            ref="pb"
          >
            Planet <br class="block md:hidden" />biru .
          </h1>
        </div>
        <div class="overflow-hidden">
          <p
            class="font-poppins md:text-3xl md:py-3 py-1 text-primary bg-white font-bold text-center md:w-200 w-60 translate-y-full"
            ref="desc"
          >
            WE ARE CREATE MEMORABLE MEDIA PROMOTION
          </p>
        </div>
      </div>
      <div
        class="flex items-center justify-center md:gap-30 gap-15 mt-15 text-white"
      >
        <div class="overflow-hidden">
          <a
            ref="work"
            href="/work"
            class="font-poppins cursor-pointer -skew-x-12 text-2xl flex items-center gap-1 relative font-light after:content-[''] after:w-0 after:h-0 after:bg-white hover:after:w-3 hover:after:h-3 after:rounded-full after:transition-all after:duration-200 translate-y-full"
          >
            Our Work
          </a>
        </div>
        <div class="overflow-hidden">
          <a
            ref="order"
            href="https://wa.me/6281220406565"
            class="font-poppins cursor-pointer -skew-x-12 text-2xl flex items-center gap-1 relative font-light after:content-[''] after:w-0 after:h-0 after:bg-white hover:after:w-3 hover:after:h-3 after:rounded-full after:transition-all after:duration-200 translate-y-full"
          >
            Order Now
          </a>
        </div>
      </div>
    </div>
    <div class="flex flex-col items-center absolute bottom-0 left-0">
      <img src="/images/icon1.webp" alt="icon1" class="w-15" />
      <img src="/images/icon2.webp" alt="icon2" class="w-15" />
    </div>
    <div class="flex items-center absolute bottom-0 right-0">
      <img src="/images/icon1.webp" alt="icon1" class="w-15 rotate-90" />
      <img src="/images/icon2.webp" alt="icon2" class="w-15 rotate-90" />
    </div>
  </section>
</template>
<script setup>
import { ref, onMounted } from "vue";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

const container = ref(null);
const pb = ref(null);
const desc = ref(null);
const work = ref(null);
const order = ref(null);

onMounted(() => {
  const tl = gsap.timeline({
    defaults: {
      ease: "power4.out",
    },
  });

  tl.to(pb.value, { y: 0, duration: 1.1 }, "+=0.3")
    .to(desc.value, { y: 0, duration: 1.1 }, "-=0.4")
    .to([work.value, order.value], { y: 0, duration: 1.1 }, "-=0.4");
});
</script>
