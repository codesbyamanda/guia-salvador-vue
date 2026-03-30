<template>
  <footer class="footer">
    <div class="footer-inner">
      <div class="footer-brand">
        <div class="footer-brand-name">Guia <em>Salvador</em></div>
        <p class="footer-brand-desc">
          Explore a cidade mais vibrante do Brasil — praias, cultura,
          gastronomia e história em um só lugar.
        </p>
      </div>
    </div>

    <div class="footer-bottom">
      <span class="footer-copy">{{ texto }}</span>
    </div>
  </footer>
</template>

<script setup>
defineProps({ texto: String })
</script>