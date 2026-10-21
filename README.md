# 🃏 Evolução das Cartas de Pokémon TCG
<p align="center">
  <a href="https://github.com/DenverCoder1/readme-typing-svg">
    <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&duration=3000&pause=1000&color=4476F7&center=true&vCenter=true&repeat=true&width=435&lines=Pokémon+Trading+Card+Game" alt="Typing SVG">
  </a>

</p>

<p>🚧 <b>Status do projeto:</b> Em desenvolvimento</p>
  
<p align="center">
  Este projeto tem como objetivo analisar como as características e as mecânicas das cartas do Pokémon TCG evoluíram ao longo do tempo, identificando padrões e mudanças entre diferentes períodos da franquia.
</p>

<p align="center">
  <img src="https://i.imgur.com/rzZK4c8.jpeg" width="600">
</p>

### 🎲 Dados: 
Os dados serão coletados através da Pokémon TCG API, uma API especializada em dados de cartas e conjuntos do Pokémon TCG. 

Você pode consultar aqui [Documentação da Pokémon TCG API](https://pokemontcgapi.com/docs?utm_source=chatgpt.com).

Entre os dados disponíveis estão informações como nome, HP, tipos, ataques, habilidades, raridade, conjunto, data de lançamento e outras características das cartas.

- ❤️ HP das cartas
- ⚔️ Dano dos ataques
- ⚡ Custos de energia
- 🔥 Tipos de Pokémon
- ⭐ Raridade
- 🧬 Evoluções
- 🎴 Subtipos e mecânicas especiais
- 📅 Período de lançamento
A API disponibiliza dados estruturados das cartas e conjuntos, incluindo informações que permitem organizar as cartas cronologicamente.

### 📡 Processo de Coleta:

A coleta dos dados será realizada utilizando a linguagem **Python** e a **Pokémon TCG API**.

O processo de coleta seguirá as seguintes etapas:

1.  Acessar a Pokémon TCG API por meio de requisições HTTP.
2.  Utilizar uma chave de API armazenada nos Secrets do Google Colab.
3.  Realizar consultas à API para obter os dados das cartas.
4.  Converter os dados retornados pela API para o formato JSON.
5.  Organizar as informações necessárias para a análise.
6.  Armazenar os dados coletados em um arquivo para utilização nas próximas etapas do projeto.

A chave da API não será disponibilizada publicamente no código ou no GitHub.

### 📋 Dicionário de Dados:

Nesta seção serão apresentadas as principais colunas utilizadas na análise, suas descrições e exemplos.

| Nome da coluna | Descrição | Exemplo | Carta |
|---|---|---|---|
| `name` | Nome da carta | Oddish | <img src="https://img.pokemontcgapi.com/media/cards/AOR/1-normal.webp?e=1793577600&s=3q-Pud2OEdOyVBLtfIuflU" width="80"> |
| `hp` | Quantidade de pontos de vida do Pokémon | 50 | |
| `types` | Tipo do Pokémon | Grass | |
| `attacks` | Ataques presentes na carta | Trip Over | |
| `rarity` | Raridade da carta | Common | |
| `release_date` | Data de lançamento da carta | 2015-08-12 | |
| `set_name` | Nome do conjunto ao qual a carta pertence | Ancient Origins | |
| `evolves_from` | Pokémon do qual a carta evolui | Não informado | |
> O dicionário de dados será atualizado após a coleta e organização do conjunto de dados definitivo.

---

### ❓ Pergunta Central:
*Como as características e as mecânicas das cartas do Pokémon TCG evoluíram ao longo do tempo, e quais padrões podem ser identificados a partir dos dados?*

A partir dessa questão, investigaremos possíveis mudanças em:
- Poder das cartas;
- Complexidade dos ataques;
- Distribuição dos tipos;
- Raridades;
- Evoluções;
- Mecânicas especiais.
  
### 💡 Hipóteses:

1. Aumento do poder das cartas
Cartas mais recentes podem apresentar, em média, valores maiores de HP e dano.
2. Aumento da complexidade
As cartas podem ter se tornado mais complexas ao longo do tempo, apresentando maior variedade de ataques, habilidades e efeitos.
3. Mudança nas mecânicas
Diferentes períodos podem apresentar mecânicas específicas, como EX, GX, V, VMAX e ex.
4. Mudança na distribuição dos tipos
A frequência dos diferentes tipos de Pokémon pode variar entre os períodos analisados.
5. Mudança na estrutura de raridades
A distribuição das raridades pode ter mudado ao longo da evolução do TCG.


### 👥 Equipe:

Projeto desenvolvido por:
- Joana Trindade dos Santos
- Gabriela Francisca Alves da Silva
- Heloisa Stella Azevedo Reis
- Lucas Gadelha de Sousa


### 📁 Estrutura do Projeto:

### 👩💻 Contato:

