<template>
  <nav
    class="w-full flex justify-between items-center px-10 py-3 fixed top-0 z-50 mix-blend-difference"
  >
    <a href="/" class="cursor-pointer">
      <img src="/images/logo.webp" alt="logo planet biru" />
    </a>
    <p
      @click="isOpen = !isOpen"
      class="font-climate text-lg flex items-center gap-1 text-white after:content-[''] after:w-0 after:h-0 after:bg-white hover:after:w-3 hover:after:h-3 after:rounded-full after:transition-all after:duration-200 cursor-pointer"
    >
      Menu
    </p>
  </nav>
  <div
    class="w-full bg-primary h-screen fixed z-40 transition-all duration-700"
    :class="[isOpen ? 'translate-y-0' : '-translate-y-full']"
  >
    <div class="flex flex-col gap-10 items-center py-30">
      <div class="overflow-hidden leading-none">
        <a
          href="/"
          :class="[isOpen ? 'tranlsate-y-0 delay-500' : '-translate-y-full']"
          class="font-climate transition-all duration-500 text-5xl flex items-center justify-center gap-1 text-white after:content-[''] after:w-0 after:h-0 after:bg-white hover:after:w-6 hover:after:h-6 after:rounded-full after:transition-all after:duration-200 cursor-pointer"
          >Home</a
        >
      </div>
      <div class="overflow-hidden leading-none">
        <a
          href="/about"
          :class="[isOpen ? 'tranlsate-y-0 delay-500' : '-translate-y-full']"
          class="font-climate transition-all duration-500 text-5xl flex items-center justify-center gap-1 text-white after:content-[''] after:w-0 after:h-0 after:bg-white hover:after:w-6 hover:after:h-6 after:rounded-full after:transition-all after:duration-200 cursor-pointer"
          >About</a
        >
      </div>
      <div class="overflow-hidden leading-none">
        <a
          href="/work"
          :class="[isOpen ? 'tranlsate-y-0 delay-500' : '-translate-y-full']"
          class="font-climate transition-all duration-500 text-5xl flex items-center justify-center gap-1 text-white after:content-[''] after:w-0 after:h-0 after:bg-white hover:after:w-6 hover:after:h-6 after:rounded-full after:transition-all after:duration-200 cursor-pointer"
          >Work</a
        >
      </div>
      <div class="overflow-hidden leading-none">
        <a
          href="/"
          :class="[isOpen ? 'tranlsate-y-0 delay-500' : '-translate-y-full']"
          class="font-climate transition-all duration-500 text-5xl flex items-center justify-center gap-1 text-white after:content-[''] after:w-0 after:h-0 after:bg-white hover:after:w-6 hover:after:h-6 after:rounded-full after:transition-all after:duration-200 cursor-pointer"
          >Order</a
        >
      </div>
    </div>
  </div>
</template>
<script setup>
import { ref } from "vue";

const isOpen = ref(null);
</script>
