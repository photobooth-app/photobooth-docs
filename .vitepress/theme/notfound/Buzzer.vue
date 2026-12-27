<!-- Every press of the buzzer takes another photo without the page on it. -->
<script setup>
import { computed, ref } from "vue";
import Frame from "./Frame.vue";
import Person from "./Person.vue";

const shots = [
    { title: "Press the buzzer.", text: "Maybe the page shows up." },
    { title: "Thumbs up.", text: "One thumb, right in front of the lens." },
    { title: "Everybody blinked.", text: "All three of them." },
    { title: "Hold still!", text: "The page moved." },
    { title: "Nice hat.", text: "The rest of the page is missing." },
    { title: "Too late.", text: "The page just left." },
    { title: "Okay.", text: "That page is not coming to the party." },
];

const shot = ref(0);
const presses = ref(0);
const done = computed(() => shot.value === shots.length - 1);

function press() {
    shot.value = done.value ? 0 : shot.value + 1;
    presses.value++;
}
</script>

<template>
    <Frame :title="shots[shot].title" :text="shots[shot].text">
        <svg viewBox="0 0 480 300" role="img" :aria-label="shots[shot].text">
            <rect width="480" height="300" fill="#0c447c" />
            <path
                d="M10 0h34v300H10zM90 0h34v300H90zM170 0h34v300h-34zM250 0h34v300h-34zM330 0h34v300h-34zM410 0h34v300h-34z"
                fill="#185fa5"
            />

            <text v-if="shot === 0" x="240" y="195" class="big">404</text>

            <template v-else-if="shot === 1">
                <Person :x="150" :y="130" />
                <Person :x="290" :y="140" skin="#c98f63" hair="#1d1310" shirt="#d4537e" />
                <path
                    d="M300 310C300 240 325 130 390 105C445 85 480 130 480 130V310Z"
                    fill="#e8a987"
                />
                <path
                    d="M362 160C368 130 390 115 412 118"
                    fill="none"
                    stroke="#f7cfb8"
                    stroke-width="22"
                    stroke-linecap="round"
                />
                <path d="M330 262q55-30 150-26" fill="none" stroke="#c9825f" stroke-width="4" />
            </template>

            <template v-else-if="shot === 2">
                <Person :x="100" :y="140" blink hat />
                <Person :x="240" :y="120" skin="#c98f63" hair="#1d1310" shirt="#1d9e75" blink />
                <Person :x="380" :y="145" hair="#c9761d" shirt="#d4537e" blink />
            </template>

            <template v-else-if="shot === 3">
                <g v-for="(dx, i) in [-75, -35, 10, 55]" :key="dx" :opacity="0.2 + i * 0.08">
                    <Person :x="245 + dx" :y="135 + (i % 2) * 8" />
                </g>
                <path
                    d="M40 90h90M25 130h70M50 170h100M350 110h90M370 165h80"
                    stroke="#fff"
                    stroke-width="4"
                    stroke-linecap="round"
                    opacity="0.5"
                />
            </template>

            <Person v-else-if="shot === 4" :x="260" :y="330" hat />

            <template v-else-if="shot === 5">
                <path
                    d="M150 232h130M170 232l-16 68M260 232l16 68"
                    stroke="#ba7517"
                    stroke-width="14"
                    stroke-linecap="round"
                />
                <Person :x="480" :y="130" skin="#c98f63" hair="#1d1310" shirt="#1d9e75" />
                <path
                    d="M300 120h80M320 160h60M305 200h75"
                    stroke="#fff"
                    stroke-width="4"
                    stroke-linecap="round"
                    opacity="0.6"
                />
            </template>

            <template v-else>
                <path
                    d="M175 222h130M195 222l-16 78M285 222l16 78"
                    stroke="#ba7517"
                    stroke-width="14"
                    stroke-linecap="round"
                />
                <path d="M210 214l78-34 8 38z" fill="#d4537e" />
                <circle cx="208" cy="214" r="9" fill="#fac775" />
                <path
                    d="M60 270l12-8M110 285l14 3M360 275l13-9M410 288l12 2M140 262l8 10"
                    stroke="#fac775"
                    stroke-width="6"
                    stroke-linecap="round"
                />
            </template>
        </svg>
        <!-- the key restarts the animation on every press -->
        <div v-if="presses" :key="presses" class="flash" aria-hidden="true"></div>

        <template #actions>
            <button v-if="done" type="button" class="button" @click="press">Start over</button>
            <button
                v-else
                type="button"
                class="buzzer"
                aria-label="Press the buzzer"
                @click="press"
            >
                Buzz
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

.flash {
    position: absolute;
    inset: 0;
    pointer-events: none;
    background: #fff;
    opacity: 0;
    animation: flash 0.6s ease-out;
}

.buzzer {
    width: 88px;
    height: 88px;
    border: 6px solid #7d1f1f;
    border-radius: 50%;
    background: #d03434;
    box-shadow: 0 8px 0 #501313;
    color: #fff;
    font-weight: 700;
}

.buzzer:hover {
    background: #e24b4a;
}

.buzzer:active {
    transform: translateY(6px);
    box-shadow: 0 2px 0 #501313;
}

@keyframes flash {
    0% {
        opacity: 1;
    }
}

@media (prefers-reduced-motion: reduce) {
    .flash {
        display: none;
    }
}
</style>
