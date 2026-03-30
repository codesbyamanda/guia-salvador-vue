<template>
  <main class="page">
    <HeaderLocal
      titulo="Pontos de Interesse de Salvador"
      descricao="Mergulhe na cultura, história, praias e sabores da cidade mais vibrante do Brasil."
    />

    <section class="container">
      <CategoriaFiltro
        :categorias="categorias"
        :categoriaSelecionada="categoriaSelecionada"
        @selecionar="selecionarCategoria"
      />

      <div class="section-header">
        <div>
          <div class="section-eyebrow">
            <span class="section-eyebrow-line" />
            Destinos
          </div>
          <h2 class="section-title">Pontos de Interesse</h2>
        </div>
        <span class="cards-count">
          {{ pontosFiltrados.length }} {{ pontosFiltrados.length === 1 ? 'local encontrado' : 'locais encontrados' }}
        </span>
      </div>

      <section class="cards-grid">
        <CardPonto
          v-for="ponto in pontosFiltrados"
          :key="ponto.nome"
          :nome="ponto.nome"
          :categoria="ponto.categoria"
          :descricao="ponto.descricao"
          :endereco="ponto.endereco"
          :curiosidade="ponto.curiosidade"
          :imagem="ponto.imagens"
        />

        <div v-if="pontosFiltrados.length === 0" class="sem-resultados">
          <svg width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
            <circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/>
          </svg>
          Nenhum ponto encontrado para essa categoria.
        </div>
      </section>
    </section>

    <FooterInfo
      texto="Aplicação desenvolvida em Vue.js com componentização para apresentar informações sobre pontos de interesse de Salvador, Bahia."
    />
  </main>
</template>

<script setup>
import { computed, ref } from 'vue'
import HeaderLocal from './components/HeaderLocal.vue'
import CategoriaFiltro from './components/CategoriaFiltro.vue'
import CardPonto from './components/CardPonto.vue'
import FooterInfo from './components/FooterInfo.vue'

const categoriaSelecionada = ref('Todos')

const categorias = ['Todos', 'Turismo', 'Cultura', 'Natureza', 'Gastronomia', 'Lazer']

const pontos = [
  {
    nome: 'Pelourinho',
    categoria: 'Turismo',
    descricao: 'Centro histórico de Salvador, tombado pela UNESCO, com arquitetura colonial colorida, igrejas barrocas e vida cultural intensa.',
    endereco: 'Centro Histórico - Salvador/BA',
    curiosidade: 'É Patrimônio Mundial da UNESCO desde 1985 e um dos conjuntos arquitetônicos coloniais mais bem preservados das Américas.',
    imagens: [
      'https://images.pexels.com/photos/4172523/pexels-photo-4172523.jpeg',
      'https://images.pexels.com/photos/31792594/pexels-photo-31792594.jpeg',
    ]
  },
  {
    nome: 'Praia do Porto da Barra',
    categoria: 'Natureza',
    descricao: 'Considerada uma das praias urbanas mais bonitas do mundo, com águas calmas, tranquilas e cristalinas no coração da cidade.',
    endereco: 'Barra - Salvador/BA',
    curiosidade: 'É protegida pelo Forte de Santo Antônio da Barra, onde fica o famoso Farol da Barra — um dos cartões-postais da cidade.',
    imagens: [
      'https://images.pexels.com/photos/11329105/pexels-photo-11329105.jpeg',
      'https://images.pexels.com/photos/18182813/pexels-photo-18182813.jpeg',
    ]
  },
  {
    nome: 'Elevador Lacerda',
    categoria: 'Turismo',
    descricao: 'Ícone de Salvador que conecta a Cidade Alta à Cidade Baixa, oferecendo uma vista panorâmica deslumbrante da Baía de Todos os Santos.',
    endereco: 'Centro - Salvador/BA',
    curiosidade: 'Inaugurado em 1873, é o primeiro elevador urbano do Brasil e um dos mais famosos do mundo.',
    imagens: [
      'https://images.pexels.com/photos/30567575/pexels-photo-30567575.jpeg',
      'https://images.pexels.com/photos/27856777/pexels-photo-27856777.jpeg',
    ]
  },
  {
    nome: 'Igreja do Bonfim',
    categoria: 'Cultura',
    descricao: 'O templo mais popular de Salvador, palco de fé, romaria e da famosa Lavagem do Bonfim — tradição que mistura catolicismo e candomblé.',
    endereco: 'Península Itapagipe - Salvador/BA',
    curiosidade: 'As fitas coloridas do Senhor do Bonfim se tornaram símbolo da Bahia e são conhecidas no mundo inteiro.',
    imagens: [
      'https://images.pexels.com/photos/33400935/pexels-photo-33400935.jpeg',
      'https://images.pexels.com/photos/14059724/pexels-photo-14059724.jpeg',
    ]
  },
  {
    nome: 'Mercado Modelo',
    categoria: 'Gastronomia',
    descricao: 'O maior mercado de artesanato da Bahia, repleto de temperos, artigos de candomblé, renda, couro e comidas típicas baianas.',
    endereco: 'Comércio - Salvador/BA',
    curiosidade: 'Funciona desde 1971 no antigo armazém da alfândega e é ponto de encontro entre turistas e a cultura popular baiana.',
    imagens: [
      'https://images.pexels.com/photos/36708154/pexels-photo-36708154.jpeg',
      'https://images.pexels.com/photos/36092362/pexels-photo-36092362.jpeg',
    ]
  },
  {
    nome: 'Farol da Barra',
    categoria: 'Lazer',
    descricao: 'Ponto de encontro clássico dos soteropolitanos, especialmente ao entardecer, quando o sol se põe sobre o mar em um espetáculo de cores.',
    endereco: 'Barra - Salvador/BA',
    curiosidade: 'Construído em 1698, é o farol mais antigo das Américas ainda em operação.',
    imagens: [
      'https://images.pexels.com/photos/16842373/pexels-photo-16842373.jpeg',
      'https://images.pexels.com/photos/16565683/pexels-photo-16565683.jpeg',
    ]
  }
]

const pontosFiltrados = computed(() => {
  if (categoriaSelecionada.value === 'Todos') return pontos
  return pontos.filter((p) => p.categoria === categoriaSelecionada.value)
})

function selecionarCategoria(categoria) {
  categoriaSelecionada.value = categoria
}
</script>