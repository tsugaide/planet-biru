<template>
  <section ref="container" class="mt-50">
    <div class="w-full h-screen bg-primary relative overflow-hidden">
      <img
        src="/images/work/1.png"
        class="img img1 absolute left-10 md:bottom-0 bottom-20 z-20 w-30 lg:w-70"
      />
      <img
        src="/images/work/2.png"
        class="img img2 absolute left-60 md:bottom-0 bottom-20 z-20 w-30 lg:w-70"
      />
      <img
        src="/images/work/3.png"
        class="img img3 absolute md:right-120 right-10 w-30 lg:w-70 md:bottom-0 bottom-20"
      />
      <img
        src="/images/work/4.png"
        class="img img4 absolute right-20 md:bottom-0 bottom-20 z-20 w-30 lg:w-70"
      />
      <img
        src="/images/work/5.png"
        class="img img5 absolute left-20 md:bottom-0 bottom-40 w-30 lg:w-70"
      />
      <img
        src="/images/work/6.png"
        class="img img6 absolute right-40 md:bottom-0 bottom-20 w-30 lg:w-70"
      />
    </div>
    <a
      href="/work"
      class="font-climate mt-10 ml-10 transition-all duration-500 text-5xl flex items-center justify-center gap-1 text-primary after:content-[''] after:w-0 after:h-0 after:bg-primary hover:after:w-6 hover:after:h-6 after:rounded-full after:transition-all after:duration-200 cursor-pointer"
      >See All</a
    >
  </section>
</template>

<script setup>
import { onMounted, ref } from "vue";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

const container = ref(null);

onMounted(() => {
  const tl = gsap.timeline({
    scrollTrigger: {
      trigger: container.value,
      start: "top top",
      end: "+=400%",
      scrub: true,
      pin: true,
    },
  });
  tl.fromTo(".img1", { yPercent: 200 }, { yPercent: -400, ease: "none" }, 0);

  tl.fromTo(".img2", { yPercent: 300 }, { yPercent: -400, ease: "none" }, 0.1);

  tl.fromTo(".img3", { yPercent: 400 }, { yPercent: -470, ease: "none" }, 0.2);

  tl.fromTo(".img4", { yPercent: 500 }, { yPercent: -400, ease: "none" }, 0.3);

  tl.fromTo(".img5", { yPercent: 600 }, { yPercent: -400, ease: "none" }, 0.4);

  tl.fromTo(".img6", { yPercent: 700 }, { yPercent: -400, ease: "none" }, 0.5);
});
</script>
