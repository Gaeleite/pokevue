<template>
  <main class="dex-shell">
    <header class="topbar"><div class="brand-mark"><span>◓</span> POKÉDEX / 001</div><div class="status"><i></i> BANCO AO VIVO <b>↗</b></div></header>
    <section class="intro"><div><p class="kicker">Índice nacional · Kanto → Paldea</p><h1>Conheça todos<br><em>eles.</em></h1></div><p class="intro-copy">Uma biblioteca viva de espécies Pokémon, organizada para explorar, comparar e encontrar seu próximo favorito.</p></section>
    <section class="controls" aria-label="Controles da Pokédex"><label class="search-box"><span>⌕</span><input v-model="search" type="search" placeholder="Buscar por nome ou número" aria-label="Buscar Pokémon"><kbd>⌘ K</kbd></label><div class="type-filters"><button type="button" :class="{ active: selectedType === 'all' }" @click="selectedType = 'all'">Todos</button><button v-for="type in types" :key="type" type="button" :class="{ active: selectedType === type }" @click="selectedType = type">{{ type }}</button></div></section>
    <div class="results-line"><span><strong>{{ filteredPokemon.length }}</strong> espécies encontradas</span><span class="mono">{{ loaded ? 'DADOS SINCRONIZADOS' : 'CONECTANDO À POKEAPI...' }}</span></div>
    <div v-if="error" class="message error">Não foi possível carregar a Pokédex. Verifique sua conexão e tente novamente.</div><div v-else-if="loading" class="message">Carregando o índice nacional<span class="loading-dots">...</span></div>
    <section v-else class="pokemon-grid"><button v-for="(pokemon, index) in filteredPokemon" :key="pokemon.id" type="button" class="pokemon-card" @click="openPokemon(pokemon)"><span class="card-number">Nº {{ formatId(pokemon.id) }}</span><img :src="pokemon.image" :alt="pokemon.name"><span class="card-name">{{ pokemon.name }}</span><span class="card-type">{{ typeNames[pokemon.type] || 'espécie' }}</span><span class="card-arrow">↗</span><span class="card-index">{{ String(index + 1).padStart(3, '0') }}</span></button></section>
    <div v-if="!loading && !error && !filteredPokemon.length" class="message">Nenhum Pokémon corresponde à sua busca.</div>
    <div v-if="selectedPokemon" class="modal-backdrop" @click.self="selectedPokemon = null"><article class="detail-modal"><button type="button" class="close" aria-label="Fechar detalhes" @click="selectedPokemon = null">×</button><div class="detail-art"><img :src="selectedPokemon.image" :alt="selectedPokemon.name"></div><p class="kicker">Nº {{ formatId(selectedPokemon.id) }} · {{ selectedPokemon.genus || 'Índice nacional' }}</p><h2>{{ selectedPokemon.name }}</h2><div class="badges"><span v-for="type in selectedPokemon.types" :key="type">{{ typeNames[type] || type }}</span></div><p class="description">{{ selectedPokemon.description || 'Uma espécie Pokémon catalogada no índice nacional.' }}</p><div v-if="selectedPokemon.stats" class="stats"><div v-for="stat in selectedPokemon.stats" :key="stat.name"><span>{{ stat.label }}</span><b>{{ stat.value }}</b><i><u :style="{ width: Math.min(stat.value / 2, 100) + '%' }"></u></i></div></div></article></div>
</main>
</template>

<script>
const API = 'https://pokeapi.co/api/v2'

export default {
  name: 'HomeView',
  data () {
    return { pokemon: [], search: '', selectedType: 'all', selectedPokemon: null, loading: true, loaded: false, error: false, types: ['normal', 'fire', 'water', 'electric', 'grass', 'ice', 'fighting', 'poison', 'psychic', 'bug', 'rock', 'ghost', 'dragon', 'flying', 'ground', 'steel', 'dark', 'fairy'], typeNames: { normal: 'normal', fire: 'fogo', water: 'água', electric: 'elétrico', grass: 'grama', ice: 'gelo', fighting: 'lutador', poison: 'veneno', psychic: 'psíquico', bug: 'inseto', rock: 'pedra', ghost: 'fantasma', dragon: 'dragão', flying: 'voador', ground: 'terrestre', steel: 'aço', dark: 'sombrio', fairy: 'fada' }, statNames: { hp: 'vida', attack: 'ataque', defense: 'defesa', 'special-attack': 'ataque especial', 'special-defense': 'defesa especial', speed: 'velocidade' } }
  },
  computed: {
    filteredPokemon () {
      const query = this.search.toLowerCase().trim()
      return this.pokemon.filter(item => (!query || item.name.includes(query) || String(item.id) === query) && (this.selectedType === 'all' || item.type === this.selectedType))
    }
  },
  async mounted () {
    try {
      const response = await fetch(`${API}/pokemon?limit=2000`)
      if (!response.ok) throw new Error('request failed')
      const data = await response.json()
      const entries = data.results.map((item, index) => {
        const id = Number(item.url.split('/').slice(-2)[0])
        return { id, rawName: item.name, name: item.name.replaceAll('-', ' '), apiUrl: item.url, image: `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/${id}.png`, formOrder: index }
      })
      const speciesNames = entries.filter(entry => entry.id <= 1025).sort((first, second) => second.rawName.length - first.rawName.length)
      this.pokemon = entries.map(entry => {
        const species = speciesNames.find(item => entry.rawName === item.rawName || entry.rawName.startsWith(`${item.rawName}-`))
        return { ...entry, baseId: species?.id || entry.id }
      }).sort((first, second) => first.baseId - second.baseId || first.formOrder - second.formOrder)
      this.loaded = true
      this.loading = false
      this.loadTypes()
    } catch { this.loading = false; this.error = true }
  },
  methods: {
    formatId (id) { return String(id).padStart(4, '0') },
    async loadTypes () {
      const typePages = await Promise.all(this.types.map(type => fetch(`${API}/type/${type}`).then(response => response.json())))
      typePages.forEach((page, pageIndex) => page.pokemon.forEach(item => {
        const id = Number(item.pokemon.url.split('/').slice(-2)[0])
        const pokemon = this.pokemon.find(entry => entry.id === id)
        if (pokemon && !pokemon.type) pokemon.type = this.types[pageIndex]
      }))
    },
    async openPokemon (pokemon) {
      this.selectedPokemon = { ...pokemon, types: [pokemon.type || 'pokemon'], stats: null }
      try {
        const detail = await fetch(pokemon.apiUrl).then(result => result.json())
        const species = await fetch(detail.species.url).then(result => result.json())
        const flavor = species.flavor_text_entries.find(item => item.language.name === 'pt-BR') || species.flavor_text_entries.find(item => item.language.name === 'en')
        const genus = species.genera.find(item => item.language.name === 'pt-BR') || species.genera.find(item => item.language.name === 'en')
        this.selectedPokemon = { ...this.selectedPokemon, types: detail.types.map(item => item.type.name), description: flavor && flavor.flavor_text.replace(/[\n\f]/g, ' '), genus: genus?.genus, stats: detail.stats.slice(0, 5).map(item => ({ name: item.stat.name, label: this.statNames[item.stat.name] || item.stat.name, value: item.base_stat })) }
      } catch { this.selectedPokemon = { ...this.selectedPokemon, description: 'Detalhes adicionais indisponíveis no momento.' } }
    }
  }
}
</script>

<style scoped lang="scss">
.dex-shell { max-width: 1380px; margin: auto; padding: 28px 5vw 80px; }.topbar, .results-line, .controls, .intro { display: flex; align-items: center; justify-content: space-between; }.topbar { border-bottom: 1px solid var(--line); padding-bottom: 20px; font-size: 11px; letter-spacing: .12em; }.brand-mark { font-weight: 700; }.brand-mark span { color: var(--coral); font-size: 21px; vertical-align: -2px; }.status { color: var(--muted); }.status i { display: inline-block; width: 7px; height: 7px; background: #42b883; border-radius: 50%; margin-right: 8px; }.status b { margin-left: 15px; color: var(--ink); font-size: 15px; }.intro { align-items: flex-end; padding: 80px 0 70px; max-width: 1000px; }.kicker { color: var(--coral); font: 500 11px 'DM Mono', monospace; letter-spacing: .1em; text-transform: uppercase; }.intro h1 { font-size: clamp(55px, 8vw, 112px); line-height: .88; letter-spacing: -.05em; margin: 22px 0 0; font-weight: 600; }.intro h1 em { color: var(--coral); font-style: normal; }.intro-copy { max-width: 270px; color: var(--muted); line-height: 1.5; font-size: 14px; margin-bottom: 5px; }.controls { gap: 25px; align-items: flex-start; border-top: 1px solid var(--line); padding: 23px 0 18px; }.search-box { display: flex; align-items: center; background: #fff; border: 1px solid var(--line); padding: 0 13px; width: min(380px, 100%); height: 45px; }.search-box span { font-size: 25px; margin-right: 10px; }.search-box input { border: 0; outline: 0; font: 14px 'Space Grotesk', sans-serif; background: transparent; width: 100%; }.search-box kbd, .mono { font: 10px 'DM Mono', monospace; color: var(--muted); white-space: nowrap; }.type-filters { display: flex; flex-wrap: wrap; gap: 7px; justify-content: flex-end; }.type-filters button { border: 1px solid var(--line); background: transparent; color: var(--muted); text-transform: uppercase; font: 10px 'DM Mono', monospace; padding: 9px 10px; cursor: pointer; }.type-filters button.active { background: var(--ink); color: #fff; border-color: var(--ink); }.results-line { color: var(--muted); font-size: 12px; border-bottom: 1px solid var(--line); padding: 0 0 18px; }.results-line strong { color: var(--ink); }.pokemon-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(190px, 1fr)); gap: 12px; padding-top: 20px; }.pokemon-card { min-height: 245px; border: 1px solid var(--line); background: #fff; position: relative; padding: 14px; text-align: left; cursor: pointer; transition: transform .2s, box-shadow .2s; }.pokemon-card:hover { transform: translateY(-5px); box-shadow: 5px 5px 0 var(--mint); }.pokemon-card img { display: block; width: 145px; height: 145px; object-fit: contain; margin: 15px auto 7px; }.card-number, .card-type, .card-index { color: var(--muted); font: 10px 'DM Mono', monospace; text-transform: uppercase; }.card-name { display: block; font-size: 18px; font-weight: 600; text-transform: capitalize; }.card-type { color: var(--coral); }.card-arrow { position: absolute; right: 14px; bottom: 14px; font-size: 20px; }.card-index { position: absolute; right: 14px; top: 14px; opacity: .5; }.message { text-align: center; padding: 100px 0; color: var(--muted); }.error { color: var(--coral); }.loading-dots { animation: blink 1s infinite; }.modal-backdrop { position: fixed; inset: 0; background: rgba(23, 33, 43, .55); display: grid; place-items: center; padding: 20px; z-index: 2; }.detail-modal { position: relative; width: min(500px, 100%); background: var(--paper); padding: 30px; }.close { position: absolute; top: 12px; right: 15px; border: 0; background: transparent; font-size: 28px; cursor: pointer; }.detail-art { background: var(--mint); height: 220px; display: grid; place-items: center; margin-bottom: 25px; }.detail-art img { width: 210px; height: 210px; object-fit: contain; }.detail-modal h2 { text-transform: capitalize; font-size: 42px; line-height: 1; margin: 8px 0 12px; }.badges span { background: var(--ink); color: #fff; padding: 6px 10px; margin-right: 6px; font: 10px 'DM Mono', monospace; text-transform: uppercase; }.description { line-height: 1.5; color: var(--muted); }.stats > div { display: grid; grid-template-columns: 100px 30px 1fr; gap: 10px; align-items: center; font-size: 11px; text-transform: capitalize; margin-top: 8px; }.stats i { background: var(--line); height: 5px; }.stats u { display: block; height: 5px; background: var(--coral); text-decoration: none; } @keyframes blink { 50% { opacity: .2; } }
@media (max-width: 700px) { .dex-shell { padding-top: 18px; }.intro { display: block; padding: 55px 0 45px; }.intro-copy { margin-top: 30px; }.controls { display: block; }.search-box { width: 100%; margin-bottom: 15px; }.type-filters { justify-content: flex-start; }.results-line .mono { display: none; }.pokemon-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }.pokemon-card { min-height: 205px; padding: 10px; }.pokemon-card img { width: 105px; height: 105px; }.card-name { font-size: 15px; } }
</style>
