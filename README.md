# Buscador de Filmes — IMDb API

Aplicação web simples que busca informações sobre filmes utilizando a API do IMDb, em HTML, CSS e JavaScript puro.

> **Contexto:** Projeto pessoal
> **Demo / site:** https://erickrochanascimento.github.io/FreeMovie-API/

## Sobre

O usuário insere o nome de um filme no campo de busca e, ao clicar em **Procurar**, o sistema exibe os dados em cards, de forma rápida e estilizada, com uma interface moderna e responsiva.

## Funcionalidades

- Busca de filmes por nome via IMDb API
- Exibição de título, pôster, título alternativo (AKA), ano de lançamento e elenco principal
- Resultados apresentados em cards
- Mensagem de erro quando o filme não é encontrado ou ocorre erro na requisição

## Tecnologias

- HTML5 — estrutura do site
- CSS3 — design moderno e responsivo
- JavaScript — consumo da API e manipulação do DOM
- IMDb API — fonte de dados dos filmes (https://imdb.iamidiotareyoutoo.com/)

## Pré-requisitos

Nenhum — basta abrir no navegador. É necessário acesso à internet para consultar a IMDb API.

## Como visualizar

```bash
git clone https://github.com/ErickRochaNascimento/FreeMovie-API.git
```

Depois, abra o arquivo `index.html` no navegador. A versão online está disponível em https://erickrochanascimento.github.io/FreeMovie-API/

## Estrutura

```
FreeMovie-API/
├── index.html  # página principal com o campo de busca
├── style.css   # estilos visuais da interface
└── filme.js    # lógica de busca e exibição dos dados
```

## Como funciona

1. O usuário digita o nome do filme no campo de texto.
2. A função `BuscaFilme()` (no arquivo `filme.js`) é acionada ao clicar em **Procurar**.
3. O JavaScript:
   - Faz uma requisição `fetch` para a IMDb API:
     ```
     https://imdb.iamidiotareyoutoo.com/justwatch?q=${filme}
     ```
   - Processa os dados retornados e cria cards para cada resultado.
4. Caso o filme não seja encontrado ou ocorra erro na requisição, uma mensagem de erro é exibida.

## Exemplo de uso

**Entrada:**

```
Filme: Avengers
```

**Saída esperada:**

```
- Vários cards contendo:

Título: "The Avengers"
Poster do filme
Título alternativo: "The Avengers (2012)"
Ano: 2012
Atores: "Robert Downey Jr., Chris Evans, Scarlett Johansson..."
```

## Licença

Este projeto é de uso livre para fins de estudo e aprendizado. Os dados são públicos e provenientes da IMDb API (https://imdb.iamidiotareyoutoo.com/).

## Autor

**Erick Rocha Luciano Nascimento** — Análise e Desenvolvimento de Sistemas (IFBA)
- GitHub: https://github.com/ErickRochaNascimento
- LinkedIn: https://www.linkedin.com/in/erickrochanascimento
