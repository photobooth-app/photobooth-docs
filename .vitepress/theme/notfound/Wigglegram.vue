<!-- A wigglegram of the missing page: four cameras, shown back and forth. -->
<script setup>
import { computed, onMounted, onUnmounted, ref } from "vue";
import Frame from "./Frame.vue";

const frames = [0, 1, 2, 3, 2, 1];
const step = ref(0);
const playing = ref(false);
let timer;

// -1.5 .. 1.5: position of the current camera relative to the middle
const offset = computed(() => frames[step.value] - 1.5);

function stop() {
    clearInterval(timer);
    playing.value = false;
}

function play() {
    playing.value = true;
    timer = setInterval(() => (step.value = (step.value + 1) % frames.length), 130);
}

onMounted(() => {
    if (!window.matchMedia("(prefers-reduced-motion: reduce)").matches) play();
});
onUnmounted(stop);
</script>

<template>
    <Frame title="We checked from four angles." text="Still not there.">
        <svg
            viewBox="0 0 480 300"
            role="img"
            aria-label="Wigglegram of a big 404 in an empty photo set"
        >
            <rect width="480" height="300" fill="#0c447c" />
            <!-- the layers move against each other, the number stays nearly in focus -->
            <g :transform="`translate(${offset * -8} 0)`">
                <path
                    d="M-30 0h34v240h-34zM50 0h34v240H50zM130 0h34v240h-34zM210 0h34v240h-34zM290 0h34v240h-34zM370 0h34v240h-34zM450 0h34v240h-34z"
                    fill="#185fa5"
                />
            </g>
            <rect y="228" width="480" height="72" fill="#2c2c2c" />
            <g :transform="`translate(${offset * 2} 0)`">
                <ellipse cx="240" cy="242" rx="135" ry="11" fill="#111" />
                <text x="240" y="195" class="big">404</text>
            </g>
            <g :transform="`translate(${offset * 16} 0)`">
                <path d="M72 138q-14 70 10 170" fill="none" stroke="#ddd" stroke-width="2" />
                <ellipse cx="72" cy="100" rx="32" ry="40" fill="#d4537e" />
                <path
                    d="M62 82q-10 8-10 22"
                    fill="none"
                    stroke="#f4c0d1"
                    stroke-width="5"
                    stroke-linecap="round"
                />
                <path
                    d="M350 244h90M362 244l-12 56M428 244l12 56"
                    stroke="#ba7517"
                    stroke-width="11"
                    stroke-linecap="round"
                />
                <path d="M370 238l26-60 26 60z" fill="#fac775" />
                <path d="M384 206l22-9M376 224l40-14" stroke="#d4537e" stroke-width="5" />
                <circle cx="396" cy="176" r="8" fill="#d4537e" />
            </g>
        </svg>

        <template #actions>
            <button type="button" class="button" @click="playing ? stop() : play()">
                {{ playing ? "Pause" : "Play" }}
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
</style>
