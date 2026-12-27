<!-- 404 page: shows one of the scenes below, picked at random. -->
<script setup>
import { onMounted, shallowRef } from "vue";
import Buzzer from "./Buzzer.vue";
import LensCap from "./LensCap.vue";
import Wigglegram from "./Wigglegram.vue";

const scenes = [Buzzer, Wigglegram, LensCap];
const scene = shallowRef(null);

// pick in the browser only: the server renders a single 404.html for every visitor
onMounted(() => {
    scene.value = scenes[Math.floor(Math.random() * scenes.length)];
});
</script>

<template>
    <div class="not-found">
        <component :is="scene" v-if="scene" />
        <noscript>404 · Page not found</noscript>
    </div>
</template>

<style scoped>
.not-found {
    min-height: 640px;
    padding: 40px 24px 64px;
    text-align: center;
}
</style>
