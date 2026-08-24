# PokeVue

Uma Pokédex web responsiva para explorar as espécies do índice nacional, encontrar Pokémon por nome ou número e consultar informações detalhadas em uma interface inspirada em um catálogo editorial.

## Funcionalidades

- Carregamento de até 2.000 espécies diretamente da [PokéAPI](https://pokeapi.co/).
- Busca por nome ou número da Pokédex.
- Filtro por tipo, incluindo os 18 tipos principais.
- Cards responsivos com número, nome, tipo e arte oficial.
- Modal de detalhes com imagem, categoria, tipos, descrição em português (com fallback para inglês) e atributos base.
- Estados de carregamento, erro de conexão e resultado vazio.
- Layout responsivo para desktop e dispositivos móveis.
- Service worker habilitado em produção pelo plugin PWA do Vue CLI.

## Tecnologias

### Aplicação

- **Vue 3**: componentes e reatividade da interface.
- **Vue Router 4**: roteamento entre as views `Home` e `About`.
- **Vuex 4**: store global já integrado à aplicação.
- **JavaScript**, **HTML** e **SCSS/Sass**.
- **CSS Grid**, flexbox e media queries para responsividade.
- **Google Fonts**: Space Grotesk e DM Mono.

### Ferramentas e plugins

- **Vue CLI 5** e `@vue/cli-service` para desenvolvimento e build.
- **Babel** e `core-js` para transpilação e compatibilidade.
- **ESLint** com `eslint-plugin-vue` para análise de código.
- **PWA / Service Worker** com `@vue/cli-plugin-pwa` e `register-service-worker`.
- **Sass Loader** para compilar estilos SCSS.

## API e dados

A aplicação usa dois endpoints da PokéAPI:

- `GET https://pokeapi.co/api/v2/pokemon?limit=2000`: índice de espécies e imagens oficiais.
- `GET https://pokeapi.co/api/v2/type/{tipo}`: associação entre Pokémon e tipos para os filtros.
- `GET https://pokeapi.co/api/v2/pokemon/{id}` e `GET https://pokeapi.co/api/v2/pokemon-species/{id}`: detalhes, estatísticas, categoria e descrição do Pokémon selecionado.

As requisições são feitas no navegador com `fetch`. Por isso, é necessária uma conexão com a internet para carregar dados que ainda não estejam disponíveis no cache do navegador.

## Pré-requisitos

- Node.js 14.6 ou superior.
- npm 6 ou superior.

## Instalação

```bash
npm install
```

## Desenvolvimento

Inicie o servidor local com recarregamento automático:

```bash
npm run serve
```

Depois, acesse a URL exibida no terminal, normalmente `http://localhost:8080`.

## Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run serve` | Inicia o servidor de desenvolvimento. |
| `npm run build` | Gera os arquivos otimizados para produção em `dist/`. |
| `npm run lint` | Verifica e corrige problemas compatíveis com a configuração do ESLint. |

## Estrutura principal

```text
src/
├── App.vue                    # Componente raiz e estilos globais
├── main.js                    # Inicialização do Vue, router, store e PWA
├── registerServiceWorker.js   # Registro do service worker em produção
├── router/index.js            # Rotas da aplicação
├── store/index.js             # Store Vuex
└── views/
	├── HomeView.vue           # Busca, filtros, grid e detalhes da Pokédex
	└── AboutView.vue          # View informativa
```

## Deploy

O build de produção pode ser publicado em qualquer hospedagem de arquivos estáticos compatível com aplicações SPA:

```bash
npm run build
```

Publique o conteúdo da pasta `dist/` e configure o servidor para redirecionar rotas desconhecidas para `index.html`. O repositório oficial do projeto é [github.com/Gaeleite/pokevue](https://github.com/Gaeleite/pokevue).

## Licença e créditos

Este projeto é um estudo independente de interface e integração de API. Os dados e as imagens dos Pokémon são fornecidos pela [PokéAPI](https://pokeapi.co/). Pokémon e seus nomes são marcas da Nintendo, Game Freak e The Pokémon Company.
