<template>
  <section class="space-y-50 lg:space-y-50">
    <WorkCard
      title1="Merchan"
      title2="- dise"
      :image="[
        'merchandise/buku.webp',
        'merchandise/grabGelas.webp',
        'merchandise/slemanSouvenir.webp',
        'merchandise/lanyardGrab.webp',
        'merchandise/kalender.webp',
        'merchandise/menu.webp',
        'merchandise/souvenirTenis.webp',
        'merchandise/tumbler.webp',
      ]"
    />
    <WorkCard
      title1="Konvek"
      title2="- si"
      :image="[
        'konveksi/baju2.webp',
        'konveksi/baliho.webp',
        'konveksi/baliho3.webp',
        'konveksi/banner.webp',
        'konveksi/banner3.webp',
        'konveksi/bannerPakNo.webp',
        'konveksi/grabJacket.webp',
        'konveksi/vest.webp',
      ]"
      :is-reverse="true"
    />
    <WorkCard
      title1="Kontruk"
      title2="- si"
      :image="[
        'kontruksi/kfc.webp',
        'kontruksi/kfc2.webp',
        'kontruksi/masjidUGM.webp',
        'kontruksi/neon.webp',
        'kontruksi/neon2.webp',
        'kontruksi/neon3.webp',
        'kontruksi/neon4.webp',
        'kontruksi/neon5.webp',
      ]"
    />
  </section>
</template>
<script setup>
useSeoMeta({
  title: "Planet Biru - Our Work",
});
</script>
