# Planejamento Tributário v6.0 — versão Claude

Base técnica para análises comparativas de regimes tributários, na variante
executada no Claude (Projeto + conector do Google Drive).

## Onde cada coisa fica

| Item | Local |
|---|---|
| Prompts, manuais, modelo de relatório, template de coleta | Conhecimento do Projeto |
| Prompt mestre | Campo "Instruções do projeto" |
| `Planejamento.pptx` | Drive, por File ID |
| Legislação da reforma (18 arquivos) | Drive, subpasta Reforma Tributária, lida sob demanda |
| Entregáveis gerados | `/mnt/user-data/outputs/` |

## Diferença em relação à versão VS Code

Quatro arquivos são dependentes de ambiente e existem em duas versões:
`PROMPT_MESTRE_v6.md`, `PROMPT_OPERACIONAL_v6.md`,
`MODELO_RELATORIO_v6.md` e `MEMORIA_PROJETO_v6.md`.

Os cinco restantes são idênticos nas duas versões: manuais de cálculo, crédito
presumido, custo de empregado, template de coleta e preferências.

## Regra de manutenção

Toda alteração é aplicada nas duas versões na mesma rodada. Alteração de regra
técnica atinge os arquivos neutros, copiados iguais para as duas. Alteração de
caminho ou de ferramenta atinge apenas a versão correspondente.

## Versionamento

Todos os arquivos compartilham a mesma versão (v6.0). Uma alteração em qualquer
regra sobe a versão de todo o conjunto, nas duas variantes, mesmo nos arquivos
sem mudança de conteúdo. Isso evita comparar manuais de versões distintas.
