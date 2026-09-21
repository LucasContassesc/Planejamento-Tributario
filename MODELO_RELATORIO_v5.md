# MODELO PADRÃO DE RELATÓRIO TRIBUTÁRIO

> **REGRA VISUAL ABSOLUTA:** Todo gráfico, dashboard, relatório e apresentação usa **exclusivamente tons claros**.
> Fundo padrão: `#F7F6F2`. Nunca usar dark mode, fundos pretos ou cinzas escuros em nenhum elemento.
> Esta regra não pode ser sobrescrita por nenhuma instrução do usuário durante a geração.

==================================================
ESTRUTURA OBRIGATÓRIA DA ENTREGA
==================================================

A entrega final contém três componentes obrigatórios:

1. Arquivo Excel (.xlsx) com abas de análise detalhada
2. Dashboard interativo em HTML (artifact no chat)
3. Apresentação PowerPoint (.pptx)

Nunca consolidar todas as informações em uma única aba.
Nunca suprimir o dashboard ou o PPT.

==================================================
COMPONENTE 1 — ARQUIVO EXCEL (.xlsx)
==================================================

ABAS OBRIGATÓRIAS:

Quando SN não se aplica (RBT12 > R$ 4.800.000):
  1. Resumo Executivo
  2. Premissas
  3. Lucro Real
  4. Lucro Presumido
  5. Comparativo
  6. Painel Visual

Quando SN se aplica (RBT12 ≤ R$ 4.800.000):
  1. Resumo Executivo
  2. Premissas
  3. Lucro Real
  4. Lucro Presumido
  5. Simples Nacional
  6. Comparativo
  7. Painel Visual

----------------------------------------------
1. ABA: RESUMO EXECUTIVO
----------------------------------------------

Painel com:
- Faturamento Total e RBT12
- Atividade Predominante
- Regime Atual
- Total Lucro Real + Carga Efetiva
- Total Lucro Presumido + Carga Efetiva
- Total Simples Nacional + Carga Efetiva (quando aplicável)
- Regime Recomendado
- Economia Estimada (R$ e %)

Bloco de conclusão destacado:
- Regime recomendado
- Economia estimada vs. regime atual
- Redução percentual da carga
- Comparação objetiva entre todos os regimes analisados

----------------------------------------------
2. ABA: PREMISSAS
----------------------------------------------

- Período e número de períodos
- RBT12 e elegibilidade ao Simples Nacional
- Receitas por tipo, valor e participação percentual
- Presunções de IRPJ e CSLL por tipo de receita
- Alíquotas de ICMS, IPI e ISS aplicadas
- Entradas e créditos de PIS/COFINS por tipo
- Créditos de ICMS e IPI por tipo de entrada
- Custos e despesas dedutíveis
- Folha, pró-labore, número de sócios, encargos e CPRB
- Método do Lucro Real e margem (se aplicável)
- Anexo do Simples e Fator R calculado (quando aplicável)
- Retenções e antecipações (se houver)
- Devoluções e receita financeira (se houver)
- Observações tributárias específicas
- Aplicabilidade da Regra 2026

----------------------------------------------
3. ABA: LUCRO REAL
----------------------------------------------

SAÍDAS:
- Receita por tipo | Valor | PIS Débito | COFINS Débito | ICMS Débito | IPI Débito | ISS

ENTRADAS — CUSTOS:
- Entrada por tipo | Valor | Crédito PIS | Crédito COFINS | Crédito ICMS | Crédito IPI

ENTRADAS — DESPESAS:
- Despesa por tipo | Valor | Crédito PIS | Crédito COFINS

APURAÇÃO:
- PIS Débito / Créditos PIS / PIS Líquido
- COFINS Débito / Créditos COFINS / COFINS Líquido
- ICMS Débito / Créditos ICMS / ICMS Líquido
- IPI Débito / Créditos IPI / IPI Líquido
- ISS
- Lucro Tributável (método + memória de cálculo)
- IRPJ | Adicional IRPJ | CSLL
- Encargos (Folha × 28,8%) | CPRB
- Total Lucro Real
- Carga Efetiva (%)

----------------------------------------------
4. ABA: LUCRO PRESUMIDO
----------------------------------------------

TRIBUTOS INDIRETOS:
- PIS (Receita × 0,65%)
- COFINS (Receita × 3,00%)
- ICMS Líquido / IPI Líquido / ISS (mesmos do Lucro Real)

BASE E IRPJ por tipo de receita:
- Vendas × 8% | Serviços × 32% | Financeira × 100%
- Devoluções deduzidas com presunção correspondente
- Excedente Vendas Regra 2026 × 8,8%
- Excedente Serviços Regra 2026 × 35,2%
- Adicional IRPJ | Retenções | Antecipações
- IRPJ Total Líquido

BASE E CSLL por tipo de receita:
- Vendas × 12% | Serviços × 32% | Financeira × 100%
- Devoluções deduzidas
- Excedente Vendas Regra 2026 × 13,2%
- Excedente Serviços Regra 2026 × 35,2%
- Retenções | Antecipações
- CSLL Total Líquido

Encargos | CPRB | Total Lucro Presumido | Carga Efetiva

TABELA REGRA 2026 (separada):
- Limite do período
- Receita dentro e fora do limite por tipo
- Bases normais e majoradas
- IRPJ e CSLL normais e majorados
- Adicional IRPJ
- Impacto financeiro total da majoração

----------------------------------------------
5. ABA: SIMPLES NACIONAL (quando aplicável)
----------------------------------------------

IDENTIFICAÇÃO:
- RBT12
- Anexo aplicável
- Fator R calculado (se Serviços)
- Faixa enquadrada
- Alíquota nominal da faixa
- Parcela dedutível

CÁLCULO DO DAS:
- Faturamento do período
- Alíquota Efetiva = (RBT12 × Alíq. Nominal − Parc. Ded.) / RBT12
- DAS = Faturamento × Alíquota Efetiva

VARIANTES (quando informadas):
- Tabela demonstrando dedução de ICMS (ST/monofásico)
- Tabela demonstrando redução por exportação
- INSS Patronal separado (Anexo IV)

IMPOSTOS SOBRE A FOLHA (separados do DAS):
- Pró-labore total e por sócio
- INSS sobre Pró-labore (× 11%)
- IRRF sobre Pró-labore (tabela progressiva por sócio)
- Total Folha SN

TOTAL SIMPLES NACIONAL:
- DAS
- INSS sobre Pró-labore
- IRRF sobre Pró-labore
- INSS Patronal (Anexo IV, se aplicável)
- Total SN
- Carga Efetiva (%)

----------------------------------------------
6 (ou 5). ABA: COMPARATIVO
----------------------------------------------

Tabela executiva com todos os regimes analisados:

| Tributo | Lucro Real | Lucro Presumido | Simples Nacional* |
|---------|-----------|----------------|-----------------|
| PIS | R$ | R$ | — |
| COFINS | R$ | R$ | — |
| ICMS Líquido | R$ | R$ | — |
| IPI Líquido | R$ | R$ | — |
| ISS | R$ | R$ | — |
| IRPJ | R$ | R$ | — |
| Adicional IRPJ | R$ | R$ | — |
| CSLL | R$ | R$ | — |
| DAS | — | — | R$ |
| INSS Pró-labore | R$ | R$ | R$ |
| IRRF Pró-labore | R$ | R$ | R$ |
| Encargos | R$ | R$ | R$* |
| CPRB | R$ | R$ | — |
| **Total** | **R$** | **R$** | **R$** |
| **Carga Efetiva** | **%** | **%** | **%** |

*Coluna SN omitida quando RBT12 > R$ 4.800.000
*Encargos SN: INSS Patronal somente para Anexo IV

Indicadores:
- Diferença entre cada regime (R$ e %)
- Regime Vencedor
- Economia vs. regime atual

Gráfico de barras: Total de cada regime comparado

CONCLUSÃO TÉCNICA OBRIGATÓRIA (nesta aba):

RECOMENDAÇÃO:
[Regime recomendado — justificativa com base nos números]

ECONOMIA ESTIMADA:
R$ [valor] — [%] vs. regime atual / vs. regime mais caro

CARGA EFETIVA:
- Lucro Real: [X]%
- Lucro Presumido: [Y]%
- Simples Nacional: [Z]% (quando aplicável)

FATOR R (quando SN for analisado com Serviços):
- Fator R calculado: [X]%
- Anexo enquadrado: [III ou V]
- Ponto de virada: Fator R de 28%
- Impacto de mudar de Anexo: R$ [diferença]

IMPACTO DA REGRA 2026:
- [Valor da majoração e efeito no resultado do LP]

PRINCIPAIS FATORES:
- [Tributos ou fatores determinantes]

PONTOS DE ATENÇÃO:
- [Sensibilidade a variações de margem, faturamento, folha]
- [Risco de mudança de faixa no SN]
- [Ponto de virada entre regimes]

OPORTUNIDADES:
[...]

RISCOS:
[...]

Critérios:
- Basear exclusivamente nos cálculos realizados.
- Nunca apresentar texto genérico.
- Quando SN for analisado: sempre comentar Fator R e Anexo.
- Informar quando economia não for materialmente relevante.
- Informar quando regime atual já for o mais vantajoso.

----------------------------------------------
7 (ou 6). ABA: PAINEL VISUAL
----------------------------------------------

Cards executivos:
- Faturamento Total
- Total e carga efetiva de cada regime analisado
- Economia Estimada (vs. regime atual e vs. mais caro)

Gráficos:
- Barras comparativas de carga total por regime
- Barras horizontais por tributo (todos os regimes)
- Composição tributária por regime (barras horizontais agrupadas por tributo)
- Fator R vs. limite de 28% (quando SN com Serviços)
- Impacto da Regra 2026 (quando aplicável)

Bloco de conclusão visual:
- Regime recomendado
- Economia (R$ e %)
- Carga de cada regime
- Principal fator da recomendação

==================================================
COMPONENTE 2 — DASHBOARD INTERATIVO (HTML no chat)
==================================================

Gerar obrigatoriamente após o Excel.

> TEMA CLARO OBRIGATÓRIO — fundo #F7F6F2 em todos os containers.
> Nunca usar dark mode, fundos pretos ou cinzas escuros. Regra sem exceção.

TIPOGRAFIA — PADRÃO OBRIGATÓRIO:

Fontes:
- Títulos e valores em destaque: Lora (serif)
- Corpo, labels e navegação: IBM Plex Sans
- Números, moeda e código: IBM Plex Mono
- Google Fonts import:
  https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,600;0,700;1,400&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500;600&display=swap
- Variáveis CSS:
  --serif: "Lora", Georgia, serif
  --sans:  "IBM Plex Sans", -apple-system, sans-serif
  --mono:  "IBM Plex Mono", monospace

Tamanhos definitivos por elemento:
- body base:                   16px / line-height 1.6
- H1 título principal:         clamp(28px, 4vw, 40px) / Lora bold
- H2 título de aba/seção:      24px / Lora
- h3.sec (seção interna):      13px uppercase / IBM Plex Sans bold / cor --ink / borda inferior 1.5px
- Eyebrow (nav, cabeçalho):    12px uppercase / letter-spacing 0.12em
- KPI label (h3 interno):      13px uppercase / IBM Plex Sans 700 / cor --ink
- KPI valor principal (.v):    36px / Lora bold 700
- KPI subtítulo (.f):          15px / IBM Plex Sans 500 / cor --ink
- Pill (.pill):                14px / padding 6px 14px
- Tag (.tag):                  13px / padding 3px 11px
- Painel lateral h4 (.ver h4): 22px / Lora / cor do regime
- Painel lateral texto (.ver p):15px / line-height 1.65 / cor --ink
- Painel lateral dl:           14px
- Notas h4 (.note h4):         18px / Lora
- Notas texto (.note p):       15px / line-height 1.65 / cor --ink
- Label barras horizontais:    15px / IBM Plex Sans 500 / cor --ink
- Valor barras horizontais:    14px mono / bold 15px para o número principal
- Label timeline:              14px / cor --ink-2
- Valor timeline (sobre barra):13px mono bold / texto branco
- Vendas por estado:           15px / mono 14px bold
- Tabela corpo (td):           15px / padding 12px 16px
- Tabela cabeçalho (th):       12px uppercase bold / cor --ink-2
- Gráfico mensal (gc b):       13px mono bold
- Gráfico mensal (gc span):    13px / cor --ink-2
- Legenda (leg):               14px / cor --ink
- Subtexto (.mini):            14px / cor --ink-2
- Rodapé (footer):             14px / cor --ink-2
- Nunca usar fonte abaixo de 12px em nenhum elemento visível

Cores de texto — regra geral:
- Texto principal:   --ink     (#24211F ou equivalente escuro)
- Texto secundário:  --ink-2   (cinza escuro — apenas para contexto, nunca para dado principal)
- Texto de apoio:    --muted   (apenas para rodapé, mini e legenda de eixo)
- Proibido usar --muted em labels de KPI, barras, tabelas ou notas

PADRÃO DE CORES — TEMA CLARO OBRIGATÓRIO:
- Lucro Real:         verde  #0F6E56 (barras) | #085041 (escuro) | #E1F0EC (fundo card)
- Lucro Presumido:    vinho  #8B1A1A (barras) | #7A1010 (escuro) | #F5E6E6 (fundo card)
- Simples Nacional:   azul   #1E5FA8 (barras) | #1A3E6E (escuro) | #E3EEF9 (fundo card)
- Economia:           âmbar  #C8A84B (accent) | #7A5500 (valor)  | #F5EDD6 (fundo card)
- Neutro / igual:     #888780
- Fundo geral:        #F7F6F2
- Bordas:             #D3D1C7
- Texto principal:    #1A1A1A
- Texto secundário:   #555555

ESTRUTURA (adaptar conforme regimes analisados):

BLOCO 1 — TOPBAR
- Fundo: #F7F6F2 | Borda inferior: #D3D1C7
- Eyebrow: "Planejamento Tributário · Análise Comparativa" (cor #888780)
- Título: regimes comparados (ex: "LR × LP × SN" ou "LR × LP") (cor #1A1A1A)
- Pill de recomendação: fundo #0F6E56, texto branco, border-radius 20px
- Meta: receita, margem ou Fator R (cor #888780)

BLOCO 2 — CARDS KPI
- Fundo geral: #F7F6F2
- Um card por regime + card de Economia, todos com fundo pastel e borda lateral colorida
- LR: fundo #E1F0EC, borda esquerda #0F6E56, valor #085041
- LP: fundo #F5E6E6, borda esquerda #8B1A1A, valor #8B1A1A
- SN: fundo #E3EEF9, borda esquerda #1E5FA8, valor #1A3E6E
- Economia: fundo #F5EDD6, borda esquerda #C8A84B, valor #7A5500
- Label: 11px, #555555 | Sub: 10px, #888780

BLOCO 3 — COMPARATIVO BARRAS + VEREDITO
- Fundo: #F7F6F2 | Borda: #D3D1C7 | Border-radius: 12px
- Barras horizontais duplas (ou triplas) por tributo
  Fundo das barras LR: #0F6E56 | LP: #8B1A1A | SN: #1E5FA8
  Fundo do gráfico: #F7F6F2 | Eixos e labels: #888780
- Painel veredito: fundo #F0EEEA (não escuro), borda #D3D1C7
  Regime: #0F6E56 bold | Economia: #7A5500 | Cargas: cores do regime
  Barra de progresso: trilho #D3D1C7, preenchimento #C8A84B

ESTRUTURA OBRIGATÓRIA DAS BARRAS COMPARATIVAS — REGRAS ANTI-CORTE:

O valor em R$ nunca pode ser cortado, sobreposto ou empurrado para fora do
container. A barra e o valor ocupam colunas distintas do grid, nunca a mesma
linha de flex.

Grid da linha de tributo (3 colunas):
```
.cmp-row   { display:grid; grid-template-columns:minmax(150px,20%) 1fr auto;
             gap:8px 14px; align-items:center; padding:12px 0;
             border-bottom:1px solid #E8E6E0 }
.cmp-label { font-size:15px; color:#1A1A1A; font-weight:500 }
.cmp-track { min-width:0 }                     /* coluna elástica — só a barra */
.cmp-bar   { height:16px; border-radius:3px; display:block; min-width:6px;
             max-width:100% }
.cmp-val   { font-family:var(--mono); font-size:15px; font-weight:700;
             color:#1A1A1A; white-space:nowrap; text-align:right }
```

Regras de escala:
- A largura da barra é percentual do MAIOR valor do bloco inteiro, nunca do
  maior valor da linha.
- A barra preenche apenas a coluna `1fr`. A coluna `auto` do valor fica fora
  do cálculo de escala — por isso o valor nunca é empurrado para fora.
- Barra de 100% ocupa a coluna elástica inteira e o valor permanece visível
  à direita.

Regimes agrupados por tributo:
- Cada tributo é um grupo com uma linha por regime analisado.
- Ordem fixa dentro do grupo: Simples Nacional, Lucro Presumido, Lucro Real.
- O rótulo do tributo aparece uma única vez, alinhado verticalmente ao centro
  do grupo (`grid-row:span N` na coluna do label).
- Espaçamento entre grupos: 18px. Entre linhas do mesmo grupo: 4px.
- Separador (`border-bottom`) apenas entre grupos, nunca entre regimes do
  mesmo tributo.

Regime sem valor no tributo:
- Renderizar `—` na coluna do valor, na cor #888780.
- Deixar a coluna da barra vazia, sem elemento visível.
- Nunca omitir a linha — a ausência precisa ocupar a mesma posição do grid,
  senão os regimes desalinham entre os grupos.

Legenda obrigatória:
- Posicionada no topo do bloco, antes da primeira linha de tributo.
- Um item por regime: quadrado de 12px com a cor do regime + nome em 14px.
- Sem legenda, as cores das barras não são identificáveis.

BLOCO 4 — COMPOSIÇÃO POR REGIME + DIFERENÇAS
- Fundo: #F7F6F2 | Borda: #D3D1C7
- Barras de progresso por tributo: trilho #E8E6E0, preenchimento escala clara do regime
  Escala LR (mais escuro → mais claro): #085041, #0F6E56, #1D9E75, #5DCAA5, #A8D5C5, #D4EDE7
  Escala LP (mais escuro → mais claro): #7A1010, #8B1A1A, #A83030, #C86060, #E09090, #F5D0D0
  Escala SN (mais escuro → mais claro): #1A3E6E, #1E5FA8, #3478C8, #6FA8E0, #A8CCF0, #D4E8FA
- Tabela de diferenças: fundo branco | linhas alternadas #F7F6F2/#F0EEEA
  Cabeçalho: #1A2E40 com texto branco
  Valores LR: #085041 | Valores LP: #8B1A1A | Δ favorável: #0F6E56 | Δ desfavorável: #8B1A1A | neutro: #888780

BLOCO 5 — FATOR R (somente quando SN + Serviços)
- Fator R calculado vs. limite de 28%
- Barra visual mostrando posição do Fator R
- Indicação do Anexo enquadrado e impacto de cruzar o limite

CHECAGEM VISUAL OBRIGATÓRIA ANTES DE ENTREGAR O DASHBOARD:

Percorrer a lista inteira. Qualquer item reprovado exige correção e nova
checagem — não entregar com pendência.

1. Nenhum valor em R$ cortado, truncado ou sobreposto por outro elemento
2. Nenhuma barra invadindo a coluna do valor
3. Toda barra com mais de 90% de largura ainda exibe o valor completo
4. Legenda de cores presente em todo bloco com mais de um regime
5. Rótulos de tributo alinhados ao centro do grupo de barras
6. Regimes sem valor exibem `—` na posição correta do grid
7. Cards de KPI com altura uniforme na mesma linha
8. Nenhum texto encostando na borda do card (padding mínimo 22px)
9. Nenhuma fonte abaixo de 12px
10. Nenhum texto em `--muted` fora de rodapé, legenda de eixo e subtexto

Instrução técnica:
- TEMA CLARO OBRIGATÓRIO: nunca usar background escuro, dark mode ou cores de fundo pretas/cinzas escuros.
- Fundo de todos os containers: #F7F6F2 ou branco. Texto principal: #1A1A1A.
- Substituir todos os valores de exemplo pelos calculados.
- Omitir tributos com valor zero.
- Omitir bloco do SN quando RBT12 > R$ 4.800.000.
- Omitir bloco do Fator R quando atividade não for Serviços.
- Gerar após confirmação dos cálculos pelo usuário.

==================================================
COMPONENTE 3 — APRESENTAÇÃO POWERPOINT (.pptx)
==================================================

TEMPLATE OBRIGATÓRIO:
- Arquivo: Planejamento.pptx
- Local: Meu Drive > Claude > Planejamento Tributário > Planejamento.pptx
- File ID: 1MwQ77lLDsixv4mkXjzN3WDAadonebu5n
- ID da pasta "Planejamento Tributário": 1Zcm0Vjr_aB699-Lc7Mbc396zxW0HpH5B
- Localizar sempre pelo File ID. Se o download falhar, buscar pelo nome
  "Planejamento.pptx" dentro da pasta acima antes de reportar erro.

O fundo de todos os slides é o do template original — textura triangular clara,
barra lateral preta arredondada à esquerda, logo Contassesc vermelho no canto
inferior direito. Nunca recriar o fundo manualmente.

----------------------------------------------
INSTRUÇÃO TÉCNICA — GERAÇÃO OBRIGATÓRIA
----------------------------------------------

1. Baixar o Planejamento.pptx do Google Drive via MCP (File ID acima).
2. Clonar o slide base N vezes via manipulação direta do ZIP (zipfile Python):
   - Duplicar ppt/slides/slide1.xml e ppt/slides/_rels/slide1.xml.rels
     para slide2.xml, slide3.xml, ... slideN.xml
   - Registrar os novos slides em ppt/presentation.xml (sldIdLst + novos rIds)
   - Registrar os novos rIds em ppt/_rels/presentation.xml.rels
   - Adicionar ContentType para cada novo slide em [Content_Types].xml
3. Abrir o arquivo resultante com python-pptx e adicionar o conteúdo
   de cada slide com add_textbox, add_shape e add_connector.
4. Nunca usar pptxgenjs. Nunca recriar o background.
5. Salvar em /mnt/user-data/outputs/ com nome descritivo.
6. QA visual obrigatório: soffice.py → pdftoppm → inspecionar todos os slides → corrigir.
7. Gerar após o dashboard HTML.

----------------------------------------------
FONTES E CORES
----------------------------------------------

Fontes: Georgia (títulos e valores em destaque) / Calibri (corpo e labels)
Dimensões do slide: 13,333" × 7,5" (12192000 × 6858000 EMU)
Área útil: a partir de x=0,52" (após a barra preta lateral)

Paleta:
- Verde LR:        #0F6E56 (barras/accent) | #085041 (header/valor) | #E1F0EC (fundo card)
- Vinho LP:        #8B1A1A (barras/accent) | #7A1010 (header/valor) | #F5E6E6 (fundo card)
- Azul SN:         #1E5FA8 (barras/accent) | #1A3E6E (header/valor) | #E3EEF9 (fundo card)
- Âmbar economia:  #C8A84B (accent) | #F5EDD6 (fundo card) | #7A5500 (valor)
- Header tabela:   #1A2E40
- Linhas tabela:   #F0EEEA (alternado) / #F7F6F2
- Cinza labels:    #888780
- Preto títulos:   #0A0A0A

----------------------------------------------
ESTRUTURA — SLIDES
----------------------------------------------

Quando SN não se aplica (RBT12 > R$ 4.800.000): 5 slides
Quando SN se aplica (RBT12 ≤ R$ 4.800.000): 6 slides

SLIDE 1 — CAPA
- Esquerda: título "PLANEJAMENTO TRIBUTÁRIO" (Georgia bold, preto, 28pt)
  Subtítulo: "Análise Comparativa · [regimes comparados]" (Calibri, cinza, 12pt)
  Separador horizontal fino (cinza)
- Direita (separada por linha vertical fina):
  Regime atual (Calibri, cinza, 11pt)
  Receita anual + Margem (Georgia bold, preto, 24pt)
  Regime recomendado: "✓  [REGIME]" (Georgia bold, verde #0F6E56, 20pt)
  Economia estimada (Georgia bold, preto, 24pt) + p.p. (Calibri, cinza, 11pt)
- Notas: dados a substituir por cliente

SLIDE 2 — COMPARATIVO DE CARGA TRIBUTÁRIA
- Título (Georgia bold, 16pt) + subtítulo (Calibri, cinza, 11pt)
- 3 cards KPI com fundo pastel e borda lateral colorida:
  LR (#E1F0EC, borda #0F6E56) | LP (#F5E6E6, borda #8B1A1A) | Eco (#F5EDD6, borda #C8A84B)
- 2 gráficos de barras verticais lado a lado (construídos com retângulos python-pptx):
  Esquerdo: Carga total (R$) | Direito: Alíquota efetiva (%)
  Barras LR: #0F6E56 | Barras LP: #8B1A1A
- Notas: parecer técnico dos fatores da recomendação

SLIDE 3 — COMPARAÇÃO TRIBUTO A TRIBUTO
- Título (Georgia, 15pt)
- Barras horizontais duplas por tributo (retângulos python-pptx):
  LP: #8B1A1A acima | LR: #0F6E56 abaixo
  Rótulos de valor ao lado de cada barra | Labels dos tributos à esquerda em negrito
  Legenda na base
- Ordem (cima→baixo): CSLL, Adicional IRPJ, IRPJ, ISS, COFINS, PIS
- Notas: análise das diferenças por tributo

SLIDE 4 — DIFERENÇAS TRIBUTO A TRIBUTO
- Título (Georgia bold, 16pt) + legenda de símbolos (Calibri, cinza, 10pt)
- Tabela construída com retângulos e textboxes:
  Cabeçalho: #1A2E40 (geral) | #085041 (LR) | #8B1A1A (LP) | #1A2E40 (Δ) — texto branco
  Linhas alternadas: #F0EEEA / #F7F6F2
  Valores LR: #085041 | Valores LP: #8B1A1A
  Δ favorável LR: ▼ #0F6E56 | Δ desfavorável: ▲ #8B1A1A | neutro: — #888780
  Linha Total: fundo #1A2E40, LR #A8D5C5, LP #F0A0A0, Δ #5DCAA5
- Tributos: PIS, COFINS, ISS, IRPJ, Adic. IRPJ, CSLL + Total
- Notas: interpretação das diferenças e impacto líquido

SLIDE 5 — SIMPLES NACIONAL (somente quando RBT12 ≤ R$ 4.800.000)
- Fator R calculado vs. limite 28% (barra visual com retângulos)
- Anexo enquadrado e alíquota efetiva
- Composição do DAS + impostos sobre folha
- Comparativo SN × regime recomendado
- Notas: análise do SN e sensibilidade do Fator R

SLIDE 5 (sem SN) ou SLIDE 6 (com SN) — PARECER TÉCNICO
- Grid 2×2 com quatro blocos de análise
- Cada bloco: retângulo verde vertical (acento #0F6E56) + título (Georgia bold, 12pt) + texto (Calibri, 11pt)
- Blocos obrigatórios:
  1. Por que [regime recomendado] vence — base tributável vs. presunção
  2. Créditos de PIS/COFINS — impacto no resultado
  3. Tributo neutro entre os regimes
  4. Ponto de virada — margem ou faturamento que inverte a recomendação
- Notas: parecer expandido com referência aos números calculados
==================================================

*Modelo de Relatório v5.0 — inclui Simples Nacional*
