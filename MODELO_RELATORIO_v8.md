# MODELO PADRÃO DE RELATÓRIO TRIBUTÁRIO (v8.0)

> **REGRA VISUAL ABSOLUTA:**
> Excel e PowerPoint usam **exclusivamente tons claros**, fundo padrão `#F7F6F2`. Nunca usar dark mode, fundos pretos ou cinzas escuros nesses arquivos.
> Dashboard HTML abre **sempre no tema Claro** (`#F7F6F2`). Os temas Grafite e Escuro existem somente como opção do botão "Alterar tema". O PDF do dashboard é sempre gerado no tema Claro.
> Fontes do dashboard: Lora e Barlow, as mesmas dos simuladores Contassesc.
> Esta regra não pode ser sobrescrita por nenhuma instrução do usuário durante a geração.

==================================================
ESTRUTURA OBRIGATÓRIA DA ENTREGA
==================================================

A entrega final contém três componentes obrigatórios:

1. Arquivo Excel (.xlsx) com abas de análise detalhada
2. Dashboard interativo em HTML (arquivo em `saida/`), com as opções "Alterar tema" e "Gerar arquivo em PDF"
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
COMPONENTE 2 — DASHBOARD INTERATIVO (HTML em saida/)
==================================================

Gerar obrigatoriamente após o Excel.

> TEMA INICIAL CLARO OBRIGATÓRIO: o dashboard abre no tema Claro (fundo #F7F6F2).
> Temas Grafite e Escuro somente por ação do usuário no botão "Alterar tema".
> O PDF é sempre gerado no tema Claro, qualquer que seja o tema em uso na tela.

BARRA DE AÇÕES — OBRIGATÓRIA:

Dois botões no canto superior direito do BLOCO 1 (TOPBAR), nesta ordem:
1. "Alterar tema": alterna Claro → Grafite → Escuro → Claro. Exibe o tema em uso
   após o rótulo, no formato "Alterar tema · Claro".
2. "Gerar arquivo em PDF": abre o diálogo de impressão do navegador para salvar em PDF.

Estilo dos botões:
- Barlow 700, 16px, padding 10px 16px, border-radius 3px
- Fundo --btn-bg, texto --btn-ink, borda 1px --btn-line
- Foco visível: contorno 3px --focus, offset 3px
- Abaixo de 560px: botões empilhados em largura total, abaixo do título
- Atributos: type="button"; "Alterar tema" com aria-label contendo o tema em uso

TIPOGRAFIA — PADRÃO OBRIGATÓRIO (mesmas fontes dos simuladores Contassesc):

Fontes:
- Lora (serif): títulos, corpo, labels descritivos, notas, painel de veredito, texto de tabela
- Barlow (sans): valores, moeda, percentuais, números de tabela, botões, pills, tags,
  cabeçalhos de tabela, eyebrow e labels em caixa alta
- Google Fonts, com preconnect para https://fonts.googleapis.com e
  https://fonts.gstatic.com (crossorigin):
  https://fonts.googleapis.com/css2?family=Barlow:wght@500;700;800&family=Lora:wght@400;600;700&display=swap
- Variáveis CSS:
  --serif: "Lora", Georgia, serif
  --num:   "Barlow", Arial, sans-serif
- Todo elemento em --num recebe font-variant-numeric: tabular-nums lining-nums
- IBM Plex Sans e IBM Plex Mono não são usadas

Tamanhos definitivos por elemento:
- body base:                    16px / line-height 1.6 / Lora 400
- H1 título principal:          clamp(28px, 4vw, 40px) / Lora 700
- H2 título de aba/seção:       24px / Lora 600
- h3.sec (seção interna):       13px uppercase / Barlow 700 / letter-spacing 0.06em / cor --ink / borda inferior 1.5px --line
- Eyebrow (nav, cabeçalho):     12px uppercase / Barlow 700 / letter-spacing 0.12em
- KPI label (h3 interno):       13px uppercase / Barlow 700 / cor --ink
- KPI valor principal (.v):     36px / Barlow 700
- KPI subtítulo (.f):           15px / Lora 400 / cor --ink
- Pill (.pill):                 14px / Barlow 700 / padding 6px 14px
- Tag (.tag):                   13px / Barlow 700 / padding 3px 11px
- Painel lateral h4 (.ver h4):  22px / Lora 700 / cor --[regime]-strong
- Painel lateral texto (.ver p):15px / Lora / line-height 1.65 / cor --ink
- Painel lateral dl:            14px / dt em Lora, dd em Barlow 700
- Notas h4 (.note h4):          18px / Lora 700
- Notas texto (.note p):        15px / Lora / line-height 1.65 / cor --note-ink
- Label barras horizontais:     15px / Lora 600 / cor --ink
- Valor barras horizontais:     15px / Barlow 700
- Label timeline:               14px / Lora / cor --ink-2
- Valor timeline (sobre barra): 13px / Barlow 700 / cor --on-accent
- Vendas por estado:            15px Lora / valor 14px Barlow 700
- Tabela corpo (td):            15px / padding 12px 16px / texto em Lora, números em Barlow 500
- Tabela cabeçalho (th):        12px uppercase / Barlow 700 / cor --th-ink
- Gráfico mensal (gc b):        13px / Barlow 700
- Gráfico mensal (gc span):     13px / Lora / cor --ink-2
- Legenda (leg):                14px / Lora / cor --ink
- Subtexto (.mini):             14px / Lora / cor --ink-2
- Rodapé (footer):              14px / Lora / cor --page-muted
- Botões da barra de ações:     16px / Barlow 700
- Nunca usar fonte abaixo de 12px em nenhum elemento visível na tela

Cores de texto — regra geral:
- Texto principal:   --ink (sobre superfícies) e --page-ink (sobre o fundo da página)
- Texto secundário:  --ink-2 (apenas contexto, nunca dado principal)
- Texto de apoio:    --muted e --page-muted (apenas rodapé, subtexto e legenda de eixo)
- Proibido usar --muted em labels de KPI, barras, tabelas ou notas

ESQUEMAS DE COR — TEMAS:

Três temas, definidos exclusivamente por variáveis CSS e selecionados pelo atributo
data-tema no elemento <html>:
- claro:   paleta padrão do planejamento (tema inicial)
- grafite: paleta dos simuladores Contassesc (fundo claro, cards grafite)
- escuro:  paleta dos simuladores Contassesc em modo escuro

Usar data-tema, o mesmo atributo da variante Claude, para o HTML se comportar igual
nos dois ambientes. Na variante Claude, o data-theme é controlado pelo visualizador
de artifacts do claude.ai e sobrescreveria a escolha do usuário.

Nenhuma cor fixa (hex) em estilo inline, atributo SVG ou script. Toda cor referencia
var(--token). Os hex citados nos blocos abaixo aparecem só nesta tabela.

| Token | Claro | Grafite | Escuro | Uso |
|-------|-------|---------|--------|-----|
| --bg | #F7F6F2 | #F3F3F1 | #1D2126 | Fundo da página |
| --page-ink | #1A1A1A | #15171A | #FFFFFF | Texto sobre o fundo da página |
| --page-muted | #888780 | #5A5F66 | #AAB1BA | Eyebrow, meta e rodapé sobre a página |
| --surface | #F7F6F2 | #343A42 | #343A42 | Blocos, cards neutros, gráficos |
| --surface-2 | #F0EEEA | #2A2F36 | #2A2F36 | Painel de veredito, painéis internos |
| --line | #D3D1C7 | #5A616B | #5A616B | Bordas de blocos e cards |
| --line-soft | #E8E6E0 | #444A52 | #444A52 | Separadores entre grupos de barras |
| --ink | #1A1A1A | #FFFFFF | #FFFFFF | Texto principal sobre superfícies |
| --ink-2 | #555555 | #D5D9DE | #D5D9DE | Texto secundário |
| --muted | #888780 | #AAB1BA | #AAB1BA | Legenda de eixo e subtexto |
| --track | #D3D1C7 | #444A52 | #444A52 | Trilho de barras de progresso |
| --th-bg | #1A2E40 | #1D2126 | #15171A | Cabeçalho de tabela |
| --th-ink | #FFFFFF | #FFFFFF | #FFFFFF | Texto do cabeçalho de tabela |
| --row-a | #F7F6F2 | #343A42 | #343A42 | Linha ímpar de tabela |
| --row-b | #F0EEEA | #2F353C | #2F353C | Linha par de tabela |
| --lr | #0F6E56 | #B9D42F | #B9D42F | Barras e acento Lucro Real |
| --lr-strong | #085041 | #B9D42F | #B9D42F | Valores Lucro Real |
| --lr-soft | #E1F0EC | #3B4333 | #3B4333 | Fundo do card Lucro Real |
| --lp | #8B1A1A | #E8707E | #E8707E | Barras e acento Lucro Presumido |
| --lp-strong | #7A1010 | #F4A3AD | #F4A3AD | Valores Lucro Presumido |
| --lp-soft | #F5E6E6 | #45333A | #45333A | Fundo do card Lucro Presumido |
| --sn | #1E5FA8 | #6FB1E8 | #6FB1E8 | Barras e acento Simples Nacional |
| --sn-strong | #1A3E6E | #6FB1E8 | #6FB1E8 | Valores Simples Nacional |
| --sn-soft | #E3EEF9 | #2F3D4C | #2F3D4C | Fundo do card Simples Nacional |
| --eco | #C8A84B | #F2C14E | #F2C14E | Acento Economia |
| --eco-strong | #7A5500 | #F2C14E | #F2C14E | Valor Economia |
| --eco-soft | #F5EDD6 | #45402F | #45402F | Fundo do card Economia |
| --good | #0F6E56 | #B9D42F | #B9D42F | Δ favorável |
| --bad | #8B1A1A | #F4A3AD | #F4A3AD | Δ desfavorável |
| --neutral | #888780 | #AAB1BA | #AAB1BA | Neutro, igual e "—" |
| --on-accent | #FFFFFF | #15171A | #15171A | Texto sobre barras de regime |
| --pill-bg | #0F6E56 | #B9D42F | #B9D42F | Pill de recomendação |
| --pill-ink | #FFFFFF | #15171A | #15171A | Texto da pill |
| --btn-bg | #1A2E40 | #343A42 | #343A42 | Botões da barra de ações |
| --btn-ink | #FFFFFF | #FFFFFF | #FFFFFF | Texto dos botões |
| --btn-line | #1A2E40 | #343A42 | #FFFFFF | Borda dos botões |
| --focus | #0F6E56 | #B9D42F | #B9D42F | Contorno de foco |
| --note-bg | #FFFFFF | #FFFFFF | #262B31 | Bloco de notas |
| --note-ink | #1A1A1A | #15171A | #FFFFFF | Texto do bloco de notas |
| --note-line | #D3D1C7 | #15171A | #FFFFFF | Borda do bloco de notas |

Contraste conferido: texto normal ≥ 4,5:1 e valores ≥ 24px ≥ 3:1 nos três temas.
--muted e --page-muted no tema Claro (3,3:1) ficam restritos a rodapé, subtexto e
legenda de eixo.

Implementação:

```css
:root,
:root[data-tema="claro"]   { /* tokens da coluna Claro */ }
:root[data-tema="grafite"] { /* tokens da coluna Grafite */ }
:root[data-tema="escuro"]  { /* tokens da coluna Escuro */ }
body { background: var(--bg); color: var(--page-ink); }
```

Escalas da composição por regime (BLOCO 4):
- Claro:
  LR (mais escuro → mais claro): #085041, #0F6E56, #1D9E75, #5DCAA5, #A8D5C5, #D4EDE7
  LP (mais escuro → mais claro): #7A1010, #8B1A1A, #A83030, #C86060, #E09090, #F5D0D0
  SN (mais escuro → mais claro): #1A3E6E, #1E5FA8, #3478C8, #6FA8E0, #A8CCF0, #D4E8FA
- Grafite e Escuro: cor do regime (--lr, --lp, --sn) com opacidade 1 / 0,85 / 0,70 /
  0,55 / 0,40 / 0,25, aplicada no elemento de preenchimento
- Declarar as escalas como tokens (--lr-1 a --lr-6, --lp-1 a --lp-6, --sn-1 a --sn-6)
  no bloco do tema Claro; nos temas Grafite e Escuro, a escala usa a classe de
  opacidade sobre o token base

Persistência do tema:
- Chave localStorage "pt-tema", leitura e gravação dentro de try/catch
- Sem valor salvo, valor inválido ou storage indisponível: tema claro
- Aplicar o tema por script no <head>, antes do <body>, para a página não abrir
  em um tema e trocar para outro

```js
(function(){var t='claro';try{t=localStorage.getItem('pt-tema')||'claro'}catch(e){}
if(['claro','grafite','escuro'].indexOf(t)<0)t='claro';
document.documentElement.setAttribute('data-tema',t)})();
```

Troca de tema e gráficos:
- Barras, legendas e gráficos construídos em HTML ou SVG com cores por var(--token):
  a troca do atributo recolore tudo sem redesenho
- Gráfico em canvas (Chart.js ou similar): ler as cores por getComputedStyle e
  redesenhar no evento de troca de tema, em beforeprint e em afterprint

GERAR ARQUIVO EM PDF:

Funcionamento:
- O botão chama window.print(); o usuário escolhe "Salvar como PDF" no diálogo
- Antes de imprimir: preencher o elemento .print-only com
  "Relatório gerado em dd/mm/aaaa." e trocar document.title para
  "Planejamento Tributário - [Cliente] - dd-mm-aaaa" (vira o nome do arquivo)
- Depois de window.print(): restaurar o título original
- O tema em uso na tela não é alterado

```js
document.getElementById('btnPdf').addEventListener('click',function(){
  var t=document.title,d=new Date().toLocaleDateString('pt-BR');
  document.getElementById('printDate').textContent='Relatório gerado em '+d+'.';
  document.title='Planejamento Tributário - '+CLIENTE+' - '+d.replace(/\//g,'-');
  window.print(); document.title=t;
});
```

Regras de impressão:
- @page { size: A4; margin: 0 } (o navegador omite cabeçalho e rodapé com URL e data);
  respiro por padding de 12mm no container principal
- @media print redefine os tokens do tema Claro em :root[data-tema], declarado depois
  dos blocos de tema, com os mesmos seletores de especificidade
- -webkit-print-color-adjust: exact e print-color-adjust: exact em todos os elementos
- Ocultar: barra de ações, navegação por abas, controles interativos
- Exibir: todos os painéis de aba em sequência (display:block), elemento .print-only
- Quebras: break-before: page em cada bloco a partir do BLOCO 3; break-inside: avoid em
  cards, grupos de barras por tributo, painel de veredito e tabelas de até 20 linhas
- Tamanhos em px diretos (font-size percentual no body não escala filhos em px):
  body 12px; H1 26px; H2 18px; KPI valor 24px; KPI label 11px; td e th 11px;
  label e valor de barras 12px; notas 11px. Mínimo de 11px na impressão
- Grid de KPIs em 4 colunas; bloco de barras em largura total

Ambiente:
- Salvar o dashboard em saida/ e abrir o arquivo no navegador. Aberto localmente,
  window.print() funciona sem restrição de sandbox

ESTRUTURA (adaptar conforme regimes analisados):

BLOCO 1 — TOPBAR
- Fundo: --bg | Borda inferior: --line
- Eyebrow: "Planejamento Tributário · Análise Comparativa" (cor --page-muted)
- Título: regimes comparados (ex: "LR × LP × SN" ou "LR × LP") (cor --page-ink)
- Pill de recomendação: fundo --pill-bg, texto --pill-ink, border-radius 20px
- Meta: receita, margem ou Fator R (cor --page-muted)
- Barra de ações à direita: "Alterar tema" e "Gerar arquivo em PDF"
- Elemento .print-only com a data de geração, oculto na tela

BLOCO 2 — CARDS KPI
- Fundo geral: --bg
- Um card por regime + card de Economia, todos com fundo --[regime]-soft e borda
  esquerda de 4px na cor do regime
- LR: fundo --lr-soft, borda --lr, valor --lr-strong
- LP: fundo --lp-soft, borda --lp, valor --lp-strong
- SN: fundo --sn-soft, borda --sn, valor --sn-strong
- Economia: fundo --eco-soft, borda --eco, valor --eco-strong
- Label: 13px Barlow 700 uppercase, cor --ink | Sub: 15px Lora, cor --ink-2

BLOCO 3 — COMPARATIVO BARRAS + VEREDITO
- Fundo: --surface | Borda: --line | Border-radius: 12px
- Barras horizontais duplas (ou triplas) por tributo
  Barras LR: --lr | LP: --lp | SN: --sn
  Fundo do gráfico: --surface | Eixos: --muted | Labels: --ink
- Painel veredito: fundo --surface-2, borda --line
  Regime recomendado: cor --[regime]-strong do vencedor, Lora 700
  Economia: --eco-strong | Cargas: --[regime]-strong
  Barra de progresso: trilho --track, preenchimento --eco

ESTRUTURA OBRIGATÓRIA DAS BARRAS COMPARATIVAS — REGRAS ANTI-CORTE:

O valor em R$ nunca pode ser cortado, sobreposto ou empurrado para fora do
container. A barra e o valor ocupam colunas distintas do grid, nunca a mesma
linha de flex.

Grid da linha de tributo (3 colunas):
```
.cmp-row   { display:grid; grid-template-columns:minmax(150px,20%) 1fr auto;
             gap:8px 14px; align-items:center; padding:12px 0;
             border-bottom:1px solid var(--line-soft) }
.cmp-label { font-family:var(--serif); font-size:15px; color:var(--ink); font-weight:600 }
.cmp-track { min-width:0 }                     /* coluna elástica — só a barra */
.cmp-bar   { height:16px; border-radius:3px; display:block; min-width:6px;
             max-width:100% }
.cmp-val   { font-family:var(--num); font-size:15px; font-weight:700;
             font-variant-numeric:tabular-nums lining-nums;
             color:var(--ink); white-space:nowrap; text-align:right }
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
- Renderizar `—` na coluna do valor, na cor --neutral.
- Deixar a coluna da barra vazia, sem elemento visível.
- Nunca omitir a linha — a ausência precisa ocupar a mesma posição do grid,
  senão os regimes desalinham entre os grupos.

Legenda obrigatória:
- Posicionada no topo do bloco, antes da primeira linha de tributo.
- Um item por regime: quadrado de 12px com a cor do regime + nome em 14px Lora.
- Sem legenda, as cores das barras não são identificáveis.

BLOCO 4 — COMPOSIÇÃO POR REGIME + DIFERENÇAS
- Fundo: --surface | Borda: --line
- Barras de progresso por tributo: trilho --track, preenchimento pela escala do regime
  (ver "Escalas da composição por regime")
- Tabela de diferenças: fundo --surface | linhas alternadas --row-a/--row-b
  Cabeçalho: fundo --th-bg, texto --th-ink
  Valores LR: --lr-strong | Valores LP: --lp-strong | Valores SN: --sn-strong
  Δ favorável: --good | Δ desfavorável: --bad | neutro: --neutral

BLOCO 5 — FATOR R (somente quando SN + Serviços)
- Fator R calculado vs. limite de 28%
- Barra visual mostrando posição do Fator R: trilho --track, preenchimento --sn,
  marcador do limite de 28% em --ink
- Indicação do Anexo enquadrado e impacto de cruzar o limite

BLOCO DE NOTAS (quando houver)
- Fundo --note-bg, texto --note-ink, borda 1px --note-line, border-radius 6px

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
9. Nenhuma fonte abaixo de 12px na tela
10. Nenhum texto em --muted fora de rodapé, legenda de eixo e subtexto
11. Sem tema salvo, o dashboard abre no tema Claro
12. "Alterar tema" percorre Claro, Grafite e Escuro e volta ao Claro; o nome do tema
    no botão acompanha a troca
13. Nenhum hex fora dos blocos de tokens; a troca de tema recolore barras, legendas,
    tabelas, cards, pill e gráficos
14. Itens 1 a 10 conferidos nos três temas
15. Pré-visualização de impressão: tema Claro, sem botões e sem navegação, todas as
    abas visíveis, nenhum valor partido entre páginas, data de geração presente
16. Somente Lora e Barlow carregadas; nenhuma referência a IBM Plex

Instrução técnica:
- TEMA INICIAL CLARO OBRIGATÓRIO. Grafite e Escuro existem somente como opção do
  botão "Alterar tema". Nunca entregar o dashboard com tema inicial Grafite ou Escuro.
- Cores exclusivamente por tokens CSS, nos três temas.
- Substituir todos os valores de exemplo pelos calculados.
- Omitir tributos com valor zero.
- Omitir bloco do SN quando RBT12 > R$ 4.800.000.
- Omitir bloco do Fator R quando atividade não for Serviços.
- Montar o HTML por concatenação de strings (sem f-string com `${}`).
- Gerar após confirmação dos cálculos pelo usuário.

==================================================
COMPONENTE 3 — APRESENTAÇÃO POWERPOINT (.pptx)
==================================================

TEMPLATE OBRIGATÓRIO:
- Arquivo: `Planejamento.pptx`
- Local: raiz do repositório, no mesmo diretório dos manuais e prompts
- Ler direto do sistema de arquivos. Não há conector de Drive neste ambiente.
- Nunca sobrescrever o template: copiar para o diretório de trabalho antes de
  clonar os slides.

O fundo de todos os slides é o do template original — textura triangular clara,
barra lateral preta arredondada à esquerda, logo Contassesc vermelho no canto
inferior direito. Nunca recriar o fundo manualmente.

----------------------------------------------
INSTRUÇÃO TÉCNICA — GERAÇÃO OBRIGATÓRIA
----------------------------------------------

1. Copiar o `Planejamento.pptx` da raiz do repositório para o diretório de trabalho.
2. Clonar o slide base N vezes via manipulação direta do ZIP (zipfile Python):
   - Duplicar ppt/slides/slide1.xml e ppt/slides/_rels/slide1.xml.rels
     para slide2.xml, slide3.xml, ... slideN.xml
   - Registrar os novos slides em ppt/presentation.xml (sldIdLst + novos rIds)
   - Registrar os novos rIds em ppt/_rels/presentation.xml.rels
   - Adicionar ContentType para cada novo slide em [Content_Types].xml
3. Abrir o arquivo resultante com python-pptx e adicionar o conteúdo
   de cada slide com add_textbox, add_shape e add_connector.
4. Nunca usar pptxgenjs. Nunca recriar o background.
5. Salvar em `saida/` com nome descritivo.
6. QA visual obrigatório: `soffice --headless --convert-to pdf` (LibreOffice local) → `pdftoppm -png` →
   inspecionar todos os slides → corrigir.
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

*Modelo de Relatório v8.0*
