<template>
  <section class="filtro-box">
    <span class="filtro-label">Explorar por categoria</span>
    <div class="filtros">
      <button
        v-for="categoria in categorias"
        :key="categoria"
        :class="['filtro-btn', { ativo: categoriaSelecionada === categoria }]"
        @click="$emit('selecionar', categoria)"
      >
        <span>{{ categoria }}</span>
      </button>
    </div>
  </section>
</template>

<script setup>
defineProps({
  categorias: Array,
  categoriaSelecionada: String
})

defineEmits(['selecionar'])
</script>