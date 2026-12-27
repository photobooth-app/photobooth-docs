<!-- The viewfinder stays black until the lens cap is removed. -->
<script setup>
import { ref } from "vue";
import Frame from "./Frame.vue";

const removed = ref(false);
</script>

<template>
    <Frame
        :title="removed ? 'Much better.' : 'It\'s all black.'"
        :text="removed ? 'Still no page, though.' : 'Did you remove the lens cap?'"
    >
        <svg
            viewBox="0 0 480 300"
            role="img"
            :aria-label="removed ? 'A big 404' : 'A lens cap covering the lens'"
            :class="{ removed }"
        >
            <rect width="480" height="300" fill="#0c447c" />
            <path
                d="M10 0h34v300H10zM90 0h34v300H90zM170 0h34v300h-34zM250 0h34v300h-34zM330 0h34v300h-34zM410 0h34v300h-34z"
                fill="#185fa5"
            />
            <text x="240" y="195" class="big">404</text>
            <rect class="dark" width="480" height="300" fill="#000" />
            <g class="cap" @click="removed = true">
                <circle
                    cx="240"
                    cy="150"
                    r="118"
                    fill="#2c2c2e"
                    stroke="#58585c"
                    stroke-width="4"
                />
                <circle
                    cx="240"
                    cy="150"
                    r="96"
                    fill="none"
                    stroke="#47474b"
                    stroke-width="12"
                    stroke-dasharray="4 6"
                />
                <circle cx="240" cy="150" r="74" fill="#232326" />
                <text x="240" y="146" class="label">LENS CAP</text>
                <text x="240" y="176" class="size">⌀ 404 mm</text>
            </g>
        </svg>

        <template #actions>
            <button type="button" class="button" @click="removed = !removed">
                {{ removed ? "Put it back" : "Remove lens cap" }}
            </button>
        </template>
    </Frame>
</template>

<style scoped>
.big {
    fill: #fff;
    font-size: 130px;
    font-weight: 700;
    text-anchor: middle;
}

.label {
    fill: #c4c4c8;
    font-size: 22px;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-anchor: middle;
}

.size {
    fill: #8e8e93;
    font-size: 15px;
    text-anchor: middle;
}

.dark {
    transition: opacity 0.5s ease-in 0.3s;
}

.cap {
    cursor: pointer;
    /* rotate around the center of the cap, not the corner of the picture */
    transform-box: fill-box;
    transform-origin: center;
    transition: transform 0.8s ease-in;
}

.removed .dark {
    opacity: 0;
}

.removed .cap {
    transform: translate(460px, 140px) rotate(70deg);
}

@media (prefers-reduced-motion: reduce) {
    .dark,
    .cap {
        transition: none;
    }
}
</style>
