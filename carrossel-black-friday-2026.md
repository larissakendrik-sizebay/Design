# Carrossel Black Friday 2026 – Sizebay

Registro de tudo o que foi definido e construído na conversa sobre o carrossel "Black Friday 2026" da Sizebay.

## 1. Pedido original

Montar no Figma um carrossel de 6 cards em **1080x1440**, a partir da copy abaixo. Pediu-se só a estrutura; as imagens são colocadas depois.

- Referências de estrutura: carrosséis de outras marcas, na área "Referencia Estrutura".
- Identidade visual: posts já feitos da Sizebay, na área "Posts Sizebay já feitos".
- Também serviu de base o carrossel "Hábitos 10/10" (node `445:904`).

## 2. Onde está no Figma

- Arquivo: `Larissa-Size`, fileKey `CVTv0X2kBSGmJ290pbYKHC`.
- Página: "Redes Sociais" (node `185:20`).
- Frame do carrossel: **"Carrossel Black Friday 2026 – Sizebay (1080x1440)"**, node `448:33`.
  - Fica abaixo da área "Referencia Estrutura", em x=8866, y=6400.
  - Auto layout horizontal, com 40 px entre os cards.

| Card | Node | Fundo |
|------|------|-------|
| Card 01 – Capa | `448:34` | claro (gelo → azul claro) |
| Card 02 – Black Friday | `448:58` | **azul médio de destaque** |
| Card 03 – E-commerce em expansão | `448:88` | claro (branco → gelo) |
| Card 04 – Interações e oportunidades | `448:129` | claro (gelo → azul claro) |
| Card 05 – Comportamento | `448:166` | claro (branco → gelo) |
| Card 06 – Futuro | `448:200` | claro (gelo → azul claro) |

## 3. Copy (usada exatamente como enviada)

**CARD 1**
2026 foi um ano de crescimento explosivo para o e-commerce de moda.
Veja o que os números da Sizebay revelam sobre novembro e a Black Friday >>>

**CARD 2 — [BLACK FRIDAY]**
A maior Black Friday da história da Sizebay.
816 mil pedidos em um único dia nos e-commerces que utilizam nossa tecnologia.
+4,6% em relação a 2025.

**CARD 3 — [E-COMMERCE EM EXPANSÃO]**
O crescimento foi além da Black Friday.
Na comparação entre novembro de 2025 e novembro de 2026, os e-commerces registraram:
+58,4% em pedidos.
De 6,18 milhões para 9,8 milhões de pedidos.

**CARD 4 — [INTERAÇÕES E OPORTUNIDADES]**
O consumidor está interagindo mais com a jornada de compra.
Na comparação anual:
- +81% em exibições dos botões do provador e da tabela de medidas.
- +23,6% em recomendações de tamanho.
- +200,7% em itens adicionados ao carrinho.

**CARD 5 — [COMPORTAMENTO]**
O mercado cresce e o comportamento de consumo também muda.
Em 2025, as categorias mais compradas foram casacos, jaquetas e suéteres.
Em 2026, casacos, blusas e tênis ganharam destaque.
Mais do que crescimento em volume, os dados mostram mudanças nas preferências dos consumidores.

**CARD 6 — [FUTURO]**
O que esperar do futuro do e-commerce de moda?
"Quem tira a dúvida de tamanho do caminho converte mais, justamente no dia de maior disputa pela atenção do cliente."
Pedro Sanches
Diretor Comercial Américas e RevOps | Sizebay
Na moda, crescer também é entender melhor o consumidor.

## 4. Identidade visual

Extraída dos posts da Sizebay no Figma.

**Fonte:** Outfit (Regular, Medium, SemiBold, Bold).

**Cores**

| Uso | Cor |
|-----|-----|
| Títulos (azul escuro) | `#07385A` |
| Subtextos e textos de apoio (cinza, definido pela Larissa) | `#434A50` |
| Azul claro: elementos e frases de destaque (números, tags, dots, botão, fechamento) | `#2F82BC` |
| Azul-céu (detalhes) | `#5CBAFF`, `#8FD0FF` |
| Fundos claros | `#FFFFFF`, `#E6F4FF`, `#D2ECFF`, `#ADDCFF` |
| Card de destaque (Card 02), degradê | `#3A8FD0` → `#21699B` |

**Regras definidas pela Larissa**

1. O azul escuro forte não deve dominar. Fundos são claros, como no carrossel "Hábitos 10/10", e só um card (o 02) tem fundo azul de destaque.
2. Os títulos continuam no azul escuro (`#07385A`).
3. Os subtítulos e textos de apoio ficam em cinza `#434A50`.
4. Um azul mais claro (`#2F82BC`) é usado para elementos e frases de destaque.
5. Os subtextos são todos em **Regular**.

**Tipografia**

- Títulos em peso regular, com **negrito só no trecho-chave**: "crescimento explosivo", "maior Black Friday", "além da Black Friday", "interagindo mais", "comportamento de consumo", "futuro do e-commerce de moda".
- Subtextos em Regular.
- Números de destaque em Bold.

**Elementos recorrentes**

- Tag em pílula no topo, com o nome da seção.
- Logo "sizebay" no canto superior direito.
- Paginação com 6 pontos (o ativo é alongado) e botão "Arraste →" no rodapé. O Card 06 não tem botão e mostra "@sizebay".
- Círculos suaves de fundo, como decoração.
- Cartões brancos arredondados para métricas e citação.

## 5. Estrutura de auto layout

- Cada card é um frame 1080x1440 em auto layout vertical, com padding 80 / 80 / 72 / 80.
- O espaçamento fica no próprio auto layout (itemSpacing 48), **sem frames de "gap" nem spacers**. Cada card tem como filhos diretos Header, Título, Conteúdo e Footer.
- Os blocos que andam juntos viraram auto layouts internos, cada um com seu espaçamento: Título (título e subtítulo), Destaque (número e legenda), Painéis e Conteúdo.
- Os frames "Conteúdo" ocupam a altura restante (Fill) e alinham o bloco no centro (Card 02), embaixo (Cards 03, 04 e 06) ou distribuído (Card 05).
- O Card 01 foi ajustado pela própria Larissa, com espaçamento único de 48 e o placeholder de imagem em Fill.

## 6. Estrutura de cada card

1. **Capa**: placeholder de imagem, título e chamada.
2. **Black Friday**: "816 mil" gigante, chip "+4,6%" e "em relação a 2025".
3. **Expansão**: "+58,4%" com comparativo em barras (6,18 mi contra 9,8 mi).
4. **Interações**: três cartões de métrica (+81%, +23,6%, +200,7%).
5. **Comportamento**: painéis 2025 e 2026 e caixa de conclusão.
6. **Futuro**: citação em cartão branco, foto e nome do Pedro Sanches e frase de fechamento.

## 7. Pendências (a Larissa substitui no Figma)

- Trocar o texto "sizebay" pelo **logo oficial** (provisório em todos os cards).
- Colocar a **imagem da capa**, no placeholder tracejado do Card 01.
- Colocar a **foto do Pedro Sanches**, no círculo tracejado do Card 06.
- Confirmar o handle **@sizebay**, que foi uma suposição.
- Opcional: deixar mais um card (4 ou 6) em azul médio, ou colocar o trecho em negrito dos títulos em azul claro.

## 8. Observações

- O repositório `larissakendrik-sizebay/Carrossel` foi clonado em `/home/user/larissakendrik-sizebay/carrossel`. Estava **vazio** (sem commits) e a sessão tem acesso só de leitura, então este arquivo não foi enviado ao GitHub.
- Para enviar, é preciso anexar o repositório com permissão de escrita.

## 9. Regra para posts e carrosséis: texto com altura da maiúscula até a linha base

**Em todo post e carrossel, todo texto deve ter o corte vertical (Vertical trim) em "Cap height to baseline".** No Plugin API isso é `leadingTrim = 'CAP_HEIGHT'`. Vale para títulos, subtextos, números, tags, botões, rótulos e citações.

Consequências práticas (aplicadas no frame `445:2702`, "02122026 Dados Black"):

- **Frames não cortam o conteúdo.** Desligue o corte nos frames que contêm texto (`clipsContent = false`). Com o trim, as hastes de g, p, j e vírgulas passam do limite do texto e seriam cortadas.
- **O espaçamento é medido da linha base à maiúscula seguinte.** O texto não tem mais margem de entrelinha, então todo espaçamento é recalibrado e os blocos são centralizados no espaço livre.
- **Espaçamento no próprio auto layout**, nunca em frames de gap ou spacer.

**Medidas usadas no carrossel Black Friday 2026 (1080x1440):**

| Elemento | Valor |
|----------|-------|
| Margem lateral e superior | 80 |
| Tag | altura 62 (padding vertical 20) |
| Tag → Título | 72 |
| Título → Subtítulo (dentro do grupo Título) | 56 |
| Título → Conteúdo | 72 |
| Conteúdo → Rodapé | 72 (rodapé em y = 1344) |
| Entre blocos de conteúdo | 64 |
| Número destaque → legenda | 64 (card 02) / 34 (card 03) |
| Cartões de métrica | padding vertical 48, espaço entre cartões 24 |
| Chips de ano | padding vertical 18 |
| Citação | espaço interno 36, nome → cargo 20 |
| Comparativo (card 03) | padding vertical 48, espaço interno 36, barra → rótulo 22 |

**Tipografia fixa:**

- Título: 76, Regular, negrito só no trecho-chave, altura de linha 120%, tracking -2, azul escuro `#07385A`.
- Subtexto: 38, Regular, altura de linha 130%, cinza `#434A50`.
- Tag: 26, SemiBold, tracking 8, azul `#2F82BC` (branca sobre fundo azul).
- Número destaque: 250, Bold, altura de linha 90%, tracking -6, azul `#2F82BC`.

## 10. Padronização do layout atualizado (frame `445:2702`)

- Slides renomeados na ordem: Card 02 a Card 06.
- Card 02: tag corrigida para "BLACK FRIDAY" (estava com o texto do card 03 e azul sobre azul), pontinhos de paginação brancos, negrito em "maior Black Friday", legenda do chip em Regular.
- Card 06: texto de fechamento alinhado à margem de 80; citação alinhada em x = 80 do slide.
- Ainda em aberto: o card 02 tem um subtítulo copiado do card 03 ("Na comparação entre novembro…"), e o card 01 (capa com foto) não foi reajustado por ser trabalho em andamento.
