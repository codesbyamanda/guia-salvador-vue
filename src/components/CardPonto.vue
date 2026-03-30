<template>
  <article class="card">
    <!-- Image carousel -->
    <div class="card-image-wrap">
      <div
        v-for="(img, i) in imagens"
        :key="i"
        :class="['card-slide', { active: currentImg === i }]"
        :style="{ backgroundImage: `url(${img})` }"
      />
      <div class="card-image-overlay" />

      <!-- Dots only if multiple images -->
      <div v-if="imagens.length > 1" class="card-dots">
        <button
          v-for="(_, i) in imagens"
          :key="i"
          :class="['card-dot', { active: currentImg === i }]"
          @click.stop="currentImg = i"
        />
      </div>
    </div>

    <div class="card-content">
      <span class="card-category">{{ categoria }}</span>
      <h3>{{ nome }}</h3>
      <p class="card-desc">{{ descricao }}</p>

      <div class="card-meta">
        <div class="card-meta-row">
          <span class="card-meta-icon">
            <!-- map pin icon -->
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
              <circle cx="12" cy="10" r="3"/>
            </svg>
          </span>
          <span><strong>Localização:</strong> {{ endereco }}</span>
        </div>
        <div class="card-meta-row">
          <span class="card-meta-icon">
            <!-- lightbulb icon -->
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <line x1="9" y1="18" x2="15" y2="18"/>
              <line x1="10" y1="22" x2="14" y2="22"/>
              <path d="M15.09 14c.18-.98.65-1.74 1.41-2.5A4.65 4.65 0 0 0 18 8 6 6 0 0 0 6 8c0 1 .23 2.23 1.5 3.5A4.61 4.61 0 0 1 8.91 14"/>
            </svg>
          </span>
          <span><strong>Curiosidade:</strong> {{ curiosidade }}</span>
        </div>
      </div>
    </div>
  </article>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  nome: String,
  categoria: String,
  descricao: String,
  endereco: String,
  curiosidade: String,
  imagem: [String, Array]
})

const imagens = computed(() =>
  Array.isArray(props.imagem) ? props.imagem : [props.imagem]
)

const currentImg = ref(0)
let interval = null

onMounted(() => {
  if (imagens.value.length > 1) {
    interval = setInterval(() => {
      currentImg.value = (currentImg.value + 1) % imagens.value.length
    }, 3500)
  }
})

onUnmounted(() => {
  if (interval) clearInterval(interval)
})
</script>