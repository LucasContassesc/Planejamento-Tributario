# MODELO PADRÃO DE RELATÓRIO TRIBUTÁRIO (v11.1)

> **REGRA VISUAL ABSOLUTA:**
> O dashboard HTML abre **sempre no tema Claro** (`#F5F6F8`). O tema Escuro existe somente como opção do botão de tema. O PDF do dashboard é sempre gerado no tema Claro.
> Fonte do dashboard: Barlow. Padrão visual v10 (seção "DASHBOARD — PADRÃO VISUAL E TÉCNICO").
> Esta regra não pode ser sobrescrita por nenhuma instrução do usuário durante a geração.

==================================================
ESTRUTURA OBRIGATÓRIA DA ENTREGA
==================================================

A entrega final é um único arquivo HTML autocontido em `Entregaveis/`: dashboard
interativo com abas, memória de cálculo editável, botão de tema e botão
"Gerar PDF".

Não gerar Excel (.xlsx) nem PowerPoint (.pptx).
Nunca consolidar todas as informações em uma única aba.

ABAS OBRIGATÓRIAS DO DASHBOARD:

Quando SN não se aplica (RBT12 > R$ 4.800.000):
  1. Painel
  2. Resumo Executivo
  3. Lucro Real
  4. Lucro Presumido
  5. Comparativo
  6. Projeção 2027–2033
  7. Memória de Cálculo

Quando SN se aplica (RBT12 ≤ R$ 4.800.000):
  1. Painel
  2. Resumo Executivo
  3. Lucro Real
  4. Lucro Presumido
  5. Simples Nacional (inclui o Simples Híbrido)
  6. Comparativo
  7. Projeção 2027–2033
  8. Memória de Cálculo

Ano-base de todas as abas, exceto a Projeção: 2027 (reforma tributária, CBS e
IBS no lugar de PIS e COFINS). O BLOCO 1 exibe "Ano-base 2027 · CBS x% · IBS y%".

Navegação por abas no topo, abaixo do BLOCO 1 (TOPBAR): botões com role="tab",
aria-selected e aria-controls; painéis com role="tabpanel". Aba inicial: Painel.

Todo valor exibido em qualquer aba vem da função de cálculo do próprio HTML
aplicada aos dados salvos (ver "INTERATIVIDADE E MEMÓRIA DE CÁLCULO"). Nenhum
resultado numérico fica escrito de forma fixa no HTML.

----------------------------------------------
1. ABA: PAINEL
----------------------------------------------

Contém os BLOCOS 1 a 5 e o bloco de notas, conforme a seção "ESTRUTURA DO
PAINEL", nesta ordem:
- BLOCO 2: veredito com regime recomendado, justificativa numérica, régua de
  carga efetiva e economia (R$, % e p.p.)
- BLOCO 3: cards de regime com total, carga e Δ contra o vencedor
- BLOCO 4: composição da carga em barras empilhadas + tabela de diferenças
- BLOCO 5: Fator R (quando aplicável) + pontos de atenção

O Painel não repete detalhamento por tributo além do BLOCO 4. Premissas, Regra
2026 e memória de cálculo ficam nas abas próprias.

----------------------------------------------
2. ABA: RESUMO EXECUTIVO
----------------------------------------------

Painel com:
- Faturamento Total e RBT12
- Atividade Predominante
- Regime Atual
- Total Lucro Real + Carga Efetiva
- Total Lucro Presumido + Carga Efetiva
- Total Simples Nacional + Carga Efetiva (quando aplicável)
- Total Simples Híbrido + Carga Efetiva (quando aplicável)
- Alíquotas de CBS e IBS do ano-base e regime recomendado em 2033 (da Projeção)
- Regime Recomendado
- Economia Estimada (R$ e %)

Bloco de conclusão destacado:
- Regime recomendado
- Economia estimada vs. regime atual
- Redução percentual da carga
- Comparação objetiva entre todos os regimes analisados


----------------------------------------------
3. ABA: LUCRO REAL
----------------------------------------------

SAÍDAS:
- Receita por tipo | Valor | cClassTrib e redução | Base CBS/IBS | CBS Débito | IBS Débito | ICMS Débito | IPI Débito | ISS

ENTRADAS — CUSTOS:
- Entrada por tipo | Valor | Fornecedor (regular ou Simples) | Crédito CBS | Crédito IBS | Crédito ICMS | Crédito IPI

ENTRADAS — DESPESAS:
- Despesa por tipo | Valor | Fornecedor | Crédito CBS | Crédito IBS

APURAÇÃO:
- CBS Débito / Créditos CBS / CBS Líquida
- IBS Débito / Créditos IBS / IBS Líquido
- Saldo credor de CBS/IBS (quando houver), fora do total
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
- CBS Líquida / IBS Líquido (regime regular, mesmos do Lucro Real)
- ICMS Líquido / IPI Líquido / ISS (mesmos do Lucro Real)
- Nota: "Em 2027 o Lucro Presumido apura CBS e IBS no regime não cumulativo."


BASE E IRPJ por tipo de receita:
- Vendas × 8% | Serviços × 32% | Financeira × 100%
- Devoluções deduzidas com presunção correspondente
- Excedente Vendas Regra 2026 × 8,8% (2026) / 9,6% (a partir de 2027)
- Excedente Serviços Regra 2026 × 35,2% (2026) / 38,4% (a partir de 2027)
- Adicional IRPJ | Retenções | Antecipações
- IRPJ Total Líquido

BASE E CSLL por tipo de receita:
- Vendas × 12% | Serviços × 32% | Financeira × 100%
- Devoluções deduzidas
- Excedente Vendas Regra 2026 × 13,2% (2026) / 14,4% (a partir de 2027)
- Excedente Serviços Regra 2026 × 35,2% (2026) / 38,4% (a partir de 2027)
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
- Partilha da faixa (tabela 2027 do Reforma_LC214_Anexos_Simples_Nacional)
- pCBSSN e pIBSSN = Alíquota Efetiva × % CBS e % IBS da faixa
- Crédito que o cliente do regime regular toma: Faturamento × (pCBSSN + pIBSSN)

SIMPLES HÍBRIDO:
- DAS Híbrido = Faturamento × Alíquota Efetiva × (1 − % CBS − % IBS)
- CBS e IBS pelo regime regular: débitos, créditos e saldo (mesmo quadro do Lucro Real)
- Total Híbrido e carga efetiva
- Comparação Simples × Híbrido: diferença de custo para a empresa e diferença de
  crédito para o cliente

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
- Total Simples Híbrido e Carga Efetiva (%)

----------------------------------------------
6 (ou 5). ABA: COMPARATIVO
----------------------------------------------

Tabela executiva com todos os regimes analisados:

| Tributo | Lucro Real | Lucro Presumido | Simples Nacional* | Simples Híbrido* |
|---------|-----------|----------------|-----------------|-----------------|
| CBS | R$ | R$ | — | R$ |
| IBS | R$ | R$ | — | R$ |
| ICMS Líquido | R$ | R$ | — | — |
| IPI Líquido | R$ | R$ | — | — |
| ISS | R$ | R$ | — | — |
| IRPJ | R$ | R$ | — | — |
| Adicional IRPJ | R$ | R$ | — | — |
| CSLL | R$ | R$ | — | — |
| DAS | — | — | R$ | R$ |
| INSS Pró-labore | R$ | R$ | R$ | R$ |
| IRRF Pró-labore | R$ | R$ | R$ | R$ |
| Encargos | R$ | R$ | R$* | R$* |
| CPRB | R$ | R$ | — | — |
| **Total** | **R$** | **R$** | **R$** | **R$** |
| **Carga Efetiva** | **%** | **%** | **%** | **%** |
| Crédito de CBS/IBS ao cliente | R$ | R$ | R$ | R$ |

*Colunas SN e Híbrido omitidas quando RBT12 > R$ 4.800.000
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

SIMPLES × SIMPLES HÍBRIDO (quando SN for analisado):
- Diferença de custo, diferença de crédito ao cliente e proporção de compras
  sobre a receita em que o Híbrido passa a ser vantajoso

REFORMA TRIBUTÁRIA:
- Alíquotas de CBS e IBS usadas e fonte
- Recomendação na Projeção 2027–2033 e ano de inversão, quando houver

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
7 (ou 6). ABA: PROJEÇÃO 2027–2033
----------------------------------------------

Recalcula cada regime em cada ano com os parâmetros da PARTE VI do
`MANUAL_CALCULO.md` e os dados salvos.

- Tabela: Ano | CBS | IBS | % ICMS/ISS | Total por regime | Regime vencedor
- Linhas de 2029 em diante com a tag "estimativa"
- Gráfico de linhas: total por regime ao longo dos anos, vencedor de cada ano
  destacado em --good
- Campos da Memória de Cálculo "Alíquota de referência da CBS" e "Alíquota de
  referência do IBS" alteram a Projeção no recálculo
- Nota: fonte dos parâmetros (TCU 28/10/2026; CGIBS, Resolução 14/2026) e aviso
  de que a soma estimada supera o teto de 26,5% (art. 475, § 11)

----------------------------------------------
8 (ou 7). ABA: MEMÓRIA DE CÁLCULO
----------------------------------------------

Aba de edição dos dados e de demonstração de cada cálculo, com o mesmo efeito de
alterar uma célula de entrada no Excel: o valor alterado recalcula todas as
linhas que dependem dele.

GRUPOS DE CAMPOS (um bloco por grupo, nesta ordem):
1. Período: período, número de períodos, regime atual
2. Receitas: valor por tipo (vendas, serviços, financeira), devoluções, RBT12
3. Tributos sobre a receita: alíquotas de ICMS, IPI e ISS por tipo de receita;
   cClassTrib e redução de CBS/IBS por tipo de receita; alíquotas de CBS e IBS do
   ano-base; alíquotas de referência da CBS e do IBS da Projeção
4. Entradas e créditos: custos e despesas por tipo, fornecedor (regime regular
   ou Simples, com pCBSSN e pIBSSN), créditos de CBS/IBS, ICMS e IPI
5. Lucro Real: método (resultado contábil ou margem) e margem informada
6. Folha: folha de empregados, pró-labore por sócio, número de sócios, CPRB
7. Simples Nacional: anexo, folha dos 12 meses para o Fator R, variantes
   (ST, monofásico, exportação) — grupo exibido somente quando SN se aplica
8. Retenções e antecipações de IRPJ e CSLL

Campos editáveis: somente dados do cliente (valores, alíquotas informadas,
margem, folha, sócios, retenções).
Campos somente leitura: parâmetros legais do `MANUAL_CALCULO.md` (alíquotas
de IRPJ, adicional, CSLL, presunções, limite e majoração da Regra 2026,
tabelas e partilha do Simples por ano, percentuais de ICMS/ISS e IBS da
transição, 28,8% de encargos, tabela do IRRF). Alíquotas de CBS e IBS são
editáveis: padrão do manual, alteradas quando o Senado ou o usuário fixar outra. Exibidos com a
tag "parâmetro legal".

Cada campo editável:
- <label> visível + <input type="text" inputmode="decimal">, valor no formato
  pt-BR (1.234,56); percentuais exibidos com "%"
- Estilo conforme "CAMPOS E BARRA DE EDIÇÃO"
- Campo alterado em relação ao último salvamento: borda 2px --warn e tag "alterado"
- Valor original (do arquivo gerado) exibido abaixo do campo quando diferente:
  "Original: R$ 1.234,56", 13px, --ink-2
- Validação ao sair do campo: número válido, ≥ 0; percentuais entre 0 e 100.
  Valor inválido: borda --bad, mensagem abaixo do campo, botão "Salvar
  alterações" desabilitado até a correção

Linhas de cálculo:
- Abaixo de cada grupo, tabela "Memória" com: descrição | fórmula com os valores
  (ex.: "R$ 500.000,00 × 8% × 15%") | resultado
- Cobertura: todas as etapas do `MANUAL_CALCULO.md` usadas no caso — débitos,
  créditos e saldos de CBS, IBS, ICMS, IPI e ISS; DAS do Simples Híbrido;
  projeção por ano; bases, IRPJ, adicional e
  CSLL de LR e LP; Regra 2026; Fator R, faixa, alíquota efetiva e DAS; encargos,
  CPRB, INSS e IRRF sobre pró-labore; totais e carga efetiva por regime
- Recalculadas a cada digitação (evento input) a partir do rascunho, como no Excel
- Resultado que mudou em relação ao último salvamento: tag "alterado" e valor
  anterior em --ink-2

Barra de edição (fixa no rodapé da aba, position: sticky):
- Contador: "N alterações não salvas"
- "Salvar alterações": desabilitado sem alteração ou com campo inválido
- "Descartar alterações": volta o rascunho aos dados salvos
- "Restaurar dados originais": volta aos dados do arquivo gerado (exige o mesmo
  fluxo de confirmação do salvamento)
- Estilo dos botões igual ao da barra de ações

==================================================
INTERATIVIDADE E MEMÓRIA DE CÁLCULO
==================================================

ESTADOS DOS DADOS:
- Originais: dados de entrada usados no planejamento, embutidos no HTML em
  <script type="application/json" id="dados-originais">. Nunca alterados.
- Salvos: últimos dados confirmados pelo usuário. Sem salvamento, iguais aos
  originais.
- Rascunho: edição em curso na aba Memória de Cálculo.

Regras:
- Todas as abas, exceto a Memória de Cálculo, exibem somente os dados salvos.
- O rascunho altera apenas as linhas da Memória de Cálculo até ser salvo.
- Função única calcular(dados) em JavaScript, implementando as fórmulas do
  `MANUAL_CALCULO.md` (e dos manuais complementares acionados). Ela retorna
  todos os resultados; uma função render(resultado) monta todas as abas.
  O mesmo calcular() alimenta a Memória de Cálculo e o restante do dashboard.
- Arredondamento: 2 casas por tributo, igual ao cálculo de referência.
- Alteração que muda o RBT12 frente a R$ 4.800.000, a atividade ou o Fator R
  frente a 28%: o render inclui ou omite aba, colunas, cards e blocos do SN e do
  Fator R, e recalcula o anexo.

FLUXO DE SALVAMENTO:
1. "Salvar alterações" abre um <dialog> modal de confirmação:
   - Título: "Confirmar alterações"
   - Lista: campo | valor salvo → valor novo
   - Botões: "Confirmar" e "Cancelar" (Esc = Cancelar)
2. "Confirmar": grava os dados salvos, executa calcular() e render() em todas
   as abas.
3. Após o render, <dialog> modal "Dados atualizados":
   - Data e hora do salvamento
   - Total e carga efetiva de cada regime, regime recomendado e economia,
     com o valor anterior ao lado
   - Alerta destacado (--bad) quando o regime recomendado mudou
   - Botão "OK"
4. Falha na gravação (storage indisponível ou cheio): <dialog> com o erro; o
   rascunho permanece na tela, sem perda de dados.

Diálogos: elemento <dialog> nativo com showModal(), foco inicial no botão
principal, fundo --surface, borda --line, texto --ink. Nunca usar alert(),
confirm() ou prompt().

PERSISTÊNCIA:
- localStorage, chave "pt-dados-" + ID_RELATORIO, leitura e gravação em try/catch
- ID_RELATORIO: identificador único gravado no HTML na geração
  (cliente sem acentos e espaços + data e hora, ex.: "acme-20261110-1430").
  Arquivos abertos por file:// compartilham o mesmo localStorage no Chrome; sem o
  ID, um relatório leria os dados de outro.
- Conteúdo gravado: { id, salvoEm, dados }. Registro ausente, inválido ou com
  outro id: usar os originais.
- Aviso beforeunload quando houver rascunho não salvo.

INDICADOR DE ESTADO (BLOCO 1, abaixo da meta):
- Sem alteração: "Dados originais do planejamento"
- Com alteração salva: "Dados alterados em dd/mm/aaaa hh:mm · N campos" em
  --warn, 14px 500

PARECER E CONCLUSÃO TEXTUAL:
- Os textos de conclusão (recomendação, fatores, pontos de atenção,
  oportunidades, riscos) são redigidos com base nos dados originais.
- Regime recomendado, economia, cargas e Fator R citados nos textos são
  preenchidos por calcular() a partir dos dados salvos.
- Com dados salvos diferentes dos originais: bloco de notas no topo das abas
  Resumo Executivo e Comparativo com "Parecer redigido com os dados originais.
  Valores atualizados com as alterações salvas em dd/mm/aaaa hh:mm." Quando o
  regime recomendado mudou: incluir "O regime recomendado passou de [A] para [B]."

PDF COM BASE NOS DADOS SALVOS:
- O PDF reflete sempre os últimos dados salvos.
- Rascunho pendente ao clicar em "Gerar PDF": <dialog> com
  "Há alterações não salvas. O PDF usa os últimos dados salvos." e botões
  "Gerar com dados salvos" e "Cancelar".
- Na impressão, a Memória de Cálculo sai em modo leitura com os dados salvos:
  inputs ocultos, valores impressos como texto (elemento .print-only ao lado de
  cada input, preenchido no render).
- Com dados salvos diferentes dos originais: o PDF inclui, ao final da Memória de
  Cálculo, a tabela "Alterações em relação aos dados originais" (campo | original
  | salvo) e a linha "Dados alterados em dd/mm/aaaa hh:mm" junto da data de
  geração.

==================================================
DASHBOARD — PADRÃO VISUAL E TÉCNICO (HTML em Entregaveis/)
==================================================

> TEMA INICIAL CLARO OBRIGATÓRIO: o dashboard abre no tema Claro (fundo #F5F6F8).
> Tema Escuro somente por ação do usuário no botão de tema.
> O PDF é sempre gerado no tema Claro, qualquer que seja o tema em uso na tela.

Referência visual aprovada: canvas "Dashboard Planejamento Tributário · Proposta v8"
no claude.ai (https://claude.ai/artifact/GiZzvwZ4oBnHxk2b4AwGge), artboards
"Proposta v8 · tema claro", "Proposta v8 · tema escuro" e "Tokens e componentes".
O canvas é a referência de layout; esta seção é a regra. Em divergência, vale
esta seção.

PRINCÍPIOS:
- A resposta vem primeiro: regime recomendado e economia no topo do Painel.
- Um dado aparece uma vez por aba. O detalhamento por tributo fica nas abas de
  regime, no Comparativo e na Memória de Cálculo.
- Cor com significado: verde marca o regime vencedor e a economia; vermelho marca
  custo adicional; âmbar marca alerta. Regimes não têm cor própria.
- Base neutra: página cinza-claro, superfícies brancas, bordas de 1px.
- Proibido: borda lateral colorida em card, card com fundo pastel por regime,
  cabeçalho de tabela com fundo escuro, linhas zebradas, caixa alta fora do
  eyebrow, gradiente, sombra decorativa, emoji.

BARRA DE AÇÕES — OBRIGATÓRIA:

Dois botões no canto superior direito do BLOCO 1 (TOPBAR), nesta ordem:
1. Botão de tema: somente ícone, 44 × 44px. Alterna Claro → Escuro → Claro.
   Ícone lua no tema Claro, sol no tema Escuro. aria-label "Alterar tema · Claro"
   ou "Alterar tema · Escuro", conforme o tema em uso. title com o mesmo texto.
2. "Gerar PDF": ícone de download + rótulo. Abre o diálogo de impressão do
   navegador para salvar em PDF.

Estilo dos botões:
- Altura 44px; padding 0 16px; border-radius 10px; Barlow 600, 15px
- Primário ("Gerar PDF", "Salvar alterações", "Confirmar", "OK"): fundo --btn-bg,
  texto --btn-ink, sem borda
- Secundário (tema, "Cancelar", "Descartar alterações", "Restaurar dados
  originais"): fundo --surface, texto --ink, borda 1px --line
- Um único botão primário por grupo de ações
- Hover: opacidade 0,88. Foco visível: box-shadow 0 0 0 3px --focus
- Abaixo de 560px: barra de ações em linha própria, abaixo do título
- Atributos: type="button"; ícones em SVG inline de traço, aria-hidden="true"

NAVEGAÇÃO POR ABAS:
- Linha abaixo do BLOCO 1, borda inferior 1px --line, rolagem horizontal
  (overflow-x: auto) abaixo de 760px
- Cada aba: altura 44px, padding 0 16px, Barlow 500, 15px, cor --ink-2, fundo
  transparente, sem borda
- Aba ativa: cor --ink, Barlow 600, borda inferior 2px --ink
- role="tablist" / role="tab" / role="tabpanel", aria-selected, aria-controls;
  setas esquerda e direita movem o foco entre abas

TIPOGRAFIA — PADRÃO OBRIGATÓRIO:

Fonte única: Barlow (a mesma família de números dos simuladores Contassesc).
- Google Fonts, com preconnect para https://fonts.googleapis.com e
  https://fonts.gstatic.com (crossorigin):
  https://fonts.googleapis.com/css2?family=Barlow:wght@400;500;600&display=swap
- Variável CSS: --font: "Barlow", Arial, sans-serif
- body com font-variant-numeric: tabular-nums lining-nums (vale para o documento
  inteiro)
- Pesos: 400 (texto), 500 (rótulos e abas), 600 (títulos, valores e botões).
  Peso 700 ou 800 não é usado
- Lora, IBM Plex Sans e IBM Plex Mono não são usadas

Escala definitiva por elemento:
- body base:                       15px / line-height 1.6 / 400 / --ink
- Eyebrow:                         13px / 600 / uppercase / letter-spacing 0.08em / --muted
- H1 (nome do cliente):            32px / 600 / letter-spacing −0.01em
- H2 (regime no veredito):         30px / 600
- H2 (título de aba):              24px / 600
- H3 (título de bloco):            20px / 600
- Economia (veredito):             clamp(40px, 6vw, 56px) / 600 / letter-spacing −0.02em / --good
- Total do regime (card):          30px / 600
- Valor de destaque (Fator R):     40px / 600
- Texto de justificativa:          16px / 400 / line-height 1.6 / --ink-2 / max-width 46ch
- Rótulo de linha (barras, dl):    15px / 600 / --ink
- Valor de linha:                  15–16px / 600 / --ink
- Chip de meta:                    14px / 400 / --ink-2
- Tag:                             12px / 600
- Selo do veredito:                13px / 600
- Tabela corpo (td):               15px / padding 12px 0 / números alinhados à direita
- Tabela cabeçalho (th):           13px / 500 / --muted / sem caixa alta
- Legenda:                         14px / 400 / --ink-2
- Texto de alerta:                 15px / line-height 1.5 / --ink
- Rodapé:                          13px / --muted
- Nunca usar fonte abaixo de 12px em nenhum elemento visível na tela

Cores de texto — regra geral:
- Texto principal:   --ink
- Texto secundário:  --ink-2 (contexto, justificativa, rótulo de chip)
- Texto de apoio:    --muted (somente eyebrow, legenda de régua, cabeçalho de
  tabela, "—" e rodapé)
- Proibido usar --muted em valores, rótulos de linha, alertas e notas

ESQUEMAS DE COR — TEMAS:

Dois temas, definidos exclusivamente por variáveis CSS e selecionados pelo atributo
data-tema no elemento <html>:
- claro:  tema inicial e tema de impressão
- escuro: opção do botão de tema

Usar data-tema, o mesmo atributo da variante Claude, para o HTML se comportar igual
nos dois ambientes. Na variante Claude, o data-theme é controlado pelo visualizador
de artifacts do claude.ai e sobrescreveria a escolha do usuário.

Nenhuma cor fixa (hex) em estilo inline, atributo SVG ou script. Toda cor referencia
var(--token). Os hex citados nos blocos abaixo aparecem só nesta tabela.

| Token | Claro | Escuro | Uso |
|-------|-------|--------|-----|
| --bg | #F5F6F8 | #0C111D | Fundo da página |
| --surface | #FFFFFF | #161B26 | Blocos, cards, campos, diálogos |
| --surface-2 | #F9FAFB | #1F242F | Alerta informativo, tag "Atual", nota, hover de linha |
| --line | #E4E7EC | #333741 | Bordas e separadores |
| --ink | #101828 | #F5F5F6 | Texto principal |
| --ink-2 | #475467 | #CECFD2 | Texto secundário |
| --muted | #667085 | #94969C | Texto de apoio |
| --track | #EAECF0 | #333741 | Trilho de régua e de barra de progresso |
| --good | #067647 | #47CD89 | Regime vencedor, economia, Δ favorável |
| --good-soft | #ECFDF3 | #053321 | Fundo do selo e da tag "Recomendado" |
| --good-line | #75E0A7 | #085D3A | Borda do card vencedor e do selo |
| --bad | #B42318 | #F97066 | Custo adicional, Δ desfavorável, erro de campo |
| --bad-soft | #FEF3F2 | #55160C | Fundo do alerta de mudança de regime |
| --warn | #B54708 | #FDB022 | Ícone de alerta, borda de campo alterado |
| --warn-soft | #FFFAEB | #4E1D09 | Fundo do alerta e da tag "alterado" |
| --warn-line | #FEDF89 | #93370D | Borda do alerta |
| --c-das | #F79009 | #FDB022 | Segmento DAS |
| --c-pis | #4E5BA6 | #8098F9 | Segmento CBS e IBS |
| --c-icms | #7A5AF8 | #A48AFB | Segmento ICMS |
| --c-ipi | #DD2590 | #F670C7 | Segmento IPI |
| --c-iss | #2E90FA | #53B1FD | Segmento ISS |
| --c-irpj | #0E9384 | #2ED3B7 | Segmento IRPJ e CSLL (com adicional) |
| --c-cprb | #66C61C | #85E13A | Segmento CPRB |
| --c-folha | #98A2B3 | #85888E | Segmento encargos e pró-labore |
| --btn-bg | #101828 | #F5F5F6 | Botão primário |
| --btn-ink | #FFFFFF | #0C111D | Texto do botão primário |
| --focus | #84ADFF | #528BFF | Anel de foco |
| --scrim | rgba(16,24,40,.45) | rgba(0,0,0,.6) | ::backdrop dos diálogos |

Contraste: texto ≥ 4,5:1 sobre --surface e --bg nos dois temas; --muted no Claro
(4,8:1 sobre --surface) restrito ao uso de apoio. Segmentos de barra ≥ 2:1 sobre
--surface e separados por 2px de --surface, sem depender só da cor: cada segmento
tem title com tributo e valor, e a tabela abaixo repete os números.

Implementação:

```css
:root,
:root[data-tema="claro"]  { /* tokens da coluna Claro */ }
:root[data-tema="escuro"] { /* tokens da coluna Escuro */ }
body { margin:0; background: var(--bg); color: var(--ink); font-family: var(--font);
       font-variant-numeric: tabular-nums lining-nums; }
```

FORMA E ESPAÇO:
- Container: max-width 1180px, margin 0 auto, padding 32px 24px 48px
- Espaço entre blocos: 24px. Grade de espaçamento em múltiplos de 4px
- Raios: bloco 20px; card de regime 16px; alerta e campo 12px; botão 10px;
  tag 6px; chip e selo 999px
- Bordas: 1px --line. Exceção única: card do regime vencedor, 2px --good-line
- Padding de bloco: 28px 32px (20px abaixo de 560px). Padding de card: 22px 24px
- Sem sombra. Sem borda lateral colorida

Persistência do tema:
- Chave localStorage "pt-tema", leitura e gravação dentro de try/catch
- Sem valor salvo, valor inválido (inclui o antigo "grafite") ou storage
  indisponível: tema claro
- Aplicar o tema por script no <head>, antes do <body>, para a página não abrir
  em um tema e trocar para outro

```js
(function(){var t='claro';try{t=localStorage.getItem('pt-tema')||'claro'}catch(e){}
if(['claro','escuro'].indexOf(t)<0)t='claro';
document.documentElement.setAttribute('data-tema',t)})();
```

Troca de tema e gráficos:
- Barras, réguas, legendas e ícones construídos em HTML ou SVG com cores por
  var(--token) (ícones com stroke="currentColor"): a troca do atributo recolore
  tudo sem redesenho
- Não usar canvas nem biblioteca de gráficos

GERAR PDF:

Funcionamento:
- O botão chama window.print(); o usuário escolhe "Salvar como PDF" no diálogo
- Antes de imprimir: preencher o elemento .print-only com
  "Relatório gerado em dd/mm/aaaa." e trocar document.title para
  "Planejamento Tributário - [Cliente] - dd-mm-aaaa" (vira o nome do arquivo)
- Depois de window.print(): restaurar o título original
- O tema em uso na tela não é alterado
- Usa sempre os dados salvos (ver "PDF COM BASE NOS DADOS SALVOS"). Rascunho
  pendente abre o aviso antes do diálogo de impressão
- Impressão por Ctrl+P também usa os dados salvos: as abas exibem somente dados
  salvos e a Memória de Cálculo imprime os elementos .print-only

```js
function imprimir(){
  var t=document.title,d=new Date().toLocaleDateString('pt-BR');
  document.getElementById('printDate').textContent='Relatório gerado em '+d+'.'+
    (SALVO.salvoEm?' Dados alterados em '+fmtDataHora(SALVO.salvoEm)+'.':'');
  document.title='Planejamento Tributário - '+CLIENTE+' - '+d.replace(/\//g,'-');
  window.print(); document.title=t;
}
document.getElementById('btnPdf').addEventListener('click',function(){
  if(contarAlteracoesRascunho()>0){abrirDialogoPdfPendente(imprimir);return;}
  imprimir();
});
```

Regras de impressão:
- @page { size: A4; margin: 0 } (o navegador omite cabeçalho e rodapé com URL e data);
  respiro por padding de 12mm no container principal
- @media print redefine os tokens do tema Claro em :root[data-tema], declarado depois
  dos blocos de tema, com os mesmos seletores de especificidade
- -webkit-print-color-adjust: exact e print-color-adjust: exact em todos os elementos
- Fundo da página na impressão: --surface (branco); blocos mantêm a borda 1px --line
- Ocultar: barra de ações, navegação por abas, barra de edição, inputs, tags
  "alterado", diálogos e controles interativos
- Exibir: todos os painéis de aba em sequência (display:block), cada aba com seu
  H2 de título, elementos .print-only (data de geração e valores salvos da
  Memória de Cálculo)
- Quebras: break-before: page em cada aba a partir da segunda e no BLOCO 4 do
  Painel; break-inside: avoid em blocos, cards, barras de composição, alertas,
  tabelas de até 20 linhas e grupos da Memória de Cálculo
- Tamanhos em px diretos (font-size percentual no body não escala filhos em px):
  body 12px; H1 22px; H2 18px; H3 15px; economia 32px; total do regime 18px;
  Fator R 24px; td e th 11px; rótulo e valor de barra 12px; tag 10px; alerta 11px.
  Mínimo de 10px na impressão (somente tags)
- Cards de regime em 3 colunas; veredito em 2 colunas; Fator R e pontos de
  atenção em 2 colunas

Ambiente:
- Salvar o dashboard em Entregaveis/ e abrir o arquivo no navegador. Aberto localmente,
  window.print() funciona sem restrição de sandbox

ESTRUTURA DO PAINEL (adaptar conforme regimes analisados):

Ordem dos regimes em cards, barras e colunas: Simples Nacional, Lucro Presumido,
Lucro Real. SN omitido quando RBT12 > R$ 4.800.000.

BLOCO 1 — TOPBAR (comum a todas as abas)
- Eyebrow: "Planejamento tributário"
- H1: nome do cliente
- Chips de meta (borda 1px --line, fundo --surface): período; RBT12; atividade
  predominante com %; "Regime atual: [regime]"
- Indicador de estado abaixo dos chips (ver "INDICADOR DE ESTADO")
- Barra de ações à direita, alinhada à base do bloco
- Elemento .print-only com a data de geração, oculto na tela

BLOCO 2 — VEREDITO
- Bloco --surface, raio 20px, grid de 2 colunas
  (repeat(auto-fit, minmax(320px, 1fr)), gap 32px)
- Coluna esquerda:
  - Selo "Regime recomendado" com ícone de check: fundo --good-soft, borda 1px
    --good-line, texto --good
  - H2: regime recomendado (+ anexo quando SN)
  - Justificativa: 1 ou 2 frases com os números que decidem a recomendação,
    redigidas a partir da conclusão técnica
  - Régua de carga efetiva: rótulo "Carga efetiva sobre a receita" (13px
    --muted); trilho de 6px --track; um marcador circular por regime (18px
    --good no vencedor; 16px --ink-2 no atual; 16px --muted nos demais), borda
    3px --surface; rótulo "SN 15,7%" acima ou abaixo do marcador, alternando para
    não sobrepor. Escala: do menor valor −2 p.p. ao maior +2 p.p., arredondados
    ao inteiro; posição = (carga − mínimo) / (máximo − mínimo)
- Coluna direita (borda esquerda 1px --line, padding-left 32px; abaixo de 760px
  vira borda superior):
  - "Economia anual vs. regime atual" (14px --ink-2)
  - Economia em R$ (--good)
  - Linha com redução % sobre o regime atual e redução em p.p. de carga
  - Separador 1px --line
  - "vs. [regime mais caro]" com a diferença em R$
- Regime atual já é o mais vantajoso: selo "Manter regime atual"; economia
  substituída por "Vantagem sobre o 2º colocado" com o valor; a linha de redução
  é omitida
- Economia sem relevância material: nota no rodapé do bloco, fundo --surface-2,
  com o texto da conclusão técnica

BLOCO 3 — CARDS DE REGIME
- Grid repeat(auto-fit, minmax(260px, 1fr)), gap 16px; altura uniforme
- Cada card: fundo --surface, borda 1px --line, raio 16px
  - Linha 1: nome do regime (15px 600) + tag à direita
  - Total do regime em R$
  - "Carga X,X% · " + Δ contra o vencedor em --bad 600 ("+R$ 0.000")
- Vencedor: borda 2px --good-line, tag "Recomendado" (--good-soft, --good) e
  "Carga X,X% · menor custo"
- Regime atual: tag "Atual" (--surface-2, borda --line, --ink-2)
- Regime atual e vencedor coincidem: tag "Recomendado · atual"

BLOCO 4 — COMPOSIÇÃO DA CARGA + DIFERENÇAS
- Bloco --surface, raio 20px
- Cabeçalho: H3 "Composição da carga por regime" à esquerda; legenda à direita
  (quebra de linha abaixo de 760px)
- Legenda: um item por grupo de tributo presente em algum regime; quadrado 12px
  raio 3px na cor do segmento + nome 14px --ink-2
- Grupos de segmento, nesta ordem: DAS; CBS e IBS; ICMS; IPI; ISS; IRPJ e CSLL
  (IRPJ + adicional + CSLL); CPRB; Encargos e pró-labore (encargos sobre folha +
  INSS e IRRF sobre pró-labore + INSS patronal do Anexo IV). Grupo com valor zero
  em todos os regimes: omitido da legenda e das barras
- Uma barra empilhada por regime (ver "REGRAS ANTI-CORTE")
- Tabela de diferenças abaixo das barras, dentro do mesmo bloco:
  - Colunas: Tributo | um por regime, na ordem fixa; cabeçalho do vencedor em
    --good 600, demais em --muted 500
  - Linhas: grupos de tributo com valor diferente entre os regimes, na ordem dos
    segmentos. Regime sem o tributo: "—" em --muted
  - Grupos com valor igual em todos os regimes que o têm: uma linha única de
    texto --ink-2 em colspan, ex.: "ISS de R$ 54.000 igual no Presumido e no Real.
    No Simples, está dentro do DAS."
  - Linha Total: 600; total do vencedor em --good; sem borda inferior
  - Valores sem "R$" nas células; cabeçalho da coluna de tributo indica a moeda
    quando necessário
  - Separador 1px --line entre linhas; sem fundo alternado; th sem fundo
  - Largura mínima 620px dentro de caixa overflow-x: auto

REGRAS ANTI-CORTE DAS BARRAS:

O valor em R$ nunca pode ser cortado, sobreposto ou empurrado para fora do
container. A barra e o valor ocupam colunas distintas do grid.

```
.comp-row   { display:grid; grid-template-columns:150px minmax(0,1fr) 120px;
              gap:16px; align-items:center }
.comp-label { font-size:15px; font-weight:600; color:var(--ink) }
.comp-track { min-width:0 }
.comp-bar   { height:28px; display:flex; gap:2px; border-radius:6px; overflow:hidden;
              max-width:100% }
.comp-seg   { flex:<valor> 1 0px; min-width:2px }
.comp-val   { font-size:16px; font-weight:600; color:var(--ink);
              white-space:nowrap; text-align:right }
```

Regras de escala:
- Largura da barra = total do regime ÷ maior total do bloco × 100%
- Segmento: flex-grow igual ao valor do grupo, então a soma ocupa a barra inteira
- A coluna do valor fica fora da escala; barra de 100% mantém o valor visível
- Mesma ordem de segmentos em todas as barras; grupo ausente no regime não gera
  segmento
- Cada segmento com title "[grupo] R$ [valor]"
- Abaixo de 560px: grid-template-columns 96px minmax(0,1fr) 104px

BLOCO 5 — FATOR R + PONTOS DE ATENÇÃO
- Grid repeat(auto-fit, minmax(340px, 1fr)), gap 16px. Sem Fator R: pontos de
  atenção em largura total
- Card Fator R (somente quando SN + Serviços):
  - H3 "Fator R"; valor em 40px + "Anexo III · limite 28%" (ou Anexo V)
  - Régua de 0% a 50%: trilho 10px --track; preenchimento --good quando
    ≥ 28%, --bad quando < 28%; marcador vertical 2px --ink em 28% com rótulo
    "28%" (12px 600)
  - Três linhas rótulo | valor: "Folha mínima para 28%"; "Folha atual (12
    meses)"; "Custo de cair para o Anexo V" (--bad) ou "Economia ao atingir 28%"
    (--good) quando abaixo do limite
- Card Pontos de atenção:
  - H3 "Pontos de atenção"; de 1 a 4 alertas, extraídos de "Pontos de atenção" e
    "Riscos" da conclusão técnica, uma frase com o número que importa
  - Alerta de risco: fundo --warn-soft, borda 1px --warn-line, ícone de triângulo
    --warn
  - Alerta informativo: fundo --surface-2, borda 1px --line, ícone de círculo
    com "i" em --ink-2
  - Alerta de mudança de regime após salvamento: fundo --bad-soft, ícone --bad

BLOCO DE NOTAS (quando houver)
- Fundo --surface-2, texto --ink, borda 1px --line, raio 12px, padding 14px 16px
- Título 15px 600; texto 15px line-height 1.6

RODAPÉ
- 13px --muted: "Contassesc · Planejamento tributário" à direita; ID do relatório
  à esquerda

ABAS DE DETALHE (Resumo Executivo, regimes, Comparativo, Memória de Cálculo):
- Título da aba em H2 24px, com subtítulo 15px --ink-2 de uma linha
- Conteúdo em blocos --surface, raio 20px, H3 por bloco
- Indicadores (Resumo Executivo e Comparativo): cards do BLOCO 3
- Tabelas: mesmo padrão da tabela de diferenças (th 13px --muted sem fundo,
  separador 1px --line, números à direita, total em 600)
- Fórmulas da Memória de Cálculo: 14px --ink-2, valores em 15px --ink
- Conclusão técnica (Comparativo): blocos com H3 por item; listas com marcador
  simples; recomendação no topo em bloco com borda 2px --good-line
- Tag "parâmetro legal": --surface-2, borda --line, --ink-2

CAMPOS E BARRA DE EDIÇÃO (Memória de Cálculo):
- Campo: altura 44px, padding 0 12px, fundo --surface, borda 1px --line, raio
  12px, 15px --ink; foco com box-shadow 0 0 0 3px --focus
- Label acima do campo: 14px 500 --ink-2
- Campo alterado: borda 2px --warn e tag "alterado" (--warn-soft, --warn)
- "Original: R$ 1.234,56" abaixo do campo: 13px --ink-2
- Campo inválido: borda 2px --bad e mensagem 13px --bad abaixo
- Barra de edição: position sticky no rodapé, fundo --surface, borda superior
  1px --line, padding 12px 24px; contador à esquerda (15px 500); botões à direita
  ("Salvar alterações" primário; demais secundários)

DIÁLOGOS:
- <dialog> nativo: fundo --surface, borda 1px --line, raio 16px, padding 28px,
  largura min(560px, 100vw − 32px); ::backdrop com --scrim
- Título 20px 600; lista de alterações em tabela no padrão das abas de detalhe
- Botões alinhados à direita: primário à direita, secundário à esquerda dele

CHECAGEM OBRIGATÓRIA ANTES DE ENTREGAR O DASHBOARD:

Percorrer a lista inteira. Qualquer item reprovado exige correção e nova
checagem — não entregar com pendência.

Visual:
1. Nenhum valor em R$ cortado, truncado ou sobreposto por outro elemento
2. Nenhuma barra invadindo a coluna do valor; barra de 100% exibe o valor completo
3. Segmentos na mesma ordem em todas as barras; legenda presente e igual aos
   segmentos exibidos
4. Rótulos da régua de carga sem sobreposição
5. Regimes sem valor no tributo exibem "—" na tabela de diferenças
6. Cards de regime com altura uniforme na mesma linha
7. Padding mínimo de 20px em blocos e cards; nenhum texto encostando na borda
8. Nenhuma fonte abaixo de 12px na tela
9. Nenhum texto em --muted fora de eyebrow, legenda da régua, cabeçalho de tabela,
   "—" e rodapé
10. Verde somente no regime vencedor, na economia e em Δ favorável; nenhum card
    com borda lateral colorida; nenhum cabeçalho de tabela com fundo
11. Sem tema salvo, o dashboard abre no tema Claro
12. O botão de tema alterna Claro e Escuro; ícone, aria-label e title acompanham
    a troca
13. Nenhum hex fora do bloco de tokens; a troca de tema recolore barras, régua,
    cards, tags, campos, ícones e diálogos
14. Itens 1 a 10 conferidos nos dois temas e em 390px de largura
15. Somente Barlow carregada; nenhuma referência a Lora ou IBM Plex

Cálculo e interatividade:
16. calcular(dados originais) reproduz o cálculo de referência do
    `MANUAL_CALCULO.md`: cada tributo e cada total com diferença ≤ R$ 0,01.
    Executar com node quando disponível; sem node, pelo console do navegador
17. Alterar um campo na Memória de Cálculo recalcula as linhas dependentes na
    hora e não altera as demais abas antes do salvamento
18. "Salvar alterações" abre a confirmação; "Cancelar" mantém o rascunho sem gravar
19. "Confirmar" atualiza todas as abas e abre o diálogo "Dados atualizados" com
    os valores anteriores e novos
20. Recarregar a página mantém os dados salvos; "Restaurar dados originais"
    volta aos valores do planejamento
21. Valor inválido bloqueia o salvamento e mostra a mensagem no campo
22. Alteração que cruza R$ 4.800.000 de RBT12 ou 28% de Fator R inclui ou omite
    SN, Simples Híbrido, Fator R e anexo corretamente
22-A. Projeção: 2027 igual ao ano-base; alterar a alíquota de referência
    recalcula todos os anos; linhas de 2029 em diante com a tag "estimativa"
23. Nenhum alert(), confirm() ou prompt() no código

Impressão:
24. Pré-visualização de impressão: tema Claro, sem botões, sem navegação, sem
    campos de entrada, todas as abas visíveis, nenhum valor partido entre páginas,
    data de geração presente
25. Com dados salvos alterados, o PDF mostra os valores salvos, a data da
    alteração e a tabela de alterações; com rascunho pendente, o aviso aparece
    antes da impressão

Instrução técnica:
- TEMA INICIAL CLARO OBRIGATÓRIO. O Escuro existe somente como opção do botão de
  tema. Nunca entregar o dashboard com tema inicial Escuro.
- Cores exclusivamente por tokens CSS, nos dois temas.
- Padrão visual v10: veredito primeiro, base neutra, verde só no vencedor, fonte
  única Barlow.
- Dados de entrada embutidos em JSON; resultados sempre produzidos por calcular().
- Omitir tributos com valor zero.
- Omitir aba e blocos do SN e do Simples Híbrido quando RBT12 > R$ 4.800.000.
- Omitir bloco do Fator R quando atividade não for Serviços.
- Montar o HTML por concatenação de strings (sem f-string com `${}`). O
  JavaScript do dashboard também usa concatenação, sem template literals.
- Gerar após confirmação dos cálculos pelo usuário.
- Arquivo único autocontido; nenhuma biblioteca externa além das fontes.

==================================================

*Modelo de Relatório v11.1*
