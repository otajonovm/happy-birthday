<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import confetti from 'canvas-confetti'

const giftReady = ref(false)
const opening = ref(false)
const audio = ref(null)

const TELEGRAM_TEXT = 'Ikkinchi akkauntizga o‘ting'
const TELEGRAM_URL = `https://t.me/otajonov_masudbek?text=${encodeURIComponent(TELEGRAM_TEXT)}`

const stars = Array.from({ length: 40 }, (_, i) => ({
  id: i,
  left: `${(i * 37) % 100}%`,
  top: `${(i * 53) % 100}%`,
  size: `${1 + (i % 3)}px`,
  delay: `${(i % 10) * 0.35}s`,
  duration: `${2.5 + (i % 5) * 0.4}s`,
  opacity: 0.35 + (i % 5) * 0.12,
}))

function ensureAudio() {
  if (!audio.value) {
    audio.value = new Audio('/happy-birthday.mp3')
    audio.value.loop = true
    audio.value.preload = 'auto'
    audio.value.volume = 0.7
  }
  return audio.value
}

async function claimGift() {
  const track = ensureAudio()
  try {
    await track.play()
  } catch {
    // Brauzer autoplay bloklagan bo‘lsa ham sovg‘ani ko‘rsatamiz
  }
  giftReady.value = true
}

function fireConfetti() {
  const defaults = {
    origin: { y: 0.58 },
    zIndex: 1000,
    disableForReducedMotion: true,
  }

  confetti({
    ...defaults,
    particleCount: 120,
    spread: 80,
    startVelocity: 46,
    colors: ['#ffe7a8', '#ff6b9d', '#ffb6c1', '#ffffff', '#f5c84b'],
  })

  confetti({
    ...defaults,
    particleCount: 55,
    angle: 60,
    spread: 50,
    origin: { x: 0, y: 0.7 },
  })
  confetti({
    ...defaults,
    particleCount: 55,
    angle: 120,
    spread: 50,
    origin: { x: 1, y: 0.7 },
  })
}

function openGift() {
  if (opening.value) return
  opening.value = true

  fireConfetti()

  setTimeout(() => {
    window.location.href = TELEGRAM_URL
  }, 2500)
}

onMounted(() => {
  ensureAudio()
})

onBeforeUnmount(() => {
  if (audio.value) {
    audio.value.pause()
    audio.value = null
  }
})
</script>

<template>
  <div
    class="relative flex min-h-dvh w-full flex-col items-center justify-center overflow-hidden px-6 py-10"
  >
    <div
      class="pointer-events-none absolute inset-0 bg-[radial-gradient(ellipse_at_top,_#4a1d75_0%,_#1a0b2e_45%,_#090412_100%)]"
      aria-hidden="true"
    />
    <div
      class="pointer-events-none absolute inset-0 bg-[radial-gradient(circle_at_75%_18%,_rgba(255,182,193,0.2),_transparent_38%),radial-gradient(circle_at_18%_78%,_rgba(255,214,170,0.1),_transparent_32%)]"
      aria-hidden="true"
    />

    <div class="pointer-events-none absolute inset-0" aria-hidden="true">
      <span
        v-for="star in stars"
        :key="star.id"
        class="star animate-twinkle"
        :style="{
          left: star.left,
          top: star.top,
          width: star.size,
          height: star.size,
          opacity: star.opacity,
          '--delay': star.delay,
          '--duration': star.duration,
        }"
      />
    </div>

    <div
      class="pointer-events-none absolute inset-0 bg-[radial-gradient(circle_at_center,_transparent_30%,_rgba(8,4,16,0.6)_100%)]"
      aria-hidden="true"
    />

    <div
      v-if="!giftReady"
      class="relative z-10 flex w-full max-w-sm flex-col items-center text-center animate-fade-up"
    >
      <h1 class="font-display text-[2.45rem] leading-[1.15] font-semibold text-[#fff8ff]">
        Bugun —
        <span class="italic text-[#ffe7a8]">sizni kuniz</span>
      </h1>
      <p class="mt-5 max-w-[18rem] text-[15px] font-light leading-relaxed text-white/70">
        Sizga atalgan kichik sovg‘amni qabul qilib oling
      </p>

      <button
        type="button"
        class="animate-pulse-glow mt-12 w-full max-w-[260px] rounded-full border border-white/20 bg-gradient-to-r from-[#ffb6c1] via-[#f5a9b8] to-[#d4a5c8] px-8 py-4 text-[17px] font-semibold tracking-wide text-[#3b1d3a] shadow-[0_18px_44px_rgba(212,165,200,0.4)] transition active:scale-[0.97]"
        @click="claimGift"
      >
        Sovg‘ani olish
      </button>
    </div>

    <div
      v-else
      class="relative z-10 flex w-full max-w-sm flex-col items-center text-center animate-fade-up"
    >
      <p
        v-if="opening"
        class="wish-text animate-wish mb-6 px-2"
      >
        Tug‘ilgan kuningiz
        <em class="block mt-1">bilan!</em>
      </p>

      <div class="gift-wrap animate-pop-in">
        <span class="gift-ring animate-ring" aria-hidden="true" />
        <span
          class="gift-ring animate-ring"
          style="animation-delay: 1.2s"
          aria-hidden="true"
        />

        <div class="gift-orbit" aria-hidden="true">
          <span class="orbit-spark" />
          <span class="orbit-spark" />
          <span class="orbit-spark" />
          <span class="orbit-spark" />
        </div>
        <div class="gift-orbit gift-orbit-rev" aria-hidden="true">
          <span class="orbit-spark" />
          <span class="orbit-spark" />
          <span class="orbit-spark" />
          <span class="orbit-spark" />
        </div>

        <button
          type="button"
          class="gift-sticker animate-float-gift"
          :disabled="opening"
          aria-label="Sovg‘ani ochish"
          @click="openGift"
        >
          <img
            src="/gift-sticker.png"
            alt="Sovg‘a"
            width="180"
            height="180"
            draggable="false"
          />
        </button>
      </div>

      <p
        v-if="!opening"
        class="animate-hint mt-6 text-sm font-medium tracking-wide text-[#ffe7a8]/90"
      >
        Ustiga bosing
      </p>
      <p
        v-else
        class="mt-6 text-xs tracking-wide text-white/50 animate-fade-up"
      >
        Telegramga o‘tilmoqda…
      </p>
    </div>
  </div>
</template>
