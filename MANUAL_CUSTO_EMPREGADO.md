# MANUAL DE CÁLCULO — CUSTO DE EMPREGADO E FOLHA (v10.0)
### Referência técnica — fórmulas extraídas da planilha Custo_Empregado.xlsx

---

## QUANDO ACIONAR ESTE MANUAL

Acionar sempre que o usuário solicitar:

- Custo efetivo de um empregado para a empresa
- Simulação de contratação
- Folha de pagamento de empregado (proventos, descontos, líquido)
- Comparação de custo de pessoal entre regime normal e Simples Nacional
- Cálculo de INSS ou IRRF sobre salário
- Provisões trabalhistas (férias, 13º, aviso prévio, multa FGTS)

Este manual trata de **empregados CLT**. Pró-labore de sócio segue o Manual de
Cálculo Tributário.

---

## PRINCÍPIO

O custo de um empregado tem duas camadas:

1. **Desembolso mensal** — sai do caixa todo mês
2. **Provisão** — não sai do caixa agora, mas será devida (férias, 13º, rescisão)

Ignorar a segunda camada subestima o custo real em cerca de 30%.

A diferença entre regime normal e Simples Nacional está em um único item:
o INSS patronal. No Simples ele está dentro do DAS; no regime normal é recolhido
à parte sobre a folha.

---

## DADOS NECESSÁRIOS

| Campo | Observação |
|-------|-----------|
| Salário base | Obrigatório |
| Comissão, hora extra, insalubridade e adicionais | Integram a base de INSS, FGTS e IR |
| Auxílio alimentação | Sem tributação |
| Plano de saúde | Sem tributação |
| Outros benefícios | Sem tributação |
| Prêmio | Tributação apenas de IR |
| Número de dependentes | Para dedução de IR |
| RAT | Conforme CNAE da empresa |
| FAP | Multiplicador do RAT |
| Percentual de Terceiros | Conforme enquadramento |
| INSS Patronal | 20% no regime normal |
| Regime tributário | Define se há INSS patronal |

Nunca assumir RAT, FAP ou Terceiros. São específicos da empresa.

---

## PARTE I — PERCENTUAL PATRONAL

```
Total Percentual = (RAT × FAP) + Terceiros + INSS Patronal
```

Exemplo com RAT 2%, FAP 1,1818, Terceiros 5,8% e INSS Patronal 20%:

```
(0,02 × 1,1818) + 0,058 + 0,20 = 0,023636 + 0,258 = 0,281636  →  28,1636%
```

**Regime normal (Lucro Real e Lucro Presumido):** aplicar o Total Percentual.

**Simples Nacional:** Total Percentual = **zero**. A contribuição patronal está
embutida no DAS nos Anexos I, II, III e V. No Anexo IV a CPP fica fora do DAS e
deve ser apurada em separado.

---

## PARTE II — CUSTO PARA A EMPRESA

### Base de incidência

Apenas **Salário Base + Comissão/HE/Adicionais** compõem a base de FGTS e INSS.

Auxílio alimentação, plano de saúde, outros benefícios e prêmio entram no custo,
mas ficam fora dessa base.

```
Base Encargos = Salário Base + Comissão/HE/Adicionais
```

### Bloco 1 — Desembolso mensal

```
Salário Base
+ Comissão / Hora Extra / Insalubridade / Outros
+ Auxílio Alimentação
+ Plano de Saúde
+ Outros Benefícios
+ Prêmio
+ FGTS Salário            = Base Encargos × 8%
+ INSS + SAT + Terceiros  = Base Encargos × Total Percentual
──────────────────────────────────────────────────────────
= Subtotal Caixa
```

### Bloco 2 — Provisões

```
Férias 1/12               = Base Encargos / 12
Adicional 1/3 de Férias   = Férias 1/12 / 3
FGTS Férias + Adicional   = (Férias + Adicional) × 8%
13º Salário 1/12          = Base Encargos / 12
FGTS 13º Salário          = 13º 1/12 × 8%
Aviso Prévio 1/12         = Base Encargos / 12
FGTS Aviso Prévio         = Aviso Prévio 1/12 × 8%
Multa FGTS 1/12           = (FGTS Salário + FGTS Férias + FGTS 13º
                             + FGTS Aviso) × 40%
INSS sobre Provisões      = (Férias + Adicional 1/3 + 13º) × Total Percentual
──────────────────────────────────────────────────────────
= Subtotal Provisão
```

> O INSS sobre provisões incide sobre férias, adicional de 1/3 e 13º.
> Aviso prévio indenizado fica fora dessa base.

### Custo Efetivo Total

```
Custo Efetivo Total = Subtotal Caixa + Subtotal Provisão
```

### Comparativo entre regimes

Montar as duas colunas lado a lado. A única linha que difere é
`INSS + SAT + Terceiros` (no caixa e nas provisões).

```
Diferença de custo = Custo Regime Normal − Custo Simples Nacional
                   = (Base Encargos + Férias + Adicional + 13º) × Total Percentual
```

---

## PARTE III — FOLHA DO EMPREGADO

### 1. INSS — desconto progressivo por decomposição

Base: `Salário Base + Comissão/HE/Adicionais`. Prêmio não integra.

| Faixa | Teto da faixa | Taxa |
|-------|--------------|------|
| 1 | R$ 1.621,00 | 7,5% |
| 2 | R$ 2.902,84 | 9,0% |
| 3 | R$ 4.354,27 | 12,0% |
| 4 | R$ 8.475,55 | 14,0% |

O cálculo é por decomposição: cada faixa tributa apenas a parcela que cai
dentro dela, não o valor total.

```
Para cada faixa n:
  Parcela = MIN(Base, Teto_n) − Teto_(n-1)
  Se Parcela ≤ 0 → zero
  Imposto_n = ROUND(Parcela × Taxa_n, 2)

INSS Total = Σ Imposto_n
```

Teto de contribuição: base máxima R$ 8.475,55 → INSS máximo **R$ 988,10**.

> Arredondar **por faixa**, meio para cima, antes de somar. Arredondar só no
> total, ou usar arredondamento bancário, gera divergência de centavos contra
> a folha oficial.

```
Alíquota Efetiva = INSS Total / Base
```

### 2. IRRF — apurar pelos dois métodos e reter o menor

**Camada 1 — Isenção e redutor (sobre o salário bruto):**

| Base de Cálculo | Alíquota | Dedução |
|-----------------|----------|---------|
| Até R$ 5.000,00 | 0,00% | — |
| De R$ 5.000,01 até R$ 7.350,00 | 27,50% | R$ 978,62 |

Esta camada não é uma faixa de cálculo direto. Os dois parâmetros — o teto de
R$ 7.350,00 e a dedução de R$ 978,62 — definem o **redutor** aplicado ao imposto
apurado na Camada 2:

```
Redutor = 978,62 − (0,133145 × Salário Bruto)

onde 0,133145 = 978,62 / 7.350
```

O redutor vale R$ 312,90 no bruto de R$ 5.000,00 e cai linearmente até zero no
bruto de R$ 7.350,00. Acima de R$ 7.350,00 não há redutor.

> Aplicar `Base × 27,5% − 978,62` como faixa direta produz R$ 396,38 de imposto
> em uma base de R$ 5.000,00, quebrando a isenção. A dedução de R$ 978,62 só
> funciona na forma de redutor.

**Camada 2 — Tabela progressiva (comum aos dois métodos):**

| Faixa | De | Até | Taxa | Dedução |
|-------|-----|-----|------|---------|
| 1 | 0 | R$ 2.428,80 | — | — |
| 2 | R$ 2.428,81 | R$ 2.826,65 | 7,5% | R$ 182,16 |
| 3 | R$ 2.826,66 | R$ 3.751,05 | 15,0% | R$ 394,16 |
| 4 | R$ 3.751,06 | R$ 4.664,68 | 22,5% | R$ 675,49 |
| 5 | Acima de R$ 4.664,68 | — | 27,5% | R$ 908,73 |

**Método 1 — Descontos Legais:**

```
Dedução por Dependente = Nº Dependentes × R$ 189,59
Base IR = (Salário + Comissão + Prêmio) − INSS − Dedução por Dependente
```

**Método 2 — Desconto Simplificado:**

```
Dedução Simplificada = R$ 607,20
Base IR = (Salário + Comissão + Prêmio) − R$ 607,20
```

**Aplicação da tabela (para ambos):**

```
IR Bruto = (Base IR × Taxa da faixa) − Dedução da faixa
```

**Aplicação do redutor (Camada 1):**

```
Se Salário Bruto < R$ 5.000,00              →  IR = 0

Se 5.000,00 ≤ Salário Bruto ≤ 7.350,00:
   Redutor = 978,62 − (0,133145 × Salário Bruto)
   IR = MAX(0; IR Bruto − Redutor)

Se Salário Bruto > R$ 7.350,00              →  IR = IR Bruto (sem redutor)
```

O redutor incide sobre o **salário bruto**, não sobre a base de IR já líquida
de INSS e dependentes.

> **Piso obrigatório em zero.** O redutor é limitado ao valor do imposto e nunca
> gera crédito. Sem a trava, salário na faixa intermediária com vários
> dependentes produz IRRF negativo: R$ 5.500,00 com 5 dependentes dá IR bruto
> de R$ 220,13 contra redutor de R$ 246,32 — resultado −R$ 26,19.

**Progressão resultante:**

| Salário Bruto | Base (simplificado) | IR Bruto | Redutor | IRRF |
|--------------|--------------------|---------|---------|------|
| R$ 5.000,00 | R$ 4.392,80 | R$ 312,89 | R$ 312,90 | R$ 0,00 |
| R$ 5.500,00 | R$ 4.892,80 | R$ 436,79 | R$ 246,32 | R$ 190,47 |
| R$ 6.000,00 | R$ 5.392,80 | R$ 574,29 | R$ 179,75 | R$ 394,54 |
| R$ 7.000,00 | R$ 6.392,80 | R$ 849,29 | R$ 46,60 | R$ 802,68 |
| R$ 7.350,00 | R$ 6.742,80 | R$ 945,54 | R$ 0,00 | R$ 945,54 |

**Escolha e retenção:**

```
IRRF Devido = MENOR(Método 1; Método 2)
Se IRRF Devido < R$ 10,00  →  não reter
```

### 3. Composição da folha

```
Proventos = Salário Base
          + Comissão / HE / Adicionais
          + Auxílio Alimentação
          + Plano de Saúde
          + Outros Benefícios
          + Prêmio

Descontos = INSS + IRRF

Líquido a Receber = Proventos − Descontos
```

---

## EXEMPLO DE VALIDAÇÃO

Salário R$ 13.000,00, sem adicionais, sem dependentes.
RAT 2% · FAP 1,1818 · Terceiros 5,8% · INSS Patronal 20% → 28,1636%.

**Folha do empregado**

| Item | Valor |
|------|-------|
| Proventos | R$ 13.000,00 |
| INSS (teto) | R$ 988,10 |
| Base IR — Descontos Legais | R$ 12.011,90 |
| IR — Descontos Legais | R$ 2.394,54 |
| Base IR — Simplificado | R$ 12.392,80 |
| IR — Simplificado | R$ 2.499,29 |
| IRRF retido (menor) | R$ 2.394,54 |
| **Líquido** | **R$ 9.617,36** |

**Custo para a empresa**

| Item | Regime Normal | Simples Nacional |
|------|--------------|-----------------|
| Salário | R$ 13.000,00 | R$ 13.000,00 |
| FGTS Salário | R$ 1.040,00 | R$ 1.040,00 |
| INSS + SAT + Terceiros | R$ 3.661,27 | — |
| **Subtotal Caixa** | **R$ 17.701,27** | **R$ 14.040,00** |
| Férias 1/12 | R$ 1.083,33 | R$ 1.083,33 |
| Adicional 1/3 | R$ 361,11 | R$ 361,11 |
| FGTS Férias + 1/3 | R$ 115,56 | R$ 115,56 |
| 13º 1/12 | R$ 1.083,33 | R$ 1.083,33 |
| FGTS 13º | R$ 86,67 | R$ 86,67 |
| Aviso Prévio 1/12 | R$ 1.083,33 | R$ 1.083,33 |
| FGTS Aviso Prévio | R$ 86,67 | R$ 86,67 |
| Multa FGTS 1/12 | R$ 531,56 | R$ 531,56 |
| INSS sobre Provisões | R$ 711,91 | — |
| **Subtotal Provisão** | **R$ 5.143,47** | **R$ 4.431,56** |
| **Custo Efetivo Total** | **R$ 22.844,74** | **R$ 18.471,56** |

Diferença entre regimes: R$ 4.373,18 por mês — integralmente atribuível ao
INSS patronal.

Custo efetivo sobre o salário: 175,7% no regime normal, 142,1% no Simples.

---

## ESTRUTURA DA ENTREGA

1. **Parâmetros utilizados** — salário, adicionais, benefícios, RAT, FAP,
   Terceiros, regime
2. **Folha do empregado** — proventos, INSS, IRRF (com os dois métodos
   demonstrados), líquido
3. **Custo para a empresa** — bloco de caixa e bloco de provisão, separados
4. **Comparativo de regimes** — quando houver dúvida sobre enquadramento
5. **Custo efetivo sobre o salário** — em R$ e em %

Sempre demonstrar os dois métodos de IRRF e indicar qual foi retido.
Sempre separar desembolso de provisão — consolidar os dois em um número único
esconde a informação mais útil para o cliente.

---

## VALIDAÇÕES OBRIGATÓRIAS

- RAT, FAP e Terceiros informados pelo usuário, nunca assumidos
- Regime tributário definido antes de aplicar o percentual patronal
- Base de INSS e FGTS composta apenas por salário e adicionais tributáveis
- Prêmio incluído na base de IR e excluído da base de INSS
- Benefícios sem tributação fora das bases de encargo
- INSS conferido contra o teto de R$ 988,10
- IRRF apurado pelos dois métodos, retido o menor
- Anexo IV do Simples: apurar CPP em separado

---

## ALERTAS RECORRENTES

- **Provisão não é custo futuro, é custo presente.** Férias, 13º e rescisão
  já foram gerados no mês trabalhado. Apresentar apenas o desembolso mensal
  subestima o custo em cerca de 30%.
- **O teto do INSS achata a diferença entre salários altos.** Acima de
  R$ 8.475,55 o desconto do empregado congela, mas o custo patronal continua
  proporcional ao salário integral — não há teto do lado da empresa.
- **Benefício sem tributação reduz custo efetivo.** Deslocar remuneração para
  auxílio alimentação ou plano de saúde retira o valor das bases de INSS, FGTS
  e IR. Avaliar antes de propor aumento salarial.
- **A escolha do método de IRRF muda o líquido.** O desconto simplificado
  costuma vencer para quem tem poucos dependentes; os descontos legais vencem
  quando há vários dependentes ou INSS elevado.
- **Parâmetros de tabela têm validade.** Faixas de INSS, tabela de IR, valor
  por dependente e desconto simplificado mudam por ato normativo. Confirmar
  vigência antes de usar em proposta ao cliente.

---

*Manual de Custo de Empregado v10.0*
*Fórmulas extraídas da planilha Custo_Empregado.xlsx*
