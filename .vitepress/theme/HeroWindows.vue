<!-- Home page hero: the app shown in two browser windows. -->
<script setup>
import { withBase } from "vitepress";

const windows = [
    {
        cls: "back",
        url: "photobooth:8000/#/gallery",
        src: "/assets/hero/gallery.webp",
        alt: "Gallery of the photobooth app",
    },
    {
        cls: "front",
        url: "photobooth:8000",
        src: "/assets/hero/app.webp",
        alt: "Start screen of the photobooth app",
    },
];
</script>

<template>
    <div class="hero-windows">
        <div v-for="win in windows" :key="win.cls" class="window" :class="win.cls">
            <div class="bar" aria-hidden="true">
                <i></i><i></i><i></i>
                <span>{{ win.url }}</span>
            </div>
            <img :src="withBase(win.src)" :alt="win.alt" />
        </div>
    </div>
</template>

<style scoped>
.hero-windows {
    position: absolute;
    top: 54%;
    left: 50%;
    width: min(520px, 100%);
    aspect-ratio: 4 / 3;
    transform: translate(-50%, -50%);
}

.window {
    position: absolute;
    overflow: hidden;
    background: var(--vp-c-bg-elv);
    border: 1px solid var(--vp-c-divider);
    border-radius: 12px;
    box-shadow: 0 24px 50px -12px rgba(0, 0, 0, 0.35);
}

.back {
    top: 3%;
    right: 0;
    width: 66%;
}

.front {
    bottom: 3%;
    left: 0;
    width: 88%;
}

.bar {
    display: flex;
    align-items: center;
    gap: 6px;
    height: 30px;
    padding: 0 12px;
    background: var(--vp-c-bg-soft);
}

.bar i {
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background: #ff5f57;
}

.bar i:nth-child(2) {
    background: #febc2e;
}

.bar i:nth-child(3) {
    background: #28c840;
}

.bar span {
    flex: 1;
    overflow: hidden;
    margin-left: 10px;
    padding: 0 10px;
    border-radius: 6px;
    background: var(--vp-c-bg);
    color: var(--vp-c-text-2);
    font-size: 11px;
    line-height: 20px;
    white-space: nowrap;
}

img {
    display: block;
    width: 100%;
}

/* The hero leaves little room next to the text here: use some of the page margin */
@media (min-width: 960px) and (max-width: 1151px) {
    .hero-windows {
        left: calc(50% + 32px);
        width: calc(100% + 64px);
    }
}

@media (max-width: 959px) {
    .hero-windows {
        top: 50%;
        width: min(360px, 100%);
    }
}
</style>
