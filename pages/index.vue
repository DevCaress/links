<script setup lang="ts">
import instagram from "~/assets/instagram.png";
import tiktok from "~/assets/tiktok.png";
import github from "~/assets/github.png";
import linkedin from "~/assets/linkedin.png";
import youtube from "~/assets/youtube.png";
import twitter from "~/assets/twitter.png";
import facebook from "~/assets/facebook.png";
import MainLayout from "~/layouts/MainLayout.vue";

const { data: videos } = await useFetch("/api/youtube");

const btns = ref([
  {
    text: "✨ AI Wrapped 2026 ✨",
    link: "https://ai-wrapped.caress.dev",
    featured: true,
  },
  { 
    text: "Monitor RD280U de BenQ",
    link: "https://www.benq.com/es-mx/monitor/programming/rd280u.html",
  },
  {
    text: "Guía para entrevistas de programación 💻💻💻",
    link: "https://github.com/DevCaress/guia-entrevistas-de-programacion",
  },
  {
    text: "Mi conferencía sobre NPM y manejo de dependencias 🤫🤫🤫",
    link: "https://youtu.be/RBbCjDF1lUM?si=jy0d9-xDmU8u_lGI",
  },
  {
    text: "Mi curso de programación básica (Gratis) 🚀🚀🚀",
    link: "https://www.youtube.com/watch?v=RtudmQ5rLCg&list=PLxvYdwV3tpkCwPcMyQslsXWFsVfY7P584",
  },
  {
    text: "Mi Curriculum (resume) 📄📄📄",
    link: "https://caress.dev/DanielEnriquezCV.pdf",
  },
  {
    text: "Grupo de whatsapp 😎😎😎",
    link: "https://chat.whatsapp.com/CPCxwccekLO8po57XTdAsA",
  },
]);

const icons = [
  { name: instagram, link: "https://www.instagram.com/DevCaress" },
  { name: tiktok, link: "https://www.tiktok.com/@DevCaress" },
  { name: github, link: "https://github.com/DevCaress" },
  { name: linkedin, link: "https://linkedin.com/in/daniel-enriquez-lucas/" },
  {
    name: youtube,
    link: "https://www.youtube.com/channel/UCX1BEJAE6Mx9Tz6ty28oJWQ",
  },
  { name: twitter, link: "https://twitter.com/DevCaress" },
  { name: facebook, link: "https://www.facebook.com/DevCaress" },
];
</script>

<template>
  <MainLayout class="bg-black min-h-screen pt-10">
    <section class="img-container mb-4">
      <img class="w-40 h-40 rounded-full" src="~/assets/caress.jpg" alt="Profile picture" />
    </section>

    <section class="img-container gap-3">
      <IconBtn v-for="(item, index) in icons" :key="index" :name="item.name" :link="item.link" />
    </section>

    <section v-if="videos?.length" class="links-container">
      <h2 class="text-white text-xl font-bold">Últimos videos</h2>
      <div class="video-carousel">
        <VideoCard v-for="video in videos" :key="video.id"
          class="video-slide" :title="video.title" :link="video.link" :thumbnail="video.thumbnail" />
      </div>
    </section>

    <section class="links-container">
      <LinkBtn v-for="(item, index) in btns" :key="index" :text="item.text" :link="item.link" :featured="item.featured" />
    </section>
  </MainLayout>
</template>
<style>
.links-container {
  @apply flex flex-col items-center justify-center gap-4 mt-4 w-11/12 md:w-4/6 max-w-screen-md mx-auto;
}

.img-container {
  @apply flex items-center justify-center;
}

.video-carousel {
  @apply flex gap-4 w-full overflow-x-auto snap-x snap-mandatory pb-2
         md:grid md:grid-cols-3 md:overflow-visible md:pb-0;
  scrollbar-width: none;
}
.video-carousel::-webkit-scrollbar { display: none; }
.video-slide {
  @apply shrink-0 basis-[85%] snap-center md:basis-auto;
}
</style>
