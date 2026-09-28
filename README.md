# Planejamento Tributário v7.0 — versão VS Code

Base técnica para análises comparativas de regimes tributários, na variante de
execução local (VS Code / Claude Code).

## Estrutura de pastas esperada

```
./                                  raiz do repositório
├── CLAUDE.md                        carregado automaticamente pelo Claude Code
├── .gitignore
├── .gitattributes                   força LF
├── PROMPT_MESTRE_v7.md
├── PROMPT_OPERACIONAL_v7.md
├── MANUAL_CALCULO_v7.md
├── MANUAL_CREDITO_PRESUMIDO_v7.md
├── MANUAL_CUSTO_EMPREGADO_v7.md
├── MODELO_RELATORIO_v7.md
├── TEMPLATE_PLANEJAMENTO_v7.md
├── MEMORIA_PROJETO_v7.md
├── PREFERENCIAS_USUARIO_v7.md
├── Template_Planejamento_Tributario.xlsx
├── Planejamento.pptx                template do PPT, nunca sobrescrever
├── Reforma Tributaria/              18 arquivos .md, lidos sob demanda
└── saida/                           entregáveis gerados
```

## Diferença em relação à versão Claude

Quatro arquivos são dependentes de ambiente e existem em duas versões:

| Arquivo | Claude | VS Code |
|---|---|---|
| `PROMPT_MESTRE_v7.md` | planilha nos arquivos do projeto | planilha na raiz do repositório |
| `PROMPT_OPERACIONAL_v7.md` | reforma no Drive, por File ID | reforma em `Reforma Tributaria/` |
| `MODELO_RELATORIO_v7.md` | template baixado do Drive por MCP; dashboard como artifact; QA com `soffice.py` | template lido da raiz; dashboard em `saida/`; QA com `soffice --headless` |
| `MEMORIA_PROJETO_v7.md` | caminhos do Drive e do container | caminhos locais |
| `CLAUDE.md` | não existe; prompt mestre nas Instruções do Projeto | carrega prompt mestre e operacional |

Os cinco arquivos restantes são idênticos nas duas versões: manuais de cálculo,
crédito presumido, custo de empregado, template de coleta e preferências.

## Regra de manutenção

Toda alteração é aplicada nas duas versões na mesma rodada. Alteração de regra
técnica atinge os arquivos neutros, que são copiados iguais para as duas.
Alteração de caminho ou de ferramenta atinge apenas a versão correspondente.

## Versionamento

Todos os arquivos compartilham a mesma versão (v7.0). Uma alteração em qualquer
regra sobe a versão de todo o conjunto, nas duas variantes, mesmo nos arquivos
sem mudança de conteúdo. Isso evita comparar manuais de versões distintas.

## Requisitos locais

- Python 3 com `openpyxl` e `python-pptx`
- LibreOffice (`soffice`) e Poppler (`pdftoppm`, `pdftotext`) para o QA do PPT e leitura de PDF
- `Planejamento.pptx` na raiz do repositório (não incluído no repositório até ser adicionado)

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
