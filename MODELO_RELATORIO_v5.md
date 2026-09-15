# MODELO PADRÃO DE RELATÓRIO TRIBUTÁRIO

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
- Composição tributária por regime (donut ou barras de progresso)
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
Padrão visual dark premium.

PADRÃO DE CORES:
- Lucro Real:         verde  #1D9E75 / #5DCAA5 / #085041
- Lucro Presumido:    laranja #D85A30 / #F0997B / #4A1B0C
- Simples Nacional:   azul   #2563EB / #60A5FA / #1E3A8A
- Economia / Âmbar:   #EF9F27 / #FAC775
- Neutro:             rgba(255,255,255,0.3)

ESTRUTURA (adaptar conforme regimes analisados):

BLOCO 1 — TOPBAR
- Eyebrow: "Planejamento Tributário · Análise Comparativa"
- Título: regimes comparados (ex: "LR × LP × SN" ou "LR × LP")
- Pill de recomendação + meta (receita, margem ou Fator R)

BLOCO 2 — CARDS KPI
- Um card por regime analisado + card de Economia
- Card azul para Simples Nacional quando presente

BLOCO 3 — COMPARATIVO BARRAS + VEREDITO
- Barras horizontais duplas (ou triplas) por tributo
- Painel veredito com regime, economia, cargas e barra de progresso

BLOCO 4 — COMPOSIÇÃO POR REGIME + DIFERENÇAS
- Barras de progresso por tributo para cada regime
- Tabela de diferenças tributo a tributo entre os regimes

BLOCO 5 — FATOR R (somente quando SN + Serviços)
- Fator R calculado vs. limite de 28%
- Barra visual mostrando posição do Fator R
- Indicação do Anexo enquadrado e impacto de cruzar o limite

Instrução técnica:
- Substituir todos os valores de exemplo pelos calculados.
- Omitir tributos com valor zero.
- Omitir bloco do SN quando RBT12 > R$ 4.800.000.
- Omitir bloco do Fator R quando atividade não for Serviços.
- Gerar após confirmação dos cálculos pelo usuário.

==================================================
COMPONENTE 3 — APRESENTAÇÃO POWERPOINT (.pptx)
==================================================

Slides prontos para colar no template existente do cliente.

REGRAS GERAIS:
- Fundo: off-white #F7F6F2 com textura geométrica
- Barra lateral esquerda preta (0,32" × altura total)
- Logo diamante vermelho canto inferior direito
- Sem caixas de texto soltas
- Fontes: Georgia (títulos/valores) / Calibri (corpo/labels)
- Layout: LAYOUT_16x9 (10" × 5,625")

ESTRUTURA — SLIDES:

Quando SN não se aplica: 5 slides (igual à versão anterior)
Quando SN se aplica: 6 slides

SLIDE 1 — CAPA
- Painel esquerdo branco: título "PLANEJAMENTO TRIBUTÁRIO"
- Painel direito preto: regime atual, receita, margem/Fator R,
  regime recomendado (✓ verde), economia estimada
- Notas: dados a substituir

SLIDE 2 — COMPARATIVO DE CARGA TRIBUTÁRIA
- Cards KPI: um por regime + Economia
  Fundo pastel por regime + borda lateral colorida
  LR: fundo #E1F0EC, borda #0F6E56 | LP: fundo #F5E6E6, borda #8B1A1A | Eco: fundo #F5EDD6, borda #C8A84B
- Dois gráficos de barras verticais lado a lado (fundo off-white):
  Esquerdo: Carga total (R$) | Direito: Alíquota efetiva (%)
  Barras: LR verde #0F6E56 | LP vinho #8B1A1A
- Notas: parecer técnico dos fatores da recomendação

SLIDE 3 — COMPOSIÇÃO DA CARGA POR REGIME
- Donuts lado a lado (um por regime) com legendas
- Escala de cores por regime: verde (LR), laranja (LP), azul (SN)
- Notas: análise de composição

SLIDE 4 — DIFERENÇAS TRIBUTO A TRIBUTO
- Tabela executiva com colunas por regime + coluna Δ
- Cabeçalhos coloridos por regime
- Deltas: ▲ desfavorável ao LR / ▼ favorável ao LR / — neutro
- Linha Total destacada
- Notas: interpretação das diferenças

SLIDE 5 — SIMPLES NACIONAL (somente quando aplicável)
- Fator R calculado vs. limite 28% (barra visual)
- Anexo enquadrado e alíquota efetiva
- Composição do DAS + impostos sobre folha
- Comparativo SN × regime recomendado
- Notas: análise do SN e sensibilidade do Fator R

SLIDE 5 (sem SN) ou SLIDE 6 (com SN) — PARECER TÉCNICO
- Grid 2×2 com quatro blocos de análise
- Cada bloco: linha de acento verde + título + texto
- Blocos: motivo da recomendação, créditos PIS/COFINS,
  tributo neutro, ponto de virada
- Notas: parecer expandido com bases legais

CORES DO PPT — TEMA CLARO:
- Verde LR:        #0F6E56 (barras/accent) | #085041 (header coluna) | #E1F0EC (fundo card)
- Vinho LP:        #8B1A1A (barras/accent) | #7A1010 (header coluna) | #F5E6E6 (fundo card)
- Azul SN:         #1E5FA8 (barras/accent) | #1A3E6E (header coluna) | #E3EEF9 (fundo card)
- Âmbar economia:  #C8A84B (accent) | #F5EDD6 (fundo card) | #7A5500 (valor)
- Fundo geral:     #F7F6F2 (off-white)
- Header tabela:   #1A2E40 (azul escuro)
- Linhas tabela:   #F0EEEA (alternado) / #F7F6F2
- Cinza labels:    #888780
- Separadores:     #D3D1C7

INSTRUÇÃO TÉCNICA:
- Usar pptxgenjs (Node.js).
- Salvar em /mnt/user-data/outputs/ com nome descritivo.
- Incluir slide do SN apenas quando RBT12 ≤ R$ 4.800.000.
- Preencher notas com parecer técnico analítico, não genérico.
- Executar QA visual: soffice.py → pdftoppm → inspecionar → corrigir.
- Gerar após o dashboard HTML.

==================================================

*Modelo de Relatório v5.0 — inclui Simples Nacional*
