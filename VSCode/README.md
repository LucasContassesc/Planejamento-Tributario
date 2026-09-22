# Planejamento Tributário v6.0 — versão VS Code

Base técnica para análises comparativas de regimes tributários, na variante de
execução local (VS Code / Claude Code).

## Estrutura de pastas esperada

```
./                                  raiz do repositório
├── PROMPT_MESTRE_v6.md
├── PROMPT_OPERACIONAL_v6.md
├── MANUAL_CALCULO_v6.md
├── MANUAL_CREDITO_PRESUMIDO_v6.md
├── MANUAL_CUSTO_EMPREGADO_v6.md
├── MODELO_RELATORIO_v6.md
├── TEMPLATE_PLANEJAMENTO_v6.md
├── MEMORIA_PROJETO_v6.md
├── PREFERENCIAS_USUARIO_v6.md
├── Template_Planejamento_Tributario.xlsx
├── Planejamento.pptx                template do PPT, nunca sobrescrever
├── Reforma Tributária/              18 arquivos .md, lidos sob demanda
└── saida/                           entregáveis gerados
```

## Diferença em relação à versão Claude

Quatro arquivos são dependentes de ambiente e existem em duas versões:

| Arquivo | Claude | VS Code |
|---|---|---|
| `PROMPT_MESTRE_v6.md` | planilha nos arquivos do projeto | planilha na raiz do repositório |
| `PROMPT_OPERACIONAL_v6.md` | reforma no Drive, por File ID | reforma em `Reforma Tributária/` |
| `MODELO_RELATORIO_v6.md` | template baixado do Drive por MCP | template lido da raiz; saída em `saida/` |
| `MEMORIA_PROJETO_v6.md` | caminhos do Drive e do container | caminhos locais |

Os cinco arquivos restantes são idênticos nas duas versões: manuais de cálculo,
crédito presumido, custo de empregado, template de coleta e preferências.

## Regra de manutenção

Toda alteração é aplicada nas duas versões na mesma rodada. Alteração de regra
técnica atinge os arquivos neutros, que são copiados iguais para as duas.
Alteração de caminho ou de ferramenta atinge apenas a versão correspondente.

## Versionamento

Todos os arquivos compartilham a mesma versão (v6.0). Uma alteração em qualquer
regra sobe a versão de todo o conjunto, nas duas variantes, mesmo nos arquivos
sem mudança de conteúdo. Isso evita comparar manuais de versões distintas.
