<script setup>
import DefaultTheme from "vitepress/theme";
import { onContentUpdated } from "vitepress";
import mediumZoom from "medium-zoom";
import HeroWindows from "./HeroWindows.vue";
import NotFound from "./notfound/NotFound.vue";

const { Layout } = DefaultTheme;

let zoom;
onContentUpdated(() => {
  document.querySelector(".VPHome")?.setAttribute("role", "main");
  zoom ??= mediumZoom({ background: "rgba(0, 0, 0, 0.8)", margin: 8 }).on("opened", () => {
    // The full-size copy is visual only. Keep a single control in the tab order.
    const copy = document.querySelector(".medium-zoom-image--opened");
    if (copy) {
      copy.tabIndex = -1;
      copy.setAttribute("aria-hidden", "true");
    }
  });
  zoom.detach().attach("main :is(img[data-zoomable], figure img):not(a img, table img)");
  for (const image of zoom.getImages()) {
    image.tabIndex = 0;
    image.setAttribute("role", "button");
    image.setAttribute("aria-label", `Zoom image: ${image.alt}`);
  }
});

function handleZoomKey(event) {
  if (!event.target.matches("img.medium-zoom-image")) return;
  if (event.key === "Tab") zoom.close();
  if (!["Enter", " "].includes(event.key)) return;
  event.preventDefault();
  if (!event.repeat) zoom.toggle({ target: event.target });
}
</script>

<template>
  <Layout @keydown="handleZoomKey">
    <template #home-hero-image>
      <HeroWindows />
    </template>
    <template #not-found>
      <NotFound />
    </template>
  </Layout>
</template>

<style>
.medium-zoom-image:focus-visible {
  outline: 3px solid var(--vp-c-brand-1);
  outline-offset: 3px;
}

/* visibility: hidden would move keyboard focus to the body on zoom. */
.medium-zoom-image--hidden:focus {
  visibility: visible;
  opacity: 0;
}

.medium-zoom-overlay,
.medium-zoom-image--opened {
  z-index: 999;
}
</style>