# MEMÓRIA DO PROJETO (v10.0)

*(Conteúdo derivado de conversas anteriores. Escopo limitado a este repositório.)*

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
- **Vantagem do Lucro Real** em negócios de CMV alto depende de as compras igualarem ou aproximarem o CMV (premissa de estabilidade de estoque deve ser sinalizada)
- **Regra 2026**: majoração das presunções de IRPJ/CSLL aplica-se à receita acima do limite anual de R$ 5M, modelada em separado; Regra 2026 e adicional de IRPJ sempre verificados nas análises de LP
- **Margem informada pelo usuário é lucro líquido após IRPJ, adicional e CSLL**: converter para lucro tributável por grossing up (÷ 0,76) antes de calcular os tributos do Lucro Real
- **Sem CPP patronal sobre pró-labore no Lucro Real e no Lucro Presumido**: premissa do modelo é pró-labore não obrigatório no regime normal; encargos de 28,8% incidem só sobre a folha de empregados
- **Base de PIS/COFINS no Lucro Presumido** é a receita bruta operacional; receita financeira fica fora
- **Crédito de ICMS sobre combustível** só se aplica a empresa com débito de ICMS (comércio e indústria)

## Princípios de qualidade do output

- Tributação por entidade separada vs. consolidada produz resultados distintos; ressalvas sobre análise por CNPJ individual vs. consolidação do grupo devem ser sempre registradas
- Divergência do DAS em relação aos valores calculados frequentemente sinaliza excesso de sublimite de ICMS — sinalizar explicitamente
- Sempre declarar a sensibilidade da recomendação de regime: identificar a razão margem/compras em que a vantagem se inverte

## Abordagem e padrões

- **Coleta estruturada primeiro**: Comercial fornece parâmetros financeiros detalhados (RBT12, folha, razão compras/receita, alíquotas de ICMS, pró-labore, histórico de regime); o trabalho começa com template de coleta quando os parâmetros ainda não foram fornecidos
- **Plano antes do cálculo**: com os dados validados, o agente apresenta o plano do planejamento (dados, regimes, premissas, pendências, cenários, entregáveis e ordem de execução) e só calcula após a confirmação do usuário
- **Refinamento iterativo**: as análises passam por múltiplas rodadas de correção e expansão; Comercial corrige ativamente erros técnicos e as correções são incorporadas de imediato
- **Camadas de cenário**: o caso base é construído primeiro; depois cenários de crescimento (+35%, +50%, +65–75%) são acrescentados, mantendo relações proporcionais entre as variáveis
- **Entregável único** por trabalho: dashboard HTML interativo com abas e memória de cálculo editável; Excel e PowerPoint não são gerados
- **Ressalvas são esperadas**: cada análise encerra com sinalização explícita de premissas, pontos de sensibilidade e condições sob as quais a recomendação se inverteria

## Ferramentas e recursos

- **Dashboard HTML**: arquivo único autocontido, 6–7 abas (Painel, Resumo Executivo, abas por regime, Comparativo, Memória de Cálculo); resultados produzidos por função calcular() em JavaScript, conferida contra o cálculo de referência; Memória de Cálculo editável com recálculo imediato, salvamento com confirmação, aviso de dados atualizados e persistência em localStorage por ID do relatório; PDF sempre com os últimos dados salvos; padrão visual v10 (Painel com veredito e economia no topo, cards de regime, composição em barras empilhadas, tabela de diferenças, Fator R e pontos de atenção; base neutra; verde somente no regime vencedor e na economia); tema inicial Claro obrigatório (fundo #F5F6F8), com botão de tema para Escuro e botão "Gerar PDF" via impressão do navegador, sempre no tema Claro; cores exclusivamente por tokens CSS; fonte única Barlow; barras empilhadas em grid de 3 colunas para o valor nunca ser cortado; checklist visual antes da entrega, conferido nos dois temas e em 390px; salvo em `Entregaveis/` e aberto no navegador
- **Legislação da reforma**: 18 arquivos .md da LC 214 compilada e da LC 227 na subpasta `Reforma Tributaria/`, lidos somente quando o usuário pede planejamento com base na reforma
- **Manuais complementares**: crédito presumido de TTD/SC e custo de empregado
- **Saída de arquivos**: scripts Python escrevendo em `Entregaveis/`; extração de PDF via `pdftotext -layout` com fallback para `pdftoppm` e `pdfplumber`

## Restrições técnicas conhecidas

- Estrutura de divs do HTML deve ser validada página a página antes da inserção para evitar abas em branco
- Font-size percentual no body não escala elementos filhos com px fixo — requer multiplicação direta em px
- f-strings com padrões `${}` na geração de HTML causam conflito com template literals — usar concatenação de strings

---

*Memória do Projeto v10.0*
