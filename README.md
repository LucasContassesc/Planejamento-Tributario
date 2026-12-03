# Planejamento Tributário v11.2 — versão VS Code

Base técnica para análises comparativas de regimes tributários, na variante de
execução local (VS Code / Claude Code).

## Estrutura de pastas esperada

```
./                                  raiz do repositório
├── CLAUDE.md                        carregado automaticamente pelo Claude Code
├── .gitignore
├── .gitattributes                   força LF
├── PROMPT_MESTRE.md
├── PROMPT_OPERACIONAL.md
├── MANUAL_CALCULO.md
├── MANUAL_CREDITO_PRESUMIDO.md
├── MANUAL_CUSTO_EMPREGADO.md
├── MODELO_RELATORIO.md
├── TEMPLATE_PLANEJAMENTO.md
├── MEMORIA_PROJETO.md
├── PREFERENCIAS_USUARIO.md
├── Template_Planejamento_Tributario.xlsx
├── Reforma Tributaria/              19 arquivos .md, lidos sob demanda
└── Entregaveis/                     dashboard HTML gerado
```

## Diferença em relação à versão Claude

Quatro arquivos são dependentes de ambiente e existem em duas versões:

| Arquivo | Claude | VS Code |
|---|---|---|
| `PROMPT_MESTRE.md` | planilha nos arquivos do projeto | planilha na raiz do repositório |
| `PROMPT_OPERACIONAL.md` | reforma no Drive, por File ID | reforma em `Reforma Tributaria/` |
| `MODELO_RELATORIO.md` | dashboard como artifact | dashboard em `Entregaveis/`, aberto no navegador |
| `MEMORIA_PROJETO.md` | caminhos do Drive e do container | caminhos locais |
| `CLAUDE.md` | não existe; prompt mestre nas Instruções do Projeto | carrega prompt mestre e operacional |

Os cinco arquivos restantes são idênticos nas duas versões: manuais de cálculo,
crédito presumido, custo de empregado, template de coleta e preferências.

## Regra de manutenção

Toda alteração é aplicada nas duas versões na mesma rodada. Alteração de regra
técnica atinge os arquivos neutros, que são copiados iguais para as duas.
Alteração de caminho ou de ferramenta atinge apenas a versão correspondente.

## Versionamento

Todos os arquivos compartilham a mesma versão (v11.2). Uma alteração em qualquer
regra sobe a versão de todo o conjunto, nas duas variantes, mesmo nos arquivos
sem mudança de conteúdo. Isso evita comparar manuais de versões distintas.

## Requisitos locais

- Python 3 com `openpyxl` (leitura do template de coleta)
- Poppler (`pdftoppm`, `pdftotext`) para leitura de PDF
- Node.js (opcional) para conferir o `calcular()` do dashboard contra o cálculo de referência

## Alterações na v11.2

- Correção do IPI em 2027: a alíquota da TIPI é mantida. O art. 454 da LC 214 zera só os produtos com alíquota inferior a 6,5% na TIPI de 31/12/2023 ligados à Zona Franca de Manaus (industrializados lá em 2024 ou com projeto aprovado pela Suframa), conforme lista do Poder Executivo. A v11.1 tratava o IPI como zero para todos os produtos, exceto ZFM.
- Arquivos com alteração de conteúdo: `MANUAL_CALCULO.md`, `PROMPT_MESTRE.md`, `MEMORIA_PROJETO.md` e `README.md`. Os demais mudaram apenas de versão.

## Alterações na v11.1

- Reforma tributária passa a ser regra de todo planejamento: ano-base 2027, com CBS e IBS no lugar de PIS e COFINS, e projeção 2027–2033.
- Novo arquivo `Reforma Tributaria/Reforma_Metodo_Calculo.md`: método de cálculo da CBS, do IBS e do Imposto Seletivo extraído das calculadoras oficiais da Receita Federal (`calculadora-rtc-regime-regular` 1.7.2 e `calculadora-rtc-simples-nacional` 1.0.2, base V0073). Lido em todo planejamento junto com o `Reforma_Indice.md`.
- `MANUAL_CALCULO.md`: regra-base da reforma (CBS 11,20% e IBS 0,10% em 2027; IPI zero, art. 454); CBS e IBS não cumulativos no Lucro Real e no Lucro Presumido, com crédito por regime do fornecedor (art. 47, § 9º); tabelas do Simples por referência ao arquivo dos Anexos da LC 214; novo regime comparado, Simples Híbrido; Parte VI, projeção 2027–2033 (referência CBS 11,3%, TCU; referência IBS 18,7%, estimativa CGIBS).
- `PROMPT_MESTRE.md` e `PROMPT_OPERACIONAL.md`: quatro regimes quando o Simples se aplica, validações de CBS/IBS, projeção obrigatória, acionamento da reforma em todo planejamento.
- `MODELO_RELATORIO.md`: CBS e IBS nas abas de regime e no Comparativo; Simples Híbrido na aba do Simples; nova aba "Projeção 2027–2033"; campos editáveis de alíquotas de CBS/IBS, cClassTrib e regime do fornecedor.
- Template de coleta (`.md` e `.xlsx`): cClassTrib e redução por receita, regime do fornecedor e pCBSSN/pIBSSN por entrada, seção de parâmetros da reforma.
- `MEMORIA_PROJETO.md`: crédito ao cliente pela reforma substitui a regra da ADI RFB 15/2007 a partir de 2027; CBS e IBS no Lucro Presumido iguais ao Lucro Real.
- Arquivos com alteração de conteúdo: todos, exceto `MANUAL_CREDITO_PRESUMIDO.md`, `MANUAL_CUSTO_EMPREGADO.md` e `PREFERENCIAS_USUARIO.md`, que mudaram apenas de versão.

## Alterações na v10.0

- Pasta de entrega renomeada de `saida/` para `Entregaveis/` (prompts, `CLAUDE.md`, README e `.gitignore`).
- Novo padrão visual do dashboard, aprovado a partir do canvas "Dashboard Planejamento Tributário · Proposta v8" (claude.ai).
- Painel reorganizado: veredito com regime recomendado, justificativa numérica, régua de carga efetiva e economia no topo; cards de regime; composição da carga em uma barra empilhada por regime com tabela de diferenças; Fator R e pontos de atenção.
- Removidos do Painel: barras agrupadas por tributo (uma linha por regime em cada tributo), painel lateral de veredito e barras de composição por regime. O detalhamento por tributo permanece nas abas de regime, no Comparativo e na Memória de Cálculo.
- Paleta nova por tokens: base neutra (#F5F6F8 / #FFFFFF / bordas #E4E7EC); verde somente no regime vencedor e na economia; vermelho para custo adicional; âmbar para alerta; cores por grupo de tributo nas barras. Regimes deixam de ter cor própria.
- Temas: Claro e Escuro. Grafite removido; valor "grafite" salvo no navegador passa a abrir o Claro.
- Fonte única Barlow (pesos 400, 500 e 600). Lora removida do dashboard.
- Componentes: cards e blocos com raio de 16–20px e borda de 1px; sem borda lateral colorida, sem cabeçalho de tabela escuro, sem linhas zebradas, sem caixa alta fora do eyebrow.
- Botão de tema passa a ícone (44 × 44px); "Gerar arquivo em PDF" passa a "Gerar PDF".
- Navegação por abas com indicador inferior; campos, barra de edição e diálogos no novo padrão.
- Checagem visual refeita para os dois temas e para 390px de largura.
- Arquivos com alteração de conteúdo: `MODELO_RELATORIO.md`, `PROMPT_MESTRE.md`, `PROMPT_OPERACIONAL.md`, `MEMORIA_PROJETO.md`, `README.md`. Os demais mudaram apenas de versão.

## Alterações na v9.0

- Nomes dos arquivos sem sufixo de versão e sem numeração (ex.: `MODELO_RELATORIO.md`, `Reforma_Indice.md`, `Reforma_LC214_Transicao.md`). A versão fica no título e no rodapé de cada arquivo.
- Entregável único: dashboard HTML. Excel e PowerPoint deixam de ser gerados; template `Planejamento.pptx` e requisitos `python-pptx` e LibreOffice removidos.
- Conteúdo das antigas abas do Excel passa às abas do dashboard: Painel, Resumo Executivo, Lucro Real, Lucro Presumido, Simples Nacional (quando aplicável), Comparativo e Memória de Cálculo.
- Resultados produzidos por `calcular()` em JavaScript dentro do HTML, conferido contra o cálculo de referência (diferença ≤ R$ 0,01).
- Aba Memória de Cálculo: dados do cliente editáveis, recálculo imediato, "Salvar alterações" com diálogo de confirmação e diálogo de dados atualizados; persistência em `localStorage` por ID do relatório; restauração dos dados originais.
- PDF gerado sempre com os últimos dados salvos, com a tabela de alterações em relação aos dados originais.
- Arquivos com alteração de conteúdo: `MODELO_RELATORIO.md`, `PROMPT_OPERACIONAL.md`, `PROMPT_MESTRE.md`, `MEMORIA_PROJETO.md`, `TEMPLATE_PLANEJAMENTO.md`, `CLAUDE.md`. Os demais mudaram apenas de versão.

## Alterações na v8.0

- Plano do planejamento obrigatório antes do cálculo: dados recebidos, regimes comparados, premissas, pendências, cenários, entregáveis e ordem de execução.
- Cálculo iniciado somente após a confirmação do plano pelo usuário.
- Pendências de dados passam a constar no plano, sem mensagem separada de pergunta.
- `PROMPT_MESTRE`: nova Etapa 3 (Plano do Planejamento); Cálculo e Entrega passam a Etapas 4 e 5.
- Arquivos com alteração de conteúdo: `PROMPT_OPERACIONAL_v8.md`, `PROMPT_MESTRE_v8.md`, `MEMORIA_PROJETO_v8.md`. Os demais mudaram apenas de versão.

## Alterações na v7.0

- Dashboard HTML com os botões "Alterar tema" e "Gerar arquivo em PDF".
- Três temas por tokens CSS: Claro (padrão e inicial), Grafite e Escuro, com as paletas dos simuladores Contassesc.
- PDF por impressão do navegador, sempre no tema Claro.
- Fontes do dashboard trocadas de Lora + IBM Plex Sans/Mono para Lora + Barlow.
- Regra visual absoluta mantida para Excel e PPT; no dashboard, restrita ao tema inicial e ao PDF.
- Cards KPI: label e subtítulo corrigidos para 13px e 15px (a v6 citava 11px e 10px, abaixo do mínimo de 12px).
- Arquivos com alteração de conteúdo: `MODELO_RELATORIO_v7.md`, `PROMPT_OPERACIONAL_v7.md`, `PROMPT_MESTRE_v7.md`, `MEMORIA_PROJETO_v7.md`. Os demais mudaram apenas de versão.
- Correções exclusivas da variante VS Code:
  - `CLAUDE.md` criado na raiz, carregando o prompt mestre e o prompt operacional.
  - Cabeçalho do `PROMPT_MESTRE` ajustado: o conteúdo é carregado pelo `CLAUDE.md`, não colado em Instruções do Projeto.
  - Nome da pasta da reforma corrigido nos documentos para `Reforma Tributaria/`, o nome real no repositório.
  - QA do PPT com `soffice --headless` do LibreOffice local; `soffice.py` existe só no ambiente do claude.ai.
  - Dashboard salvo em `saida/` e aberto no navegador, sem referência a artifact.
  - `.gitignore`: `Planejamento.pptx` liberado da regra `*.pptx`; `saida/` ignorada.
  - `.gitattributes` criado para forçar LF.
