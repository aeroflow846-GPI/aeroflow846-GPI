# Documentação — aeroflow846-GPI

> Documentação técnica do repositório [`aeroflow846-GPI/aeroflow846-GPI`](https://github.com/aeroflow846-GPI/aeroflow846-GPI): o que ele é, como funciona e como mantê-lo.

![Anatomia da animação](images/00-anatomia.png)

---

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Estrutura do repositório](#2-estrutura-do-repositório)
3. [Como funciona o README de perfil](#3-como-funciona-o-readme-de-perfil)
4. [O README.md seção por seção](#4-o-readmemd-seção-por-seção)
5. [A animação `takeoff.svg`](#5-a-animação-takeoffsvg)
   - [Anatomia da cena](#51-anatomia-da-cena)
   - [Quadro a quadro](#52-quadro-a-quadro)
   - [Linha do tempo](#53-linha-do-tempo)
   - [Referência das animações CSS](#54-referência-das-animações-css)
   - [Paleta de cores](#55-paleta-de-cores)
   - [Técnicas usadas](#56-técnicas-usadas)
6. [Como editar e personalizar](#6-como-editar-e-personalizar)
7. [Como testar localmente](#7-como-testar-localmente)
8. [Compatibilidade e limitações](#8-compatibilidade-e-limitações)
9. [Pontos de melhoria](#9-pontos-de-melhoria)
10. [Histórico](#10-histórico)

---

## 1. Visão geral

**Aeroflow** é um projeto aeronáutico que explora a integração entre tecnologia, engenharia e inovação na aviação, com a missão de tornar o voo mais **eficiente**, **seguro** e **sustentável**.

Este repositório é o **README de perfil** da organização/conta `aeroflow846-GPI` no GitHub. Ele não contém código executável: é a "vitrine" do projeto, formada por:

| Item | Descrição |
|---|---|
| `README.md` | Texto de apresentação, missão e tópicos do projeto |
| `takeoff.svg` | Animação de um avião em ASCII decolando dentro de uma janela de terminal |

**Tecnologias:** Markdown + HTML (aceito pelo GitHub), SVG e animações CSS (`@keyframes`). Não há dependências, build ou JavaScript.

---

## 2. Estrutura do repositório

```
aeroflow846-GPI/
├── README.md        # página exibida no perfil (≈ 30 linhas)
└── takeoff.svg      # animação 820×380 px (≈ 7 KB)
```

Esta documentação acrescenta:

```
docs/
├── DOCUMENTACAO.md          # este arquivo
└── images/
    ├── 00-anatomia.png      # cena anotada
    ├── 01…07-*.png          # quadros-chave da animação
    └── linha-do-tempo.svg   # diagrama do ciclo de 12 s
```

---

## 3. Como funciona o README de perfil

O GitHub trata de forma especial um repositório **com o mesmo nome do usuário** (`aeroflow846-GPI/aeroflow846-GPI`): o `README.md` dele aparece no topo da página de perfil `github.com/aeroflow846-GPI`.

Requisitos para funcionar:

1. O repositório precisa ser **público**.
2. O nome deve ser **idêntico** ao do usuário (incluindo maiúsculas/minúsculas e hífen).
3. O `README.md` deve estar na **raiz** do branch padrão.

> ℹ️ Para **organizações**, o README de perfil fica em outro lugar: um repositório chamado `.github` com o arquivo `profile/README.md`. Se `aeroflow846-GPI` for uma organização, mova os arquivos para lá.

---

## 4. O README.md seção por seção

O README usa HTML dentro do Markdown para centralizar o conteúdo (`<p align="center">`), recurso aceito pelo GitHub.

| # | Bloco | Código | Função |
|---|---|---|---|
| 1 | Banner | `<img src="takeoff.svg" width="100%" alt="avião decolando em ASCII" />` | Exibe a animação ocupando toda a largura; `alt` garante acessibilidade |
| 2 | Apresentação | `✈️ <b>Aeroflow</b> é um projeto aeronáutico…` | Diz o que é o projeto e os três pilares: tecnologia, engenharia, inovação |
| 3 | Missão | `Nossa missão é transformar ideias…` | Valores: eficiente, seguro, sustentável |
| 4 | Tópicos | `<code>engenharia-aeronautica</code>` … | 5 "etiquetas" visuais: `engenharia-aeronautica`, `tecnologia`, `inovacao`, `sustentabilidade`, `seguranca-de-voo` |
| 5 | Rodapé | `<i>Preparando para a decolagem... 🛫</i>` | Fecha com o tema da decolagem |

> Os `<code>` são apenas visuais. Para que os tópicos fiquem pesquisáveis no GitHub, cadastre-os também em **About → Topics** do repositório.

---

## 5. A animação `takeoff.svg`

Um único arquivo SVG de **820 × 380 px** simula um terminal executando `./takeoff.sh`: um avião em arte ASCII acelera pela pista, decola, recolhe o trem de pouso e some no céu. O ciclo dura **12 segundos** e se repete infinitamente.

### 5.1 Anatomia da cena

![Anatomia](images/00-anatomia.png)

| # | Elemento | Seletor / id | Posição | Comportamento |
|---|---|---|---|---|
| 1 | Janela do terminal | `rect` + 3 `circle` | topo, 30 px | Estática. Botões `#ff5f56`, `#ffbd2e`, `#27c93f` |
| 2 | Estrelas | `text.a.mid` com 9 `tspan` | céu | Estáticas |
| 3 | Nuvens | `g.clouds` | y 92–160 | Deslizam para a esquerda em loop de 24 s |
| 4 | Torre de controle | `g.a.mid` + `text.g.light` | x = 14 | Estática; luz verde pisca (0,8 s) |
| 5 | Pista 09/27 | `g.runway` | y 304–336 | Faixas centrais rolam (0,6 s) dando sensação de velocidade |
| 6 | Avião | `g.plane` | `translate(60,222)` | Corrida → rotação → subida (12 s) |
| 7 | Trem de pouso | `g.wheels` | sob a fuselagem | Some aos 55 % do ciclo |
| 8 | Prompt | `text` + `clipPath#typeclip` | rodapé, y = 368 | Digita o comando e mostra a mensagem final |

Elementos auxiliares do avião: `g.exhaust` (escape `≈≈` atrás da cauda) e `g.trail` (rastro `- - -` durante a subida).

### 5.2 Quadro a quadro

| Tempo | Quadro | O que acontece |
|---|---|---|
| **0,5 s** | ![](images/01-terminal-digitando.png) | **Digitando o comando.** O `clipPath#typeclip` cresce de 0 a 130 px em 16 passos, revelando `./takeoff.sh` letra a letra. Avião parado com o trem de pouso baixado. |
| **1,3 s** | ![](images/02-pronto-para-taxiar.png) | **Pronto para taxiar.** Comando completo. O escape `≈≈` aparece (a partir de 12 %) e começa a tremular. |
| **4,2 s** | ![](images/03-corrida-na-pista.png) | **Corrida na pista.** O avião acelera para a direita (curva `cubic-bezier(.55,0,.9,.6)`) enquanto as faixas da pista rolam. |
| **6,3 s** | ![](images/04-rotacao-decolagem.png) | **Rotação.** Entre 48 % e 56 % o nariz sobe até −9° e o avião deixa o solo. |
| **7,0 s** | ![](images/05-recolhendo-trem.png) | **Wheels up.** O trem de pouso já sumiu, o rastro aparece e o ângulo chega a −12°. |
| **8,6 s** | ![](images/06-subida.png) | **Subida.** O avião sai pelo canto superior direito (`translate(900px,-250px)`). |
| **10,6 s** | ![](images/07-mensagem-final.png) | **Mensagem final.** Aparece `✓ wheels up · rumo ao próximo deploy` (82 %–97 %), e então o ciclo recomeça. |

### 5.3 Linha do tempo

![Linha do tempo](images/linha-do-tempo.svg)

### 5.4 Referência das animações CSS

| Classe | `@keyframes` | Duração | O que anima | Detalhes |
|---|---|---|---|---|
| `.plane` | `fly` | 12 s | `transform` | 0–10 % parado em x=70 · 48 % x=330 · 56 % x=430, y=−30, −9° · 78 % x=900, y=−250, −12° |
| `.wheels` | `wheels` | 12 s | `opacity` | 1 até 52 %, 0 a partir de 55 % |
| `.exhaust` | `exhaust` + `exhaustVis` | 0,15 s + 12 s | `transform`, `opacity` | Tremula 4 px em 2 passos; visível de 12 % a 78 % |
| `.trail` | `trail` | 12 s | `opacity` | 0 → 0,9 entre 52 % e 58 %; some até 90 % |
| `.runway` | `scroll` | 0,6 s linear | `transform` | −48 px (= um ciclo do padrão `  ▬▬    `), loop sem emenda |
| `.clouds` | `clouds` | 24 s linear | `transform` | −820 px (= largura do SVG); nuvens duplicadas em x+820 |
| `.typed` | `type` | 12 s `steps(16)` | `width` do clipPath | 0 → 130 px nos primeiros 9 % |
| `.out` | `out` | 12 s | `opacity` | Mensagem visível de 82 % a 97 % |
| `.cursor` | `blink` | 1 s | `opacity` | Definida, mas **não usada** por nenhum elemento |
| `.light` | `blink` | 0,8 s `steps(1)` | `opacity` | Luz da torre |

O ponto de giro do avião é `transform-origin: 120px 60px` (centro aproximado da fuselagem), o que faz a rotação parecer natural.

### 5.5 Paleta de cores

A paleta segue o tema escuro do GitHub, para o banner se fundir com a página.

| Cor | Hex | Uso |
|---|---|---|
| ![](https://placehold.co/14x14/0d1117/0d1117.png) | `#0d1117` | Fundo / barra de título (início do gradiente) |
| ![](https://placehold.co/14x14/0b1426/0b1426.png) | `#0b1426` | Fim do gradiente (tom azulado de céu noturno) |
| ![](https://placehold.co/14x14/21262d/21262d.png) | `#21262d` | Bordas e divisórias |
| ![](https://placehold.co/14x14/30363d/30363d.png) | `#30363d` | Nuvens (`.dim`) |
| ![](https://placehold.co/14x14/484f58/484f58.png) | `#484f58` | Estrelas, torre, pista, rastro (`.mid`) |
| ![](https://placehold.co/14x14/8b949e/8b949e.png) | `#8b949e` | Texto do título e do prompt (`.t`) |
| ![](https://placehold.co/14x14/c9d1d9/c9d1d9.png) | `#c9d1d9` | Avião e comando digitado (`.a`) |
| ![](https://placehold.co/14x14/3fb950/3fb950.png) | `#3fb950` | Luz da torre e ✓ (`.g`) |
| ![](https://placehold.co/14x14/58a6ff/58a6ff.png) | `#58a6ff` | Números da pista 09/27 (`.b`) |

Fonte: pilha monoespaçada `ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace` — usa a fonte do sistema do visitante.

### 5.6 Técnicas usadas

- **Arte ASCII em `<text>`** com `white-space: pre`, preservando os espaços que desenham as figuras.
- **Loop sem emenda:** nuvens duplicadas exatamente uma largura (820 px) à frente; pista deslocada exatamente um período do padrão (48 px).
- **Efeito de digitação sem JavaScript:** um `clipPath` cuja largura cresce com `steps(16)`.
- **Recorte da cena:** `clipPath#screen` impede que o avião "vaze" sobre a barra de título e o prompt ao sair da tela.
- **Coreografia por porcentagens:** todas as animações principais têm 12 s, então os eventos se sincronizam pelo mesmo relógio.
- **Curvas de aceleração por trecho:** `animation-timing-function` definida dentro dos keyframes (`cubic-bezier` na corrida, `ease-in` na rotação, `linear` na subida).

---

## 6. Como editar e personalizar

| Quero… | Onde mexer |
|---|---|
| Mudar o comando do terminal | Texto da barra de título (`y="19"`) e do prompt (`x="209"`). Se mudar o tamanho, ajuste a largura `130px` em `@keyframes type`, o `width` do `#typeclip` e o número de `steps()` (cerca de 1 passo por caractere) |
| Mudar a mensagem final | `<text class="mono t out">` no fim do arquivo |
| Deixar mais rápido/lento | Troque `12s` em **todas** as classes do ciclo (`.plane`, `.wheels`, `exhaustVis`, `.trail`, `.typed`, `.out`) pelo mesmo valor |
| Mudar a trajetória | Porcentagens e `translate/rotate` em `@keyframes fly` |
| Trocar os números da pista | Textos `09` e `27` (as cabeceiras opostas sempre diferem em 18) |
| Mudar cores | Classes `.t .a .dim .mid .g .b` no `<style>` e o gradiente `#bg` |
| Texto do perfil | `README.md` |

---

## 7. Como testar localmente

1. Abra `takeoff.svg` diretamente no navegador (Chrome, Edge, Firefox) — a animação roda sozinha.
2. Para ver o README como no GitHub, use a pré-visualização Markdown do VS Code (`Ctrl+Shift+V`) ou faça push para um branch e abra no GitHub.
3. Para gerar quadros estáticos (como os desta documentação), carregue o SVG numa página HTML e congele as animações num instante `t` (ms):

   ```js
   document.getAnimations().forEach(a => { a.pause(); a.currentTime = 6300; });
   ```

   Depois capture com o navegador headless:

   ```powershell
   & "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --window-size=820,380 --screenshot=quadro.png quadro.html
   ```

---

## 8. Compatibilidade e limitações

- **GitHub:** exibe SVGs via `<img>`, então as animações CSS funcionam, mas **scripts e fontes externas não**. O arquivo respeita isso (só CSS, fontes do sistema).
- **Fontes:** a arte ASCII depende de uma fonte monoespaçada; em sistemas sem as fontes listadas, o alinhamento pode variar levemente.
- **Tema claro:** as cores foram pensadas para o tema escuro. No tema claro o banner continua legível (tem fundo próprio), mas destaca-se como um bloco escuro.
- **Acessibilidade:** a animação não respeita `prefers-reduced-motion`; o `alt` da imagem descreve o conteúdo.
- **Celular:** `width="100%"` faz o banner encolher; o texto do terminal fica pequeno, porém legível.

---

## 9. Pontos de melhoria

Observados ao analisar o arquivo e os quadros renderizados:

1. **Movimento reduzido** — adicionar ao `<style>`:
   ```css
   @media (prefers-reduced-motion: reduce) { * { animation: none !important; } }
   ```
2. **Classe não usada** — `.cursor` está definida mas nenhum elemento a usa. Pode ser removida ou aplicada a um `▋` após o comando digitado.
3. **Pista curta** — as linhas `════` terminam por volta de x≈772 e não alcançam a borda direita (820 px), deixando uma falha visível à direita (veja os quadros). Acrescentar ~4 caracteres resolve.
4. **Sobreposição na pista** — as faixas `▬▬` que rolam passam por baixo de `09` e `27`. Um pequeno `rect` de fundo atrás dos números deixaria a leitura limpa.
5. **Espaço no prompt** — há um vão grande entre `~$` e `./takeoff.sh` (texto começa em x=209). Aproximar para ~x=200 deixa mais natural.
6. **Organização** — se a conta for uma organização, mover para `.github/profile/README.md` (ver [seção 3](#3-como-funciona-o-readme-de-perfil)).
7. **Conteúdo do perfil** — considerar adicionar links (site, contato, repositórios principais) e cadastrar os tópicos no campo *About*.

---

## 10. Histórico

| Data | Commit | Mudança |
|---|---|---|
| 08/11/2026 22:29 | `84143c1` | Commit inicial |
| 08/11/2026 22:30 | `2bb748e` | Upload de `README.md` e `takeoff.svg` |
| 08/11/2026 22:31–22:38 | `7dac6f5` → `76991a5` | 4 ajustes no `README.md` |
