# Reforma Tributária — Método de Cálculo da CBS, do IBS e do IS (v11.0)

> **Fonte:** calculadoras oficiais da Receita Federal (Serpro), repositórios `calculadora-rtc-regime-regular` (release 1.7.2) e `calculadora-rtc-simples-nacional` (release 1.0.2), base de dados V0073 de 09/11/2026 (tabela de cClassTrib IT 2025.002 v1.71). Fórmulas extraídas da tabela `TRATAMENTO_TRIBUTARIO`, das regras de base de cálculo unificada e do serviço de cálculo do Simples Nacional (NT 2026.005). Fundamento legal: LC 214/2025 compilada, nos arquivos `Reforma_LC214_*`.

Acionamento: lido em todo planejamento, depois do `Reforma_Indice.md`. A reforma tributária é regra (ver `MANUAL_CALCULO.md`).

## Sumário

1. Regime regular: fórmula geral
2. Base de cálculo por ano (2026–2033)
3. Alíquotas na transição
4. Tratamentos especiais
5. Simples Nacional: CBS e IBS dentro do DAS
6. Crédito ao adquirente
7. Aplicação no planejamento comparativo
8. Arredondamento
9. Tabela de cClassTrib: reduções e crédito

---

## 1. Regime regular: fórmula geral

Cálculo por item do documento, para cada tributo (CBS, IBS estadual, IBS municipal):

```
alíquotaEfetiva = alíquota × (1 − pRed/100) × (1 − pRedutorCompraGov/100)
baseCálculo     = baseInformada − ISinformado + IScalculado
tributo         = baseCálculo × alíquotaEfetiva
```

| Variável | Origem |
|---|---|
| `alíquota` | Alíquota nominal do ente no ano (seção 3) |
| `pRed` | Percentual de redução da cClassTrib, por tributo (seção 9) |
| `pRedutorCompraGov` | Redutor de compras governamentais (art. 370). Zero fora de venda a ente público |
| `IScalculado` | Imposto Seletivo do item, quando houver (seção 4) |

Débito do período = soma dos tributos dos itens. IBS = IBS estadual + IBS municipal.

Exemplo da calculadora (serviço de educação, cClassTrib 200028, redução de 60%, ano 2027):

| Tributo | Base | Alíquota | Redução | Alíquota efetiva | Valor |
|---|---|---|---|---|---|
| CBS | 1.200,00 | 8,80% | 60% | 3,52% | 42,24 |
| IBS UF | 1.200,00 | 0,05% | 60% | 0,02% | 0,24 |
| IBS Mun | 1.200,00 | 0,05% | 60% | 0,02% | 0,24 |

A alíquota de CBS de 8,80% do exemplo é ilustrativa. Usar a alíquota fixada para o ano (seção 3).

## 2. Base de cálculo por ano (2026–2033)

Regra legal: art. 12 da LC 214. Base é o valor da operação, sem o próprio IBS/CBS, sem IPI, sem descontos incondicionais e, de 2026 a 2032, sem ICMS, ISS e PIS/COFINS.

Composição da base unificada (NF-e e NFC-e), por componente do documento:

| Componente | Operação | Base RG (IBS/CBS) | Base IS | Base SN | Vigência | Natureza |
|---|---|---|---|---|---|---|
| vProd, vFrete, vSeg, vOutro | soma | sim | sim | sim | 2026–2033 | todas |
| vII (imposto de importação) | soma | sim | sim | não | 2026–2033 | bem, NF-e |
| vIS | soma | sim | não | sim | 2027–2033 | todas |
| vDesc | subtrai | sim | sim | sim | 2026–2033 | todas |
| vPIS, vCOFINS | subtrai | sim | sim | não | 2026 | todas |
| vICMS, vFCP, vICMSMono | subtrai | sim | sim | não | 2026–2032 | bem |
| vICMSUFDest, vFCPUFDest | subtrai | sim | sim | não | 2026–2032 | bem, NF-e |
| vISSQN | subtrai | sim | sim | não | 2026–2032 | serviço |

Consequências:

- 2026: base RG = valor − desconto − PIS − COFINS − ICMS/FCP (ou ISS).
- 2027 a 2032: PIS e COFINS deixam de existir e saem da fórmula. ICMS e ISS continuam deduzidos. IS soma na base.
- 2033: base RG = valor − desconto + IS. ICMS e ISS extintos.
- Base do Simples Nacional não deduz tributo nenhum: é a receita bruta do item, com o IS.

Exemplo da calculadora (2027, bem, NF-e): vProd 1.000 + vFrete 50 + vSeg 20 + vOutro 10 + vIS 30 − vDesc 50 − vICMS 180 − vFCP 10.

| Base | Valor |
|---|---|
| RG (IBS/CBS) | 870,00 |
| IS | 840,00 |
| SN | 1.060,00 |

## 3. Alíquotas na transição

| Ano | CBS | IBS estadual | IBS municipal | Fundamento |
|---|---|---|---|---|
| 2026 | 0,9% | 0,1% | 0% | Arts. 343 e 346 |
| 2027–2028 | Alíquota de referência − 0,1 p.p. | 0,05% | 0,05% | Arts. 344 e 347 |
| 2029–2032 | Alíquota de referência | Referência fixada para o ano | Referência fixada para o ano | Arts. 355–364 |
| 2033 em diante | Alíquota de referência | Referência integral | Referência integral | Arts. 359 e 365 |

Regras:

- Alíquotas de referência são fixadas pelo Senado até 31/10 do ano anterior (art. 349, § 1º). A calculadora oficial só traz as de 2026 cadastradas. A partir de 2027 a alíquota entra como dado informado. No planejamento, confirmar com o usuário a alíquota vigente do ano antes do cálculo e registrá-la como premissa.
- Em 2027–2028, a redução de 0,1 p.p. da CBS é proporcional à redução do regime diferenciado (art. 347, § 1º, I). As alíquotas de 0,05% do IBS também se aplicam com a redução (art. 344, parágrafo único, I).
- Em 2026, IBS e CBS recolhidos são compensados com PIS/COFINS devidos (art. 348). Efeito líquido zero para quem cumpre as obrigações acessórias.
- ICMS e ISS: alíquotas reduzidas de 2029 a 2032 e extintos em 2033 (art. 128 do ADCT, EC 132/2023; arts. 501 e 508 da LC 214). Na base de cálculo continuam deduzidos até 2032 (seção 2).

## 4. Tratamentos especiais

Fórmulas da tabela `TRATAMENTO_TRIBUTARIO`, por tipo:

| Tratamento | Alíquota usada | Base | Tributo |
|---|---|---|---|
| Tributação integral, alíquotas uniformes, reduções de 30% a 80%, alíquota zero, isenção, imunidade | `alíquota` | regra geral | `base × alíquotaEfetiva`; a redução da cClassTrib reduz ou zera |
| Redução de base de cálculo | `alíquota` | `baseInformada × 0,5` | `base × alíquotaEfetiva` |
| Diferimento | `alíquota` | regra geral | calculado e diferido em 100% (`valorDiferido = tributo × 1,00`) |
| Suspensão, tributação em documento específico, exclusão de base | `0` | regra geral | zero |
| Exclusão de base por não incidência | `alíquota` | base × 0 | zero |
| Monofásico sobre combustíveis | ad rem (R$/unidade) | quantidade | `quantidade × alíquotaAdRem` |
| Imposto Seletivo com cálculo | ad valorem e ad rem | base informada | `base × alíquotaAdValorem + quantidade × alíquotaAdRem` |
| Imposto Seletivo sem cálculo | — | — | zero |

Imposto Seletivo: compõe a base do IBS e da CBS (seção 1) e a base do Simples. Bens sujeitos no Anexo XVII (`Reforma_LC214_Anexos_Listas_NCM_NBS_Imposto_Seletivo`).

## 5. Simples Nacional: CBS e IBS dentro do DAS

### 5.1 Alíquotas efetivas pCBSSN e pIBSSN

A calculadora do Simples recebe as alíquotas efetivas prontas, na linha da Tabela de Alíquotas Efetivas que o PGDAS publica no período. No planejamento, calcular pela tabela do anexo (`Reforma_LC214_Anexos_Simples_Nacional`):

```
alíquotaEfetivaSN = (RBT12 × alíquotaNominal − parcelaDeduzir) ÷ RBT12
pCBSSN = alíquotaEfetivaSN × percentual de repartição da CBS da faixa
pIBSSN = alíquotaEfetivaSN × percentual de repartição do IBS da faixa
```

Conferência com o exemplo da calculadora (Anexo I, 2027): alíquota efetiva 7,5747% × 15,33% = 1,1612% (pCBSSN); × 0,17% = 0,0129% (pIBSSN).

Escolha do par de alíquotas:

- Anexos I e II: par único.
- Anexos III, IV e V: par com redistribuição do ISS (padrão) ou sem redistribuição. Usar o par sem redistribuição quando o ISS não entra no cálculo do Simples: excesso de sublimite, ISS retido, isenção municipal ou não incidência do ISS (Solução de Consulta Cosit 298/2019).
- Atividade sujeita ao fator "r": Anexo III com fator r ≥ 28%; Anexo V abaixo disso.
- Excesso de sublimite: a tabela do Simples não traz IBS. A CBS segue no DAS e o IBS é apurado fora, no regime regular, pelo emitente.

### 5.2 Valor do item

```
receitaBrutaItem = base SN do item (com IS quando houver)
vBC  = receitaBrutaItem × fatorReceita
vCBS = receitaBrutaItem × fatorReceita × pCBSSN
vIBS = receitaBrutaItem × fatorReceita × pIBSSN
```

Fator de receita por tipo (tpRBSN):

| tpRBSN | Tipo de receita | Fator | Observação |
|---|---|---|---|
| 0 | Não é receita bruta | 0 | fora da receita |
| 1 | Receita bruta interna | 1 | regra geral |
| 2 | Interna sem cálculo de IBS e CBS | 0 | compõe receita, sem tributo |
| 3 | Exportação direta | 0 | compõe receita, sem tributo |
| 4 | Exportação indireta | 1 | valor pendente/suspenso na NF-e; zero na NFS-e |
| 5 | Mercado interno e exportação | 0,5 | NF-e; zero na NFS-e |
| 9 | Fornecimento incompatível com o SN | 0 | compõe receita, sem tributo |

### 5.3 Regime de apuração do IBS/CBS no Simples

| Código | Situação | CBS | IBS |
|---|---|---|---|
| SN_PLENO | CRT 1: Simples Nacional | no DAS | no DAS |
| SN_SUBLIMITE | CRT 2: excesso de sublimite | no DAS | fora do DAS, regime regular |
| PENDENTE | CRT 3 com opção pelo Simples pendente | pendente/suspenso | pendente/suspenso |
| SOMENTE_RECEITA | Optante que escolheu o regime regular do IBS/CBS (art. 41, § 3º) | regime regular | regime regular |

SOMENTE_RECEITA corresponde ao Simples Híbrido: o DAS recolhe os demais tributos e a CBS/IBS seguem as regras da seção 1, com crédito integral das entradas.

### 5.4 Compras governamentais no Simples

Venda a ente público desloca alíquota entre CBS e IBS (arts. 372 e 473). O redutor do art. 370 não se aplica ao Simples.

| Adquirente | Fórmula |
|---|---|
| União | pCBS' = pCBS + pIBS; pIBS' = 0 |
| Estado, DF ou município | pIBS' = pIBS + f × pCBS; pCBS' = (1 − f) × pCBS |

| Ano | f |
|---|---|
| 2027–2028 | 0 |
| 2029 | 0,1 |
| 2030 | 0,2 |
| 2031 | 0,3 |
| 2032 | 0,4 |
| 2033 em diante | 1,0 |

## 6. Crédito ao adquirente

- Fornecedor no regime regular: crédito do adquirente = CBS e IBS destacados no documento, exceto uso e consumo pessoal (art. 47, caput, e art. 57).
- Fornecedor optante pelo Simples, recolhendo no DAS: crédito do adquirente = CBS e IBS devidos no Simples, ou seja, receita × pCBSSN e receita × pIBSSN (art. 47, § 9º, II). O optante não toma crédito (art. 47, § 9º, I).
- Fornecedor optante pelo regime regular do IBS/CBS (Simples Híbrido): crédito integral, igual ao fornecedor do regime regular.
- Operação com redução de alíquota não estorna os créditos das entradas (art. 47, § 10).
- Crédito permitido por cClassTrib: coluna "Crédito adquirente" da seção 9. Alíquota zero e isenção não geram crédito ao adquirente.

## 7. Aplicação no planejamento comparativo

Modelagem anual, sobre os dados de coleta:

| Regime | CBS | IBS |
|---|---|---|
| Lucro Real ou Presumido (regime regular do IBS/CBS) | Σ base RG das saídas × alíquota efetiva − créditos das entradas | mesma fórmula, IBS UF + IBS Mun |
| Simples Nacional (no DAS) | receita × pCBSSN | receita × pIBSSN |
| Simples Híbrido | regime regular | regime regular |

Regras:

- Base RG das saídas: receita bruta menos ICMS e ISS até 2032 (seção 2). PIS/COFINS fora da base a partir de 2027.
- Créditos das entradas: compras × alíquota efetiva do fornecedor no regime regular; compras de optante do Simples pelo valor devido no DAS (seção 6).
- No Lucro Presumido, CBS e IBS seguem o regime regular não cumulativo. A presunção de IRPJ e CSLL continua sobre a receita bruta.
- Redução por cClassTrib: identificar a classificação do produto ou serviço principal na seção 9 e aplicar o percentual por tributo.
- Ano de projeção: declarar o ano usado. Alíquotas de 2027–2028 diferem das de 2029–2033 (seção 3).
- Premissas a registrar: alíquotas de referência do ano, cClassTrib adotada, perfil de fornecedores (regime regular ou Simples) e proporção de compras com crédito.

## 8. Arredondamento

- Aritmética interna exata. Alíquota com todas as casas.
- Cada valor de item arredondado uma vez, a 2 casas, em meia-par (HALF_EVEN).
- Total = soma dos valores já arredondados dos itens.

## 9. Tabela de cClassTrib: reduções e crédito

Classificações do IBS e da CBS vigentes em 01/01/2027 na base oficial (V0073). "Red." é o percentual de redução de alíquota (100% = alíquota zero). "Crédito adquirente" indica se o adquirente apropria crédito de CBS/IBS (S/N). Fundamento: artigo da LC 214, salvo indicação.

| cClassTrib | CST | Descrição | Tratamento | Red. CBS | Red. IBS | Crédito adquirente CBS/IBS | Fundamento |
|---|---|---|---|---|---|---|---|
| 000001 | 000 | Situações tributadas integralmente pelo IBS e CBS. | Tributação integral | 0% | 0% | S/S | LC 214/2025 |
| 000002 | 000 | Exploração de via | Tributação integral | 0% | 0% | S/S | Art. 11, VIII |
| 000003 | 000 | Regime automotivo - projetos incentivados (art. 311) | Tributação integral | 0% | 0% | S/S | Art. 311 |
| 000004 | 000 | Regime automotivo - projetos incentivados (art. 312) | Tributação integral | 0% | 0% | S/S | Art. 312 |
| 000005 | 000 | Operação com EAC destinado à mistura com gasolina A, mas com saída do biocombustível com destinação diversa | Tributação integral | 0% | 0% | S/S | Art. 179, I |
| 000006 | 000 | Situações tributadas integralmente pelo IBS e CBS realizadas por autônomo | Tributação integral | 0% | 0% | S/S | LC 214/2025 |
| 010001 | 010 | Operações do FGTS não realizadas pela Caixa Econômica Federal | Tributação com alíquotas uniformes - operações do FGTS | 0% | 0% | S/S | Art. 212 |
| 010002 | 010 | Operações do serviço financeiro | Tributação com alíquotas uniformes - operações do setor financeiro | 0% | 0% | S/S | Art. 233 |
| 011001 | 011 | Planos de assistência funerária. | Tributação com alíquotas uniformes reduzidas em 60% | 60% | 60% | S/S | Art. 236 |
| 011002 | 011 | Planos de assistência à saúde | Tributação com alíquotas uniformes reduzidas em 60% | 60% | 60% | S/S | Art. 237 |
| 011003 | 011 | Intermediação de planos de assistência à saúde | Tributação com alíquotas uniformes reduzidas em 60% | 60% | 60% | S/S | Art. 240 |
| 011004 | 011 | Concursos e prognósticos | Tributação com alíquotas uniformes | 0% | 0% | S/S | Art. 246 |
| 011005 | 011 | Planos de assistência à saúde de animais domésticos | Tributação com alíquotas uniformes reduzidas em 30% | 30% | 30% | S/S | Art. 243 |
| 200001 | 200 | Serviços de transporte de bens até as zonas de processamento de exportação e bens exportados a partir das z... | Alíquota zero | 100% | 100% | N/N | Art. 103 |
| 200002 | 200 | Fornecimento ou importação para produtor rural não contribuinte ou TAC | Alíquota zero | 100% | 100% | N/N | Art. 110 |
| 200003 | 200 | Vendas de produtos destinados à alimentação humana (Anexo I) | Alíquota zero | 100% | 100% | N/N | Art. 125 |
| 200004 | 200 | Fornecimento de dispositivos médicos (Anexo XII) | Alíquota zero | 100% | 100% | N/N | Art. 144, I |
| 200005 | 200 | Fornecimento de dispositivos médicos para órgãos da administração pública e entidades de saúde imunes (Anex... | Alíquota zero | 100% | 100% | N/N | Art. 144, II |
| 200006 | 200 | Situação de emergência de saúde pública reconhecida pelo Poder público | Alíquota zero | 100% | 100% | N/N | Art. 144, § 3º |
| 200007 | 200 | Fornecimento dos dispositivos de acessibilidade próprios para pessoas com deficiência (Anexo XIII) | Alíquota zero | 100% | 100% | N/N | Art. 145, I |
| 200008 | 200 | Fornecimento dos dispositivos de acessibilidade próprios para pessoas com deficiência adquiridos por órgãos... | Alíquota zero | 100% | 100% | N/N | Art. 145, II |
| 200009 | 200 | Fornecimento dos medicamentos registrados na Anvisa | Alíquota zero | 100% | 100% | N/N | Art. 146 |
| 200010 | 200 | Fornecimento dos medicamentos registrados na Anvisa, adquiridos por órgãos da administração pública | Alíquota zero | 100% | 100% | N/N | Art. 146, § 1º, I e II |
| 200011 | 200 | Fornecimento das composições para nutrição enteral e parenteral quando adquiridas por órgãos da administraç... | Alíquota zero | 100% | 100% | N/N | Art. 146, § 2º |
| 200012 | 200 | Situação de emergência de saúde pública reconhecida pelo Poder público | Alíquota zero | 100% | 100% | N/N | Art. 146, § 4º |
| 200013 | 200 | Fornecimento de tampões higiênicos, absorventes higiênicos internos ou externos | Alíquota zero | 100% | 100% | N/N | Art. 147 |
| 200014 | 200 | Fornecimento dos produtos hortícolas, frutas e ovos (Anexo XV) | Alíquota zero | 100% | 100% | N/N | Art. 148 |
| 200015 | 200 | Venda de automóveis de passageiros de fabricação nacional adquiridos por motoristas profissionais ou pessoa... | Alíquota zero | 100% | 100% | N/N | Art. 149 |
| 200016 | 200 | Prestação de serviços de pesquisa e desenvolvimento por Instituição Científica, Tecnológica e de Inovação (... | Alíquota zero | 100% | 100% | N/N | Art. 156 |
| 200017 | 200 | Operações relacionadas ao FGTS | Alíquota zero | 100% | 100% | N/N | Art. 212, § 3º, I |
| 200018 | 200 | Operações de resseguro e retrocessão | Alíquota zero | 100% | 100% | N/N | Art. 223, § 4º |
| 200019 | 200 | Importador dos serviços financeiros contribuinte | Alíquota zero | 100% | 100% | N/N | Art. 231, § 1º, II |
| 200020 | 200 | Operação praticada por sociedades cooperativas optantes por regime específico do IBS e CBS | Alíquota zero | 100% | 100% | N/N | Art. 271 |
| 200021 | 200 | Serviços de transporte público coletivo de passageiros ferroviário e hidroviário | Alíquota zero | 100% | 100% | N/N | Art. 285, I |
| 200022 | 200 | Operação originada fora da ZFM que destine bem material industrializado a contribuinte estabelecido na ZFM | Operação originada fora da ZFM - 200022 | 100% | 100% | N/N | Art. 445 |
| 200023 | 200 | Operação realizada por indústria incentivada que destine bem material intermediário para outra indústria in... | Alíquota zero | 100% | 100% | N/N | Art. 448 |
| 200024 | 200 | Operação originada fora das Áreas de Livre Comércio destinadas a contribuinte estabelecido nas Áreas de Liv... | Operação originada fora das Áreas de Livre Comércio - 200024 | 100% | 100% | N/N | Art. 463 |
| 200025 | 200 | Fornecimento dos serviços de educação relacionados ao Programa Universidade para Todos (Prouni) | Alíquota zero apenas CBS e reduzida em 60% para IBS | 100% | 60% | N/S | Art. 308 |
| 200026 | 200 | Locação de imóveis localizados nas zonas reabilitadas | Alíquota Reduzida em 80% | 80% | 80% | S/S | Art. 158, parágrafo único |
| 200027 | 200 | Operações de locação, cessão onerosa e arrendamento de bens imóveis | Alíquota reduzida em 70% | 70% | 70% | S/S | Art. 261, parágrafo único |
| 200028 | 200 | Fornecimento dos serviços de educação (Anexo II) | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 129 |
| 200029 | 200 | Fornecimento dos serviços de saúde humana (Anexo III) | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 130 |
| 200030 | 200 | Venda dos dispositivos médicos (Anexo IV) | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 131 |
| 200031 | 200 | Fornecimento dos dispositivos de acessibilidade próprios para pessoas com deficiência (Anexo V) | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 132 |
| 200032 | 200 | Fornecimento dos medicamentos registrados na Anvisa ou produzidos por farmácias de manipulação, ressalvados... | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 133 |
| 200033 | 200 | Fornecimento das composições para nutrição enteral e parenteral (Anexo VI) | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 133, § 1º |
| 200034 | 200 | Fornecimento dos alimentos destinados ao consumo humano (Anexo VII) | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 135 |
| 200035 | 200 | Fornecimento dos produtos de higiene pessoal e limpeza (Anexo VIII) | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 136 |
| 200036 | 200 | Fornecimento de produtos agropecuários, aquícolas, pesqueiros, florestais e extrativistas vegetais in natura | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 137 |
| 200037 | 200 | Fornecimento de serviços ambientais de conservação ou recuperação da vegetação nativa | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 137, § 3º |
| 200038 | 200 | Fornecimento dos insumos agropecuários e aquícolas (Anexo IX) | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 138 |
| 200039 | 200 | Fornecimento dos bens e serviços relacionados com produções nacionais artísticas, culturais, de eventos, jo... | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 139 |
| 200040 | 200 | Fornecimento de serviços de comunicação institucional à administração pública | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 140 |
| 200041 | 200 | Fornecimento de serviço de educação desportiva (art. 141. I) | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 141, I |
| 200042 | 200 | Fornecimento de serviço de gestão e exploração do desporto (art. 141. II) | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 141, II |
| 200043 | 200 | Fornecimento à administração pública dos serviços e dos bens relativos à soberania (Anexo XI) | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 142, I |
| 200044 | 200 | Operações e prestações de serviços de segurança da informação e segurança cibernética desenvolvidos por soc... | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 142, II |
| 200045 | 200 | Operações relacionadas a projetos de reabilitação urbana de zonas históricas e de áreas críticas de recuper... | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 158 |
| 200046 | 200 | Operações com bens imóveis | Alíquota reduzida em 50% | 50% | 50% | S/S | Art. 261 |
| 200047 | 200 | Bares e Restaurantes | Alíquota reduzida em 40% | 40% | 40% | S/S | Art. 275 |
| 200048 | 200 | Hotelaria, Parques de Diversão e Parques Temáticos | Alíquota reduzida em 40% | 40% | 40% | S/S | Art. 281 |
| 200049 | 200 | Transporte coletivo de passageiros rodoviário, ferroviário e hidroviário | Alíquota reduzida em 40% | 40% | 40% | S/S | Art. 286 |
| 200050 | 200 | Serviços de transporte aéreo regional coletivo de passageiros ou de carga | Alíquota reduzida em 40% | 40% | 40% | S/S | Art. 287 |
| 200051 | 200 | Agências de Turismo | Alíquota reduzida em 40% | 40% | 40% | S/S | Art. 289, II |
| 200052 | 200 | Prestação de serviços de profissões intelectuais | Alíquota reduzida em 30% | 30% | 30% | S/S | Art. 127, I a XVIII |
| 200053 | 200 | Fornecimento de medicamentos registrados na Anvisa, quando  classificados como soros ou vacinas | Alíquota zero | 100% | 100% | N/N | Art. 146, § 1º, III |
| 200054 | 200 | Fornecimento de bem material pela cooperativa de produção agropecuária a associado não sujeito ao regime re... | Alíquota zero | 100% | 100% | N/N | Art. 271, § 1º, II |
| 200055 | 200 | Fornecimento dos serviços com redução de alíquota de 60% realizado por autônomo | Alíquota reduzida em 60% | 60% | 60% | S/S | Art. 128, I, II, VIII, IX, X, XI, XII e XIII |
| 200056 | 200 | Fornecimento dos serviços com redução de alíquota de 30% realizado por autônomo | Alíquota reduzida em 30% | 30% | 30% | S/S | Art. 127 |
| 221001 | 221 | Locação, cessão onerosa ou arrendamento de bem imóvel com alíquota sobre a receita bruta | Alíquota fixa fictícia | 0% | 0% | S/S | Art. 487, § 2º |
| 221002 | 221 | Incorporação imobiliária submetida ao regime especial de tributação | Alíquota fixa | 0% | 0% | S/S | Art. 485, I |
| 221003 | 221 | Incorporação imobiliária submetida ao regime especial de tributação | Alíquota fixa | 0% | 0% | S/S | Art. 485, II |
| 221004 | 221 | Alienação de imóvel decorrente de parcelamento do solo | Alíquota fixa | 0% | 0% | S/S | Art. 486 |
| 222001 | 222 | Transporte internacional de passageiros, caso os trechos de ida e volta sejam vendidos em conjunto | Redução de base de cálculo | 0% | 0% | S/S | Art. 12 § 8º |
| 400001 | 400 | Fornecimento de serviços de transporte público coletivo de passageiros rodoviário e metroviário | Isenção | 0% | 0% | N/N | Art. 157 |
| 400002 | 400 | Fornecimento de serviços de transporte público coletivo de passageiros rodoviário e metroviário com medição... | Isenção | 0% | 0% | N/N | Art. 157 |
| 400003 | 400 | Bagagens | Isenção | 0% | 0% | N/N | Art. 94 I |
| 400004 | 400 | Remessas internacionais | Isenção | 0% | 0% | N/N | Art. 94 II |
| 410001 | 410 | Fornecimento de bonificações quando constem no documento fiscal e que não dependam de evento posterior | Imunidade e não incidência | 0% | 0% | N/N | Art. 5º, § 1º, I |
| 410002 | 410 | Transferências entre estabelecimentos pertencentes ao mesmo contribuinte | Imunidade e não incidência | 0% | 0% | N/N | Art. 6º, II |
| 410003 | 410 | Doações e amostras grátis sem contraprestação em benefício do doador | Imunidade e não incidência | 0% | 0% | N/N | Art. 6º, VIII |
| 410004 | 410 | Exportações de bens e serviços | Imunidade e não incidência | 0% | 0% | N/N | Art. 8º |
| 410005 | 410 | Fornecimentos realizados pela União, pelos Estados, pelo Distrito Federal e pelos Municípios | Imunidade e não incidência | 0% | 0% | N/N | Art. 9º, I e § 1º |
| 410006 | 410 | Fornecimentos realizados por entidades religiosas e templos de qualquer culto | Imunidade e não incidência | 0% | 0% | N/N | Art. 9º, II |
| 410007 | 410 | Fornecimentos realizados por partidos políticos, entidades sindicais e instituições de educação e de assist... | Imunidade e não incidência | 0% | 0% | N/N | Art. 9º, III |
| 410008 | 410 | Fornecimentos de livros, jornais, periódicos e do papel destinado a sua impressão | Imunidade e não incidência | 0% | 0% | N/N | Art. 9º, IV |
| 410009 | 410 | Fornecimentos de fonogramas e videofonogramas musicais produzidos no Brasil | Imunidade e não incidência | 0% | 0% | N/N | Art. 9º, V |
| 410010 | 410 | Fornecimentos de serviço de comunicação nas modalidades de radiodifusão sonora e de sons e imagens de recep... | Imunidade e não incidência | 0% | 0% | N/N | Art. 9º, VI |
| 410011 | 410 | Fornecimentos de ouro, quando definido em lei como ativo financeiro ou instrumento cambial | Imunidade e não incidência | 0% | 0% | N/N | Art. 9º, VII |
| 410012 | 410 | Fornecimento de condomínio edilício não optante pelo regime regular | Imunidade e não incidência | 0% | 0% | N/N | Art. 26, § 2º, II |
| 410013 | 410 | Exportações de combustíveis | Imunidade e não incidência | 0% | 0% | N/N | Art. 98 |
| 410014 | 410 | Fornecimento de produtor rural não contribuinte | Imunidade e não incidência | 0% | 0% | N/N | Art. 164 |
| 410015 | 410 | Fornecimento por transportador autônomo não contribuinte | Imunidade e não incidência | 0% | 0% | N/N | Art. 169 |
| 410016 | 410 | Fornecimento ou aquisição de resíduos sólidos | Imunidade e não incidência | 0% | 0% | N/N | Art. 170 |
| 410017 | 410 | Aquisição de bem móvel com crédito presumido sob condição de revenda realizada | Imunidade e não incidência | 0% | 0% | N/N | Art. 171 |
| 410018 | 410 | Operações relacionadas aos fundos garantidores e executores de políticas públicas | Imunidade e não incidência | 0% | 0% | N/N | Art. 213 |
| 410019 | 410 | Exclusão da gorjeta na base de cálculo no fornecimento de alimentação | Tributação com exclusão de base de cálculo em caso de não incidência | 0% | 0% | N/N | Art. 274, I |
| 410020 | 410 | Exclusão do valor de intermediação na base de cálculo no fornecimento de alimentação | Tributação com exclusão de base de cálculo em caso de não incidência | 0% | 0% | N/N | Art. 274, II |
| 410021 | 410 | Contribuição de que trata o art. 149-A da Constituição Federal | Tributação com exclusão de base de cálculo em caso de não incidência | 0% | 0% | N/N | Art. 12 § 2º |
| 410022 | 410 | Consolidação da propriedade do bem pelo credor | Imunidade e não incidência | 0% | 0% | N/N | Art. 200, I |
| 410023 | 410 | Alienação de bens móveis ou imóveis que tenham sido objeto de garantia em que o prestador da garantia não s... | Imunidade e não incidência | 0% | 0% | N/N | Art. 200, II, a |
| 410024 | 410 | Consolidação da propriedade do bem pelo grupo de consórcio | Imunidade e não incidência | 0% | 0% | N/N | Art. 204, I |
| 410025 | 410 | Alienação de bem que tenha sido objeto de garantia em que o prestador da garantia não seja contribuinte | Imunidade e não incidência | 0% | 0% | N/N | Art. 204, II, a |
| 410026 | 410 | Doação e amostras grátis com anulação de crédito | Imunidade e não incidência | 0% | 0% | N/N | Art. 6º |
| 410027 | 410 | Exportação de serviço ou de bem imaterial | Imunidade e não incidência | 100% | 100% | N/N | Art. 80 II |
| 410028 | 410 | Operações com bens imóveis realizadas por pessoas físicas não consideradas contribuintes | Imunidade e não incidência | 100% | 100% | N/N | Art. 251, § 1º |
| 410029 | 410 | Operações acobertadas somente pelo ICMS | Imunidade e não incidência | 100% | 100% | N/N | Art. 4º |
| 410030 | 410 | Estorno de crédito por perecimento, deteriorização, roubo, furto ou extravio. | Imunidade e não incidência | 100% | 100% | N/N | Art. 47, § 6º |
| 410031 | 410 | Fornecimento em período anterior ao início de vigência de incidências de CBS e IBS | Imunidade e não incidência | 100% | 100% | N/N | Art. 544, VI |
| 410032 | 410 | Tributos incidentes na operação que não integram a base de cálculo do IBS e da CBS | Imunidade e não incidência | 0% | 0% | N/N | Art. 12, §2º V |
| 410033 | 410 | Operações de Fundos de Investimento Imobiliário (FII) e Fundos de Investimento nas Cadeias Produtivas do Ag... | Imunidade e não incidência | 0% | 0% | N/N | Art. 26, § 5º-A, I e II |
| 410034 | 410 | Operações de fundos de investimento | Imunidade e não incidência | 0% | 0% | N/N | Art. 26, § 5º-A, III |
| 410035 | 410 | Fornecimento realizado por nanoempreendedor | Imunidade e não incidência | 0% | 0% | N/N | Art. 26, IV |
| 410036 | 410 | Descontos financeiros em nota fatura | Imunidade e não incidência | 0% | 0% | N/N | Art. 12, §2º III |
| 410037 | 410 | Importação os bens materiais sem incidência de IBS e CBS | Imunidade e não incidência | 0% | 0% | N/N | Art. 66, I,III e VII |
| 410999 | 410 | Operações não onerosas sem previsão de tributação, não especificadas anteriormente | Imunidade e não incidência | 0% | 0% | N/N | Art. 4º, § 1º |
| 510001 | 510 | Operações, sujeitas a diferimento, com energia elétrica, relativas à importação, geração, comercialização,... | Diferimento | 0% | 0% | N/N | Art. 28, § 1º |
| 515001 | 515 | Operações, sujeitas a diferimento, com insumos agropecuários e aquícolas (Anexo IX) | Diferimento com redução de alíquota | 60% | 60% | N/N | Art. 138, § 2º |
| 550001 | 550 | Exportações de bens materiais | Suspensão | 0% | 0% | N/N | Art. 82 |
| 550002 | 550 | Regime de Trânsito | Suspensão | 0% | 0% | N/N | Art. 84 |
| 550003 | 550 | Regimes de Depósito (art. 85) | Suspensão | 0% | 0% | N/N | Art. 85 |
| 550004 | 550 | Regimes de Depósito (art. 87) | Suspensão | 0% | 0% | N/N | Art. 87 |
| 550005 | 550 | Regimes de Depósito (art. 87, Parágrafo único) | Suspensão | 0% | 0% | N/N | Art. 87, parágrafo único |
| 550006 | 550 | Regimes de Permanência Temporária com suspensão total | Suspensão | 0% | 0% | N/N | Art. 88 |
| 550007 | 550 | Regimes de Aperfeiçoamento (Recof) | Suspensão | 0% | 0% | N/N | Art. 90 |
| 550008 | 550 | Importação de bens para o Regime de Repetro-Temporário | Suspensão | 0% | 0% | N/N | Art. 93, I |
| 550009 | 550 | GNL-Temporário | Suspensão | 0% | 0% | N/N | Art. 93, II |
| 550010 | 550 | Repetro-Permanente | Suspensão | 0% | 0% | N/N | Art. 93, III |
| 550011 | 550 | Repetro-Industrialização | Suspensão | 0% | 0% | N/N | Art. 93, IV e Art. 93, § 4º |
| 550012 | 550 | Repetro-Nacional | Suspensão | 0% | 0% | N/N | Art. 93, V |
| 550013 | 550 | Repetro-Entreposto | Suspensão | 0% | 0% | N/N | Art. 93, VI |
| 550014 | 550 | Zona de Processamento de Exportação | Suspensão | 0% | 0% | N/N | Arts. 99 e 100 |
| 550015 | 550 | Regime Tributário para Incentivo à Modernização e à Ampliação da Estrutura Portuária | Suspensão | 0% | 0% | N/N | Art. 105 |
| 550016 | 550 | Regime Especial de Incentivos para o Desenvolvimento da Infraestrutura | Suspensão | 0% | 0% | N/N | Art. 106 |
| 550017 | 550 | Regime Tributário para Incentivo à Atividade Naval - Renaval (Art. 107, I) | Suspensão | 0% | 0% | N/N | Art. 107 |
| 550018 | 550 | Desoneração da aquisição de bens de capital | Suspensão | 0% | 0% | N/N | Art. 109 |
| 550019 | 550 | Importação de bem material por indústria incentivada para utilização na ZFM | Suspensão | 0% | 0% | N/N | Art. 443 |
| 550020 | 550 | Áreas de livre comércio | Suspensão | 0% | 0% | N/N | Art. 461 |
| 550021 | 550 | Industrialização destinada a exportações | Suspensão | 0% | 0% | N/N | Art. 82, § 11 |
| 550022 | 550 | Regime Especial de Incentivos para a Produção de Hidrogênio de Baixa Emissão de Carbono (Rehidro) | Suspensão | 0% | 0% | N/N | Art. 106, § 7º |
| 550023 | 550 | Operações com hidrocarbonetos líquidos derivados de petróleo não combustíveis ou de gás natural, inclusive... | Suspensão em operações com hidrocarbonetos líquidos | 0% | 0% | N/N | Art. 172, § 2º |
| 550024 | 550 | Regime Tributário para Incentivo à Atividade Naval - Renaval (Art. 107, II) | Suspensão | 0% | 0% | N/N | Art. 107, II |
| 550025 | 550 | Regime Tributário para Incentivo à Atividade Naval - Renaval (Art. 107, III) | Suspensão | 0% | 0% | N/N | Art. 107, III |
| 550026 | 550 | Regimes de admissão temporária com suspensão total do pagamento dos tributos (ZFM) | Suspensão | 0% | 0% | N/N | Art. 89, § 3º, II |
| 550027 | 550 | Regimes de Aperfeiçoamento (Drawback) | Suspensão | 0% | 0% | N/N | Art. 90 |
| 550028 | 550 | Regimes de Aperfeiçoamento (Admissão temporária) | Suspensão | 0% | 0% | N/N | Art. 90 |
| 550029 | 550 | Zona de Processamento de Exportação | Suspensão | 0% | 0% | N/N | Art. 102 |
| 620001 | 620 | Tributação monofásica sobre combustíveis | Tributação monofásica sobre combustíveis | 0% | 0% | S/S | Art. 172 |
| 620002 | 620 | Tributação monofásica com responsabilidade pela retenção sobre combustíveis | Tributação monofásica com responsabilidade pela retenção sobre combustíveis | 0% | 0% | S/S | Art. 178 |
| 620003 | 620 | Tributação monofásica com responsabilidade de retenção de tributos por terceiros | Tributação monofásica com tributos retidos por responsabilidade sobre combustíveis | 0% | 0% | S/S | Art. 178 |
| 620004 | 620 | Tributação monofásica sobre mistura de EAC com gasolina A em percentual superior ao obrigatório | Tributação monofásica sobre mistura de EAC com gasolina A em percentual superior ao obrigatório | 0% | 0% | S/S | Art. 179, II, a |
| 620005 | 620 | Tributação monofásica sobre mistura de EAC com gasolina A em percentual inferior ao obrigatório | Tributação monofásica sobre mistura de EAC com gasolina A em percentual inferior ao obrigatório | 0% | 0% | S/S | Art. 179, II, b |
| 620006 | 620 | Tributação monofásica sobre combustíveis cobrada anteriormente | Tributação monofásica sobre combustíveis cobrada anteriormente | 0% | 0% | S/S | Art. 180 |
| 620007 | 620 | Perecimento, deteriorização, roubo, furto ou extravio no regime monofásico | Tributação monofásica sem alíquota | 0% | 0% | S/S | Art. 47, § 6º  |
| 800001 | 800 | Fusão, cisão ou incorporação | Transferência de crédito | 0% | 0% | S/S | Art. 55 |
| 800002 | 800 | Transferência de crédito do associado, inclusive as cooperativas singulares | Transferência de crédito | 0% | 0% | S/S | Art. 272 |
| 810001 | 810 | Crédito presumido de IBS sobre o valor apurado nos fornecimentos a partir da ZFM | Ajuste de IBS na ZFM | 0% | 0% | S/S | Art. 450 |
| 811001 | 811 | Anulação de Crédito por Saídas Imunes/Isentas | Ajustes | 0% | 0% | N/N | Art. 51 |
| 811002 | 811 | Débitos de notas fiscais não processadas na apuração | Ajustes | 0% | 0% | N/N | Art. 45 |
| 811003 | 811 | Desenquadramento do Simples Nacional | Ajustes | 0% | 0% | N/N | Art. 41 |
| 820001 | 820 | Documento com informações de fornecimento de serviços de planos de assistência à saúde elencados no art. 23... | Tributação em documento específico | 0% | 0% | S/S | Art. 234 |
| 820002 | 820 | Documento com informações de fornecimento de serviços de planos de assistência funerária | Tributação em documento específico | 0% | 0% | S/S | Art. 236 |
| 820003 | 820 | Documento com informações de fornecimento de serviços de planos de assistência à saúde de animais domésticos | Tributação em documento específico | 0% | 0% | S/S | Art. 243 |
| 820004 | 820 | Documento com informações de prestação de serviços de consursos de prognósticos | Tributação em documento específico | 0% | 0% | S/S | Art. 248 |
| 820005 | 820 | Documento com informações de alienação de bens imóveis | Tributação em documento específico | 0% | 0% | S/S | Art. 254, § 1º |
| 820006 | 820 | Documento com informações de fornecimento de serviços de exploração de via | Tributação em documento específico | 0% | 0% | S/S | Art. 11, VIII |
| 820007 | 820 | Documento com informações de fornecimento de serviços financeiros | Tributação em documento específico | 0% | 0% | N/N | Art. 181 |
| 820008 | 820 | Documento com informações de fornecimento de serviço continuado, mas com tributação realizada em fatura ant... | Tributação em documento específico | 0% | 0% | N/N | Art. 10, § 3º |
| 820009 | 820 | Fornecimentos declarados e tributados em outro documento | Tributação em documento específico | 0% | 0% | N/N | Art. 60 |
| 830001 | 830 | Documento com exclusão da BC da CBS e do IBS de energia elétrica fornecida pela distribuidora à UC | Exclusão de base de cálculo | 0% | 0% | S/S | Art 28, parágrafos 3° e 4° |

---

*Método de Cálculo da Reforma v11.0*
