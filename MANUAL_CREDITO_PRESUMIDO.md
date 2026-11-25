# MANUAL DE CÁLCULO — CRÉDITO PRESUMIDO · TTD/SC (v11.1)
### Referência técnica — fórmulas extraídas da planilha de apuração

---

## QUANDO ACIONAR ESTE MANUAL

Acionar sempre que o usuário solicitar:

- Cálculo de crédito presumido
- Apuração de ICMS com TTD
- Carga efetiva de ICMS sob regime especial catarinense
- Cálculo de Fundo Social / FUMDES
- Comparação entre apuração normal e apuração com crédito presumido

Este manual **não** substitui o Manual de Cálculo Tributário. Quando a análise
envolver comparação de regimes (Lucro Real × Presumido × Simples), usar os dois:
este para o ICMS com TTD, o outro para os demais tributos.

---

## CONCEITO

O crédito presumido substitui a apuração normal do ICMS por um percentual fixo
aplicado sobre o débito. O resultado é uma carga efetiva constante,
independentemente da alíquota da operação.

```
ICMS Débito        = Valor da Operação × Alíquota
Crédito Presumido  = ICMS Débito × % de Crédito do TTD
ICMS a Recolher    = ICMS Débito − Crédito Presumido
Carga Efetiva      = ICMS a Recolher / Valor da Operação
```

O percentual de crédito varia por alíquota justamente para que a carga efetiva
permaneça igual em todas elas.

---

## DADOS NECESSÁRIOS

Antes de calcular, obter:

- Modalidade do TTD (E-Commerce / Têxtil / Reciclado)
- Valor das operações **separado por alíquota** (4%, 7%, 12%, 17%)
- Crédito de entradas do período
- Devoluções, separadas por alíquota (se houver)
- Vendas não contempladas pelo TTD (se houver)
- Compras de fornecedor do Simples Nacional (se houver)
- Créditos específicos: energia elétrica, ativo imobilizado (se houver)

Nunca assumir alíquota não informada. Nunca somar operações de alíquotas
diferentes antes de aplicar o percentual de crédito.

---

## PARTE I — TTD E-COMMERCE

### 1. Percentuais e carga efetiva

| Alíquota | % Crédito Presumido | Carga Efetiva ICMS |
|----------|--------------------|--------------------|
| 4% | 75,00% | 1,00% |
| 7% | 71,43% | 2,00% |
| 12% | 83,33% | 2,00% |

Somando o Fundo Social de 0,4% sobre a base das vendas:

| Alíquota | ICMS | Fundo Social | Carga Total |
|----------|------|-------------|-------------|
| 4% | 1,00% | 0,40% | 1,40% |
| 7% | 2,00% | 0,40% | 2,40% |
| 12% | 2,00% | 0,40% | 2,40% |

### 2. Apuração por alíquota

```
Para cada faixa de alíquota:
  BC ICMS           = Valor da Venda
  ICMS Débito       = BC ICMS × Alíquota
  Crédito Presumido = ICMS Débito × % da faixa
  ICMS a Recolher   = ICMS Débito − Crédito Presumido

Totalizar as três faixas separadamente.
```

### 3. Devoluções

Aplicar a mesma estrutura sobre as devoluções, com os mesmos percentuais da
alíquota original da venda.

```
ICMS Presumido a Recolher = Σ ICMS a Recolher (vendas)
                          − Σ ICMS a Recolher (devoluções)
```

Só deduzir devoluções quando o usuário confirmar que devem ser consideradas
no período. Sem confirmação, apurar apenas sobre as vendas.

### 4. Estorno proporcional de crédito

Quando houver vendas não contempladas pelo TTD:

```
Total de Vendas       = Vendas Normais + Vendas NC
Proporção Normais     = Vendas Normais / Total de Vendas
Crédito Proporcional  = Crédito de Entradas × Proporção Normais
Estorno do Período    = Crédito de Entradas − Crédito Proporcional
```

O Estorno do Período equivale ao crédito de entradas na proporção das vendas NC.
Esse valor entra no cálculo dos fundos (item 5) e na escrituração como estorno.

### 5. Fundo Social e FUMDES — E-Commerce

Esta é a parte que mais gera erro. Há duas bases concorrentes:

```
Base FSOC   = BC das Vendas × 0,4%
Total FSOC  = Crédito Presumido × 4,5%   (2,5% Fundo Social + 2% FUMDES)
```

**Regra de escolha:**

| Condição | Ação |
|----------|------|
| Total FSOC **menor** que Base FSOC | Remover o Estorno do Período do cálculo dos fundos e usar **Base FSOC** |
| Total FSOC **maior** que Base FSOC | Adicionar o Estorno do Período ao cálculo dos fundos e usar **Total FSOC** |

**Fórmulas implementadas na planilha:**

```
BC Fundos     = Crédito Presumido − Estorno do Período
FUMDES        = BC Fundos × 2%              (se BC Fundos ≥ 0; senão zero)
Fundo Social  = Base FSOC − FUMDES
```

Quando houver compras de fornecedor optante pelo Simples Nacional:

```
Fundo Social Adicional = Compras do Simples × 2,5%
Fundo Social Total     = Fundo Social + Fundo Social Adicional
```

> **Alerta obrigatório.** A planilha de referência contém um seletor manual que
> define qual das duas bases é usada. No exemplo gravado, Total FSOC era maior
> que Base FSOC, mas a fórmula aplicada seguiu a Base FSOC. Antes de fechar o
> cálculo, confirmar com o usuário qual base vale para o período. A diferença
> altera diretamente o valor recolhido.

### 6. Consolidação — E-Commerce

```
Total a Recolher = ICMS Presumido
                 + Fundo Social
                 + FUMDES
```

---

## PARTE II — TTD TÊXTIL

### 1. Percentuais e carga efetiva

| Alíquota | % Crédito Presumido | Carga Efetiva ICMS |
|----------|--------------------|--------------------|
| 4% | 25,00% | 3,00% |
| 7% | 57,14% | 3,00% |
| 12% | 75,00% | 3,00% |
| 17% | 82,35% | 3,00% |

Carga efetiva constante de 3,00% em todas as alíquotas.

### 2. Apuração

```
ICMS Débito Total      = Σ (Valor da Operação × Alíquota)
Crédito Presumido      = Σ (ICMS Débito da faixa × % da faixa)
Crédito de Entradas    = valor informado

ICMS a Pagar = ICMS Débito Total − Crédito de Entradas − Crédito Presumido
```

### 3. Fundo Social e FUMDES — Têxtil

```
BC Fundos     = Crédito Presumido − Crédito de Entradas

Fundo Social  = BC Fundos × 2,5%
FUMDES        = BC Fundos × 2,0%
Total Fundos  = BC Fundos × 4,5%
```

### 4. Condições de fruição

Verificar antes de aplicar o benefício:

- Uso de no mínimo **85%** de matéria-prima produzida em território nacional.
  A parcela importada, se houver, deve entrar por portos ou aeroportos de SC,
  por estabelecimento inscrito no CCICMS-SC.
- No mínimo **90%** do processo de industrialização — incluindo industrialização
  por encomenda — ocorrendo em território catarinense.
  Alternativa: no mínimo **60%**, com reinvestimento do valor do benefício em
  modernização, readequação ou expansão do parque fabril, ou em pesquisa e
  desenvolvimento de novos produtos.

Se o usuário não confirmar esses percentuais, calcular com ressalva explícita.

### 5. Consolidação — Têxtil

```
Total a Recolher = ICMS a Pagar + Fundo Social + FUMDES
```

---

## PARTE III — TTD RECICLADO

### 1. Percentuais e carga efetiva

| Alíquota | % Crédito Presumido | Carga Efetiva ICMS |
|----------|--------------------|--------------------|
| 7% | 39,285% | 4,25% |
| 12% | 64,583% | 4,25% |
| 17% | 75,000% | 4,25% |

Carga efetiva constante de 4,25% em todas as alíquotas.

### 2. Apuração das saídas

```
ICMS Débito Total   = Σ (Valor da Operação × Alíquota)
Crédito Presumido   = Σ (ICMS Débito da faixa × % da faixa)
Crédito de Entradas = valor informado

ICMS a Pagar = ICMS Débito Total − Crédito de Entradas − Crédito Presumido
```

### 3. Devoluções

```
Para cada faixa de alíquota da devolução:
  ICMS Devolução            = Valor × Alíquota
  Crédito Presumido Devol.  = ICMS Devolução × % da faixa

ICMS Devolução Líquido        = Σ ICMS Devolução − Σ Crédito Presumido Devol.
Crédito Presumido a Estornar  = Σ ICMS Devolução − ICMS Devolução Líquido
```

### 4. Créditos específicos

```
Crédito de Energia = Base de Energia × 17%
```

Aplicar somente quando o usuário informar a base de energia elétrica creditável.

### 5. ICMS Presumido final

```
ICMS Presumido = ICMS Débito Total
               − Crédito Presumido
               − Crédito de Energia
               − ICMS Devolução Líquido
```

### 6. Fundo Social e FUMDES — Reciclado

```
BC Fundos = (Crédito Presumido − Crédito de Entradas)
          − Crédito Presumido a Estornar (devoluções)

Fundo Social  = BC Fundos × 2,5%
FUMDES        = BC Fundos × 2,0%
Total Fundos  = BC Fundos × 4,5%
```

### 7. Consolidação — Reciclado

```
Total a Recolher = ICMS Presumido + Fundo Social + FUMDES
```

---

## QUADRO COMPARATIVO DAS MODALIDADES

| Item | E-Commerce | Têxtil | Reciclado |
|------|-----------|--------|-----------|
| Alíquotas cobertas | 4%, 7%, 12% | 4%, 7%, 12%, 17% | 7%, 12%, 17% |
| Carga efetiva ICMS | 1% (4%) / 2% (7% e 12%) | 3,00% | 4,25% |
| Base dos fundos | Crédito Presumido − Estorno, com piso de 0,4% das vendas | Crédito Presumido − Crédito Entradas | Crédito Presumido − Crédito Entradas − Estorno Devoluções |
| Fundo Social | Base FSOC − FUMDES | 2,5% da BC Fundos | 2,5% da BC Fundos |
| FUMDES | 2% da BC Fundos | 2,0% da BC Fundos | 2,0% da BC Fundos |
| Estorno proporcional | Sim, por vendas NC | Não previsto na planilha | Não previsto na planilha |
| Crédito de energia | Não previsto na planilha | Não previsto na planilha | Sim, 17% da base |

---

## ESTRUTURA DA ENTREGA

Ao apresentar o cálculo, sempre demonstrar:

1. **Memória por alíquota** — valor da operação, ICMS débito, % de crédito,
   crédito presumido e ICMS a recolher, linha a linha
2. **Consolidação** — totais de débito, crédito presumido e ICMS a recolher
3. **Carga efetiva** — em R$ e em % sobre o faturamento
4. **Fundos** — base utilizada, Fundo Social, FUMDES e total
5. **Total a recolher** — ICMS + fundos
6. **Comparativo com a apuração normal** — quanto o TTD economiza

Quando houver estorno, devoluções ou crédito de energia, demonstrar cada um
em linha separada. Nunca embutir no total sem memória de cálculo.

---

## VALIDAÇÕES OBRIGATÓRIAS

- Alíquotas informadas por faixa, sem consolidação prévia
- Modalidade do TTD confirmada
- Base dos fundos definida (crítico no E-Commerce)
- Devoluções: confirmar se entram no período
- Vendas NC: confirmar existência antes de calcular estorno
- Compras do Simples: confirmar antes de aplicar 2,5% adicional
- Crédito de energia: só aplicar se a base for informada
- Conferir que a carga efetiva bate com o percentual teórico da modalidade;
  divergência indica erro de classificação por alíquota

---

## ALERTAS RECORRENTES

- **Alíquota errada muda tudo.** O percentual de crédito é atrelado à alíquota.
  Classificar uma venda de 4% como 12% distorce o resultado.
- **Fundos não são opcionais.** Fundo Social e FUMDES compõem o custo do TTD.
  Comparar TTD × apuração normal sem incluí-los superestima a economia.
- **A carga efetiva é o teste rápido.** Se o ICMS a recolher dividido pelo
  faturamento não bater com o percentual da modalidade, há erro na apuração.
- **Base dos fundos no E-Commerce exige confirmação.** As duas bases produzem
  valores diferentes e a escolha é do contribuinte conforme a regra de comparação.

---

*Manual de Crédito Presumido v11.1 — TTD E-Commerce, Têxtil e Reciclado*
*Fórmulas extraídas da planilha Apuração_Crédito_Presumido.xlsx*
