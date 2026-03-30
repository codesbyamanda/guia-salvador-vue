<template>
  <header class="hero">
    <div class="hero-slides">
      <div
        v-for="(slide, i) in slides"
        :key="i"
        :class="['hero-slide', { active: currentSlide === i }]"
        :style="{ backgroundImage: `url(${slide})` }"
      />
    </div>

    <div class="hero-overlay" />

    <div class="hero-content">
      <div class="hero-eyebrow">
        <span class="hero-eyebrow-line" />
        Guia Turístico
      </div>

      <h1>Descubra<br /><em>Salvador</em></h1>

      <p class="hero-desc">{{ descricao }}</p>

      <div class="hero-bottom">
        <div class="hero-stats">
          <div class="hero-stat">
            <span class="hero-stat-number">6</span>
            <span class="hero-stat-label">Pontos Incríveis</span>
          </div>
          <div class="hero-stat">
            <span class="hero-stat-number">5</span>
            <span class="hero-stat-label">Categorias</span>
          </div>
          <div class="hero-stat">
            <span class="hero-stat-number">BA</span>
            <span class="hero-stat-label">Bahia, Brasil</span>
          </div>
        </div>
      </div>
    </div>

    <!-- dots fora do hero-content, posicionado pelo CSS -->
    <div class="hero-dots">
      <button
        v-for="(_, i) in slides"
        :key="i"
        :class="['hero-dot', { active: currentSlide === i }]"
        @click="goTo(i)"
      />
    </div>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

defineProps({ titulo: String, descricao: String })

const slides = [
  'https://upload.wikimedia.org/wikipedia/commons/4/4b/Largo_do_Pelourinho_-_Salvador.JPG',
  'https://images.pexels.com/photos/29354790/pexels-photo-29354790.jpeg',
  'https://images.pexels.com/photos/17967169/pexels-photo-17967169.jpeg',
  'https://images.pexels.com/photos/17967172/pexels-photo-17967172.jpeg',
]

const currentSlide = ref(0)
let interval = null

function goTo(i) {
  currentSlide.value = i
  clearInterval(interval)
  interval = setInterval(next, 5000)
}

function next() {
  currentSlide.value = (currentSlide.value + 1) % slides.length
}

onMounted(() => { interval = setInterval(next, 5000) })
onUnmounted(() => clearInterval(interval))
</script>