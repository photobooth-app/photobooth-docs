<script setup>
import DefaultTheme from "vitepress/theme";
import { onContentUpdated } from "vitepress";
import mediumZoom from "medium-zoom";
import HeroWindows from "./HeroWindows.vue";
import NotFound from "./notfound/NotFound.vue";

const { Layout } = DefaultTheme;

let zoom;
onContentUpdated(() => {
  zoom ??= mediumZoom({ background: "rgba(0, 0, 0, 0.8)", margin: 8 });
  zoom.detach().attach("main :is(img[data-zoomable], figure img):not(a img, table img)");
});
</script>

<template>
  <Layout>
    <template #home-hero-image>
      <HeroWindows />
    </template>
    <template #not-found>
      <NotFound />
    </template>
  </Layout>
</template>

<style>
.medium-zoom-overlay,
.medium-zoom-image--opened {
  z-index: 999;
}
</style>