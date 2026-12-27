<!-- One guest in front of the camera, drawn around the center of the head. -->
<script setup>
defineProps({
    x: { type: Number, required: true },
    y: { type: Number, required: true },
    skin: { type: String, default: "#f0c39a" },
    hair: { type: String, default: "#4a2c1d" },
    shirt: { type: String, default: "#408ece" },
    blink: Boolean,
    hat: Boolean,
});
</script>

<template>
    <g :transform="`translate(${x} ${y})`">
        <path d="M-66 200V112C-66 62-36 46 0 46S66 62 66 112V200Z" :fill="shirt" />
        <rect x="-13" y="28" width="26" height="28" rx="11" :fill="skin" />
        <circle r="40" :fill="skin" />
        <path
            d="M-42 4C-48-30-22-49 2-48C30-48 48-28 42 4C36-14 24-22 14-28C0-14-22-10-36-12C-39-8-41-3-42 4Z"
            :fill="hair"
        />
        <g fill="none" stroke="#2a2a2e" stroke-width="3" stroke-linecap="round">
            <path v-if="blink" d="M-21 2q7 7 14 0M7 2q7 7 14 0" />
            <path d="M-13 18q13 12 26 0" />
        </g>
        <g v-if="!blink" fill="#2a2a2e">
            <circle cx="-14" cy="3" r="4" />
            <circle cx="14" cy="3" r="4" />
        </g>
        <g v-if="hat" transform="translate(6 -42) rotate(12)">
            <path d="M-22 0L0-52L22 0Z" fill="#d4537e" />
            <path d="M-13-21L9-30M-18-9L17-18" stroke="#fac775" stroke-width="5" />
            <circle cy="-54" r="8" fill="#fac775" />
        </g>
    </g>
</template>
