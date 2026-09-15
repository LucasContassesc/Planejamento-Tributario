# MEMÓRIA DO PROJETO

*(Conteúdo derivado de conversas anteriores dentro deste Projeto. Escopo limitado ao Projeto — cada Projeto tem espaço de memória separado.)*

---

## Propósito e contexto

Comercial é consultor tributário / profissional de contabilidade brasileiro que executa análises comparativas detalhadas de planejamento tributário para empresas clientes, predominantemente do setor de comércio/varejo. O trabalho gira em torno de comparações de regime entre Lucro Real, Lucro Presumido e Simples Nacional — incluindo variantes híbridas e da era da reforma — com o objetivo de identificar o regime ótimo e comunicar as conclusões ao cliente por meio de entregáveis acabados.

Perfis de cliente já encontrados: empresas de comércio varejista (revenda de mercadorias, materiais de construção), negócios operando sob CNPJ duplo avaliando unificação, empresas próximas ou acima do limite de elegibilidade do Simples Nacional, e entidades afetadas pelas regras da reforma tributária de 2026 (CBS via LC 214/2025, majoração de presunções).

## Estado atual

Trabalho ativo envolve análises multirregime de complexidade crescente:

- Integração da CBS (substituindo PIS/COFINS) sob a reforma tributária em todas as comparações de regime
- Modelagem de cenários de crescimento testando os limites de elegibilidade do Simples Nacional (limites de RBT12, sublimites estaduais)
- Estrutura do Simples Híbrido — manter o DAS com parcela reduzida de PIS/COFINS e recolher a CBS fora do DAS — como opção analítica recorrente

Análises recentes abrangeram empresas no Paraná e em Santa Catarina, com alíquotas estaduais de ICMS (19,5%, 17%, 12%) exercendo papel relevante nos resultados.

## Princípios técnicos estabelecidos (por correções e refinamentos)

- **ICMS apuração em conta gráfica** deve constar explicitamente nas comparações de regime para empresas na 6ª faixa do Anexo I do Simples — houve correção sobre omissão desse ponto
- **ADI RFB 15/2007**: PIS/COFINS (9,25%) é creditável pelo cliente do Lucro Real independentemente do regime do fornecedor; a única diferença relevante de crédito ao cliente entre regimes é o ICMS (3,20% no SN vs. 12% nos regimes normais)
- **Simples Híbrido é estruturalmente desvantajoso** em negócios de alta margem / baixas compras porque a CBS não cumulativa gera pouco crédito de entrada; seu valor estratégico está em elevar o crédito ao cliente sem sair do Simples
- **Ponto de indiferença da CBS** entre tratamento não cumulativo e cumulativo fica em torno de 60% de compras sobre receita no comércio
- **Metodologia de projeção do RBT12**: usar base recorrente (base × fator de crescimento), não receita incremental aditiva
- **Regra 2026**: majoração das presunções aplica-se à receita acima do limite anual de R$ 5M e deve ser modelada em separado
- **Vantagem do Lucro Real** em negócios de CMV alto depende de as compras igualarem ou aproximarem o CMV (premissa de estabilidade de estoque deve ser sinalizada)
- **Regra 2026** (majoração das presunções de IRPJ/CSLL) e **adicional de IRPJ** devem sempre ser verificados nas análises de LP

## Princípios de qualidade do output

- Tributação por entidade separada vs. consolidada produz resultados distintos; ressalvas sobre análise por CNPJ individual vs. consolidação do grupo devem ser sempre registradas
- Divergência do DAS em relação aos valores calculados frequentemente sinaliza excesso de sublimite de ICMS — sinalizar explicitamente
- Sempre declarar a sensibilidade da recomendação de regime: identificar a razão margem/compras em que a vantagem se inverte

## Abordagem e padrões

- **Coleta estruturada primeiro**: Comercial fornece parâmetros financeiros detalhados (RBT12, folha, razão compras/receita, alíquotas de ICMS, pró-labore, histórico de regime); o trabalho começa com template de coleta quando os parâmetros ainda não foram fornecidos
- **Refinamento iterativo**: as análises passam por múltiplas rodadas de correção e expansão; Comercial corrige ativamente erros técnicos e as correções são incorporadas de imediato
- **Camadas de cenário**: o caso base é construído primeiro; depois cenários de crescimento (+35%, +50%, +65–75%) são acrescentados, mantendo relações proporcionais entre as variáveis
- **Três entregáveis padrão** por trabalho: workbook Excel multi-abas, dashboard HTML interativo e apresentação PowerPoint
- **Ressalvas são esperadas**: cada análise encerra com sinalização explícita de premissas, pontos de sensibilidade e condições sob as quais a recomendação se inverteria

## Ferramentas e recursos

- **Excel**: workbooks de 6–7 abas (Resumo Executivo, Premissas, abas de detalhe por regime, Comparativo, Painel Visual); validados com script de recálculo
- **Dashboards HTML**: arquivo único autocontido com navegação por abas, Chart.js ou similar para visualizações, estilizado para desktop; reconstruído iterativamente conforme feedback
- **PowerPoint (PPTX)**: decks de 5–6 slides com linguagem de design específica — títulos em Cambria, corpo em Calibri, barras de acento verticais, capas bicolores, preenchimentos de card pastel, gráficos nativos do PowerPoint; gerados via pptxgenjs e validados/renderizados via LibreOffice
- **Saída de arquivos**: scripts Python via bash escrevendo em `/mnt/user-data/outputs/`; PPTX validado com `/mnt/skills/public/pptx/scripts/office/validate.py`; conversão para PDF via `/mnt/skills/public/pptx/scripts/office/soffice.py`; extração de texto de PDF via `pdftotext -layout` com fallback para `pdftoppm` e `pdfplumber`

## Restrições técnicas conhecidas

- Estrutura de divs do HTML deve ser validada página a página antes da inserção para evitar abas em branco
- Font-size percentual no body não escala elementos filhos com px fixo — requer multiplicação direta em px
- f-strings com padrões `${}` na geração de HTML causam conflito com template literals — usar concatenação de strings
