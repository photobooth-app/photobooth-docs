<!-- Common layout of the 404 scenes: viewfinder, texts and the way back home. -->
<script setup>
import { withBase } from "vitepress";

defineProps({
    title: { type: String, required: true },
    text: { type: String, required: true },
});
</script>

<template>
    <div class="frame">
        <div class="viewfinder">
            <slot />
            <svg class="corners" viewBox="0 0 480 300" aria-hidden="true">
                <path d="M18 48V18H48M432 18H462V48M462 252V282H432M48 282H18V252" />
            </svg>
        </div>

        <p class="code">404 · Page not found</p>
        <div aria-live="polite" aria-atomic="true">
            <h1>{{ title }}</h1>
            <p class="text">{{ text }}</p>
        </div>

        <div class="actions">
            <slot name="actions" />
        </div>
        <a class="home" :href="withBase('/')">Back to start</a>
    </div>
</template>

<style scoped>
.frame {
    display: flex;
    flex-direction: column;
    align-items: center;
    max-width: 560px;
    margin: 0 auto;
}

/* a dark photo booth in light and dark mode alike */
.viewfinder {
    position: relative;
    overflow: hidden;
    width: 100%;
    aspect-ratio: 480 / 300;
    border-radius: 16px;
    background: #1b1b1f;
}

.viewfinder :deep(svg) {
    display: block;
    width: 100%;
    height: 100%;
}

.corners {
    position: absolute;
    inset: 0;
    pointer-events: none;
    fill: none;
    stroke: #fff;
    stroke-width: 3;
}

.code {
    margin-top: 24px;
    color: var(--vp-c-text-2);
    font-size: 13px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
}

h1 {
    margin-top: 4px;
    font-size: 28px;
    font-weight: 700;
    line-height: 36px;
}

.text {
    color: var(--vp-c-text-2);
}

.actions {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 96px;
    margin-top: 16px;
}

.actions :deep(.button) {
    padding: 8px 22px;
    border-radius: 999px;
    background: var(--vp-c-brand-3);
    color: #fff;
    font-weight: 600;
}

.actions :deep(.button:hover) {
    background: var(--vp-c-brand-2);
}

.home {
    margin-top: 12px;
    color: var(--vp-c-brand-1);
    font-weight: 500;
}

.home:hover {
    text-decoration: underline;
}
</style>
