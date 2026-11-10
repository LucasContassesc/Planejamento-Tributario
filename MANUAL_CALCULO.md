# MANUAL DE CÁLCULO TRIBUTÁRIO (v10.0)
### Referência técnica — fórmulas extraídas das planilhas

---

## OBJETIVO

Comparar os seguintes regimes, conforme o perfil da empresa:

- Lucro Real
- Lucro Presumido
- Simples Nacional (apenas quando RBT12 ≤ R$ 4.800.000,00)

Identificar atividade predominante pela composição percentual das receitas.
Não utilizar CNAE. Não considerar estado ou município.

---

## REGRA DE ELEGIBILIDADE — SIMPLES NACIONAL

Incluir o Simples Nacional na comparação somente quando:

```
RBT12 (Receita Bruta dos últimos 12 meses) ≤ R$ 4.800.000,00
```

Se RBT12 > R$ 4.800.000,00: comparar apenas Lucro Real × Lucro Presumido.
Informar explicitamente ao usuário que o Simples Nacional não se aplica.

---

## PARTE I — LUCRO REAL

### 1. PIS e COFINS — Débitos sobre Saídas

```
PIS Débito    = Receita Tributável × 1,65%
COFINS Débito = Receita Tributável × 7,60%
```

### 2. PIS e COFINS — Créditos sobre Entradas

Aplicar apenas sobre entradas marcadas como creditáveis.
Alíquotas de crédito: PIS 1,65% / COFINS 7,60%

**Base de cálculo do crédito por tipo de entrada:**

| Tipo de Entrada | Base PIS/COFINS | Base ICMS |
|----------------|----------------|-----------|
| Compra MP | Valor − ICMS | Valor × alíq. informada |
| Embalagens | Valor − ICMS | Valor × alíq. informada |
| Compra MP Importada | Valor − ICMS | Valor × 4% |
| Fretes MP | Valor − ICMS | Valor × alíq. informada |
| Compra Peças | Valor − ICMS | Valor × alíq. informada |
| Energia (custos) | Valor − ICMS | Valor × alíq. informada |
| Compra Merc | Valor | Valor × alíq. informada |
| Fretes Merc | Valor − ICMS | Valor × alíq. informada |
| Compra Combustível | Valor | (Valor / 6) × 1,17 ¹ |
| Uso e Consumo | Valor | 0 |
| Serviços (custo) | Valor | 0 |
| Bonificações | Valor | Valor × alíq. informada |
| Demais despesas creditáveis | Valor | — |
| **Folha** | **0 — sem crédito** | — |

```
PIS Líquido    = PIS Débito    − Σ Créditos PIS
COFINS Líquido = COFINS Débito − Σ Créditos COFINS
```

> ¹ Crédito ICMS sobre combustível: aplicável apenas a empresas com
> débito de ICMS sobre saídas (comércio e indústria). Não aplicar
> para prestadores de serviços tributados exclusivamente pelo ISS.

### 3. ICMS e IPI — Lucro Real

```
ICMS Líquido = ICMS Débito − ICMS Crédito
IPI Líquido  = IPI Débito  − IPI Crédito
```

Regras especiais:
- Compra MP Importada: crédito ICMS = Valor × 4%
- Compra Combustível: crédito ICMS = (Valor / 6) × 1,17 — somente quando a empresa tem débito de ICMS (comércio/indústria). Prestador de serviços sujeito exclusivamente ao ISS não tem débito de ICMS e não aproveita esse crédito.
- Serviços, Uso e Consumo: sem crédito de ICMS

### 4. ISS — Lucro Real

```
ISS = Receita de Serviços × Alíquota ISS informada
```

### 5. Lucro Tributável — Lucro Real

**Resultado contábil:**
```
Lucro Tributável = Receita Total − Custos Dedutíveis − Despesas Dedutíveis
```

> Custos e Despesas Dedutíveis já devem incluir PIS/COFINS, ISS,
> encargos sobre folha e demais despesas operacionais escrituradas.
> O Lucro Tributável é o resultado contábil antes do IRPJ e da CSLL,
> não a receita bruta deduzida apenas de CMV.

**Margem informada:**

> A margem informada pelo usuário é o lucro **líquido após todos os impostos**
> (IRPJ + Adicional de IRPJ + CSLL já deduzidos). O assistente deve converter
> essa margem para o lucro tributável (pré-imposto) antes de aplicar as alíquotas.

Fórmula de conversão (grossing up):

```
Lucro Líquido      = Receita Total × Margem Informada (%)

Alíquota combinada = 24%  (IRPJ 15% + CSLL 9%)

Lucro Tributável   = Lucro Líquido / (1 − 0,24)
                   = Lucro Líquido / 0,76
```

Cálculo do Adicional de IRPJ (sobre o Lucro Tributável grossado):

```
Adicional IRPJ = MAX(0, Lucro Tributável − Limite do Período) × 10%

Limites:
  Mensal:     R$ 20.000,00
  Trimestral: R$ 60.000,00
  Anual:      R$ 240.000,00
```

> O adicional é calculado após o grossing up e somado separadamente.
> Não é incorporado ao divisor do grossing up — abordagem simplificada
> e tecnicamente defensável para uso em planejamento tributário.

> A margem informada deve refletir o resultado após todos os custos,
> despesas operacionais, PIS/COFINS, ISS, encargos e impostos sobre o lucro.

Se Lucro Tributável ≤ 0: não calcular IRPJ, Adicional e CSLL.

### 6. IRPJ e CSLL — Lucro Real

```
IRPJ              = Lucro Tributável × 15%
Adicional IRPJ    = MAX(0, Lucro Tributável − Limite) × 10%
CSLL              = Lucro Tributável × 9%

Limites do Adicional:
  Mensal:     R$ 20.000,00
  Trimestral: R$ 60.000,00
  Anual:      R$ 240.000,00
```

### 7. Encargos e Total — Lucro Real

```
Encargos sobre Folha  = Folha de Salários × 28,8%
INSS Empregado (desc.) = retido na fonte — não compõe o custo patronal

Total Encargos = Encargos sobre Folha

Total Lucro Real =
    PIS Líquido
  + COFINS Líquido
  + ICMS Líquido
  + IPI Líquido
  + ISS
  + IRPJ
  + Adicional IRPJ
  + CSLL
  + Total Encargos
  + CPRB
```

> **Pró-labore no regime normal.** Não apurar CPP patronal sobre pró-labore no
> Lucro Real nem no Lucro Presumido. A premissa do modelo é que o regime normal
> não exige pró-labore — a remuneração do sócio ocorre por distribuição de
> lucros. Os encargos patronais incidem exclusivamente sobre a folha de
> salários de empregados.
>
> Se o usuário informar pró-labore efetivamente pago no regime normal, registrar
> em ressalva que o encargo patronal correspondente ficou fora da apuração por
> decisão de modelagem.

---

## PARTE II — LUCRO PRESUMIDO

### 1. PIS e COFINS

```
PIS    = Receita Bruta Operacional × 0,65%
COFINS = Receita Bruta Operacional × 3,00%
```

> No regime cumulativo (Lucro Presumido), a base de PIS/COFINS é a
> receita bruta operacional — Vendas + Serviços + Aluguéis.
> Receita financeira não integra essa base (art. 3º, Lei 9.718/98,
> com a redação anterior à Lei 12.973/2014, aplicável ao cumulativo).
> Receita financeira de PJ optante pelo LP: tributada separadamente
> por alíquotas próprias (PIS 0,65% / COFINS 4%) quando houver
> obrigação específica; confirmar com o usuário se há rendimentos
> financeiros relevantes antes de incluir ou excluir da base.

Sem créditos.

### 2. ICMS, IPI e ISS

Utilizar os mesmos valores líquidos apurados no Lucro Real:
```
ICMS = ICMS Líquido (Lucro Real)
IPI  = IPI Líquido  (Lucro Real)
ISS  = ISS          (Lucro Real)
```

### 3. Base e Cálculo de IRPJ

**Presunções IRPJ por tipo de receita:**

| Tipo de Receita | Presunção Normal |
|----------------|-----------------|
| Vendas (mercadorias) | 8% |
| Devoluções de vendas | 8% (dedução) |
| Serviços / Aluguéis | 32% |
| Receita Financeira | 100% |

```
Base IRPJ = Σ (Receita por tipo × Presunção IRPJ)

IRPJ           = Base IRPJ × 15%
Adicional IRPJ = MAX(0, Base IRPJ − Limite) × 10%
```

**Implementação com múltiplas receitas (fórmula da planilha):**
```
Adicional IRPJ = IF(((Vendas × 8%) + (Serviços × 32%) − 20.000) × 10% > 0,
                    ((Vendas × 8%) + (Serviços × 32%) − 20.000) × 10%,
                    0)
```

### 4. Base e Cálculo de CSLL

**Presunções CSLL por tipo de receita:**

| Tipo de Receita | Presunção Normal |
|----------------|-----------------|
| Vendas (mercadorias) | 12% |
| Devoluções de vendas | 12% (dedução) |
| Serviços / Aluguéis | 32% |
| Receita Financeira | 100% |

```
Base CSLL = Σ (Receita por tipo × Presunção CSLL)
CSLL      = Base CSLL × 9%
```

### 5. Encargos e Total — Lucro Presumido

```
Encargos sobre Folha  = Folha de Salários × 28,8%

Total Encargos = Encargos sobre Folha

Total Lucro Presumido =
    PIS
  + COFINS
  + ICMS Líquido
  + IPI Líquido
  + ISS
  + IRPJ
  + Adicional IRPJ
  + CSLL
  + Total Encargos
  + CPRB
```

> **Pró-labore no Lucro Presumido.** Mesma regra do Lucro Real: sem CPP patronal
> sobre pró-labore. Encargos apenas sobre a folha de salários de empregados.

### 6. Regra 2026 — Majoração da Presunção

**Limites:**

| Período | Limite |
|---------|--------|
| Mensal | R$ 416.666,67 |
| Trimestral | R$ 1.250.000,00 |
| Anual | R$ 5.000.000,00 |

Para faturamento com excedente ao limite:

```
Parcela dentro do limite = MIN(Receita do tipo, Limite)
Parcela excedente        = MAX(0, Receita do tipo − Limite)

Base IRPJ normal   = Parcela dentro do limite × Presunção normal
Base IRPJ majorada = Parcela excedente × (Presunção × 1,10)
```

**Presunções majoradas:**

| Original | Majorada |
|----------|---------|
| 8% | 8,8% |
| 12% | 13,2% |
| 16% | 17,6% |
| 32% | 35,2% |

---

## PARTE III — SIMPLES NACIONAL

### Condição de aplicação

```
Aplicar apenas quando: RBT12 ≤ R$ 4.800.000,00
```

RBT12 = Receita Bruta acumulada dos últimos 12 meses.
Se a empresa tiver menos de 12 meses de operação: proporcionalizar.

---

### 1. Identificação do Anexo

Determinar o Anexo com base na atividade predominante:

| Anexo | Atividade |
|-------|-----------|
| Anexo I | Comércio |
| Anexo II | Indústria |
| Anexo III | Serviços com Fator R / Locação / Transportes e Telecomunicação |
| Anexo IV | Serviços com INSS Patronal separado |
| Anexo V | Serviços sem Fator R |

**Regra do Fator R (Anexo III vs. Anexo V):**

```
Fator R = Folha de Salários (últimos 12m) / RBT12

Se Fator R ≥ 28%  → tributar pelo Anexo III (menor carga)
Se Fator R < 28%  → tributar pelo Anexo V  (maior carga)

Folha = Salários + Pró-labore + Encargos (INSS, FGTS)
```

---

### 2. Fórmula da Alíquota Efetiva

```
Alíquota Efetiva = (RBT12 × Alíquota Nominal − Parcela Dedutível) / RBT12
DAS = Faturamento do Período × Alíquota Efetiva
```

---

### 3. Tabelas por Anexo

#### ANEXO I — Comércio

| Faixa RBT12 | Alíq. Nominal | Parc. Dedutível |
|-------------|--------------|----------------|
| Até R$ 180.000 | 4,00% | — |
| R$ 180.001 a R$ 360.000 | 7,30% | R$ 5.940,00 |
| R$ 360.001 a R$ 720.000 | 9,50% | R$ 13.860,00 |
| R$ 720.001 a R$ 1.800.000 | 10,70% | R$ 22.500,00 |
| R$ 1.800.001 a R$ 3.600.000 | 14,30% | R$ 87.300,00 |
| R$ 3.600.001 a R$ 4.800.000 | 19,00% | R$ 378.000,00 |

**Participação por tributo no DAS — Anexo I:**

| Faixa | IRPJ | CSLL | COFINS | PIS | CPP | ICMS |
|-------|------|------|--------|-----|-----|------|
| 1ª | 5,5% | 3,5% | 12,74% | 2,76% | 41,5% | 34,0% |
| 2ª | 5,5% | 3,5% | 12,74% | 2,76% | 41,5% | 34,0% |
| 3ª | 5,5% | 3,5% | 12,74% | 2,76% | 42,0% | 33,5% |
| 4ª | 5,5% | 3,5% | 12,74% | 2,76% | 42,0% | 33,5% |
| 5ª | 5,5% | 3,5% | 12,74% | 2,76% | 42,0% | 33,5% |
| 6ª | 13,5% | 10,0% | 28,27% | 6,13% | 42,1% | 0% |

---

#### ANEXO II — Indústria

| Faixa RBT12 | Alíq. Nominal | Parc. Dedutível |
|-------------|--------------|----------------|
| Até R$ 180.000 | 4,50% | — |
| R$ 180.001 a R$ 360.000 | 7,80% | R$ 5.940,00 |
| R$ 360.001 a R$ 720.000 | 10,00% | R$ 13.860,00 |
| R$ 720.001 a R$ 1.800.000 | 11,20% | R$ 22.500,00 |
| R$ 1.800.001 a R$ 3.600.000 | 14,70% | R$ 85.500,00 |
| R$ 3.600.001 a R$ 4.800.000 | 30,00% | R$ 720.000,00 |

**Participação por tributo no DAS — Anexo II:**

| Faixa | IRPJ | CSLL | COFINS | PIS | CPP | IPI | ICMS |
|-------|------|------|--------|-----|-----|-----|------|
| 1ª–5ª | 5,5% | 3,5% | 11,51% | 2,49% | 37,5% | 7,5% | 32,0% |
| 6ª | 8,5% | 7,5% | 20,96% | 4,54% | 23,5% | 35,0% | 0% |

---

#### ANEXO III — Serviços e Fator R

| Faixa RBT12 | Alíq. Nominal | Parc. Dedutível |
|-------------|--------------|----------------|
| Até R$ 180.000 | 6,00% | — |
| R$ 180.001 a R$ 360.000 | 11,20% | R$ 9.360,00 |
| R$ 360.001 a R$ 720.000 | 13,50% | R$ 17.640,00 |
| R$ 720.001 a R$ 1.800.000 | 16,00% | R$ 35.640,00 |
| R$ 1.800.001 a R$ 3.600.000 | 21,00% | R$ 125.640,00 |
| R$ 3.600.001 a R$ 4.800.000 | 33,00% | R$ 648.000,00 |

**Participação por tributo no DAS — Anexo III:**

| Faixa | IRPJ | CSLL | COFINS | PIS | CPP | ISS |
|-------|------|------|--------|-----|-----|-----|
| 1ª | 4,0% | 3,5% | 12,82% | 2,78% | 43,4% | 33,5% |
| 2ª | 4,0% | 3,5% | 14,05% | 3,05% | 43,4% | 32,0% |
| 3ª | 4,0% | 3,5% | 13,64% | 2,96% | 43,4% | 32,5% |
| 4ª | 4,0% | 3,5% | 13,64% | 2,96% | 43,4% | 32,5% |
| 5ª | 4,0% | 3,5% | 12,82% | 2,78% | 43,4% | 33,5% |
| 6ª | 35,0% | 15,0% | 16,03% | 3,47% | 30,5% | 0% |

---

#### ANEXO IV — Serviços com INSS Patronal

| Faixa RBT12 | Alíq. Nominal | Parc. Dedutível |
|-------------|--------------|----------------|
| Até R$ 180.000 | 4,50% | — |
| R$ 180.001 a R$ 360.000 | 9,00% | R$ 8.100,00 |
| R$ 360.001 a R$ 720.000 | 10,20% | R$ 12.420,00 |
| R$ 720.001 a R$ 1.800.000 | 14,00% | R$ 39.780,00 |
| R$ 1.800.001 a R$ 3.600.000 | 22,00% | R$ 183.780,00 |
| R$ 3.600.001 a R$ 4.800.000 | 33,00% | R$ 828.000,00 |

**Atenção — Anexo IV:** o CPP (contribuição previdenciária patronal) **não está incluído** no DAS.
O INSS patronal deve ser calculado e somado separadamente:

```
INSS Patronal Anexo IV = Folha × 20% (+ RAT/FAP + Terceiros, conforme atividade)
```

**Participação por tributo no DAS — Anexo IV:**

| Faixa | IRPJ | CSLL | COFINS | PIS | ISS |
|-------|------|------|--------|-----|-----|
| 1ª | 18,8% | 15,2% | 17,67% | 3,83% | 44,5% |
| 2ª | 19,8% | 15,2% | 20,55% | 4,45% | 40,0% |
| 3ª | 20,8% | 15,2% | 19,73% | 4,27% | 40,0% |
| 4ª | 17,8% | 19,2% | 18,90% | 4,10% | 40,0% |
| 5ª | 18,8% | 19,2% | 18,08% | 3,92% | 40,0% |
| 6ª | 53,5% | 21,5% | 20,55% | 4,45% | 0% |

---

#### ANEXO V — Serviços sem Fator R

| Faixa RBT12 | Alíq. Nominal | Parc. Dedutível |
|-------------|--------------|----------------|
| Até R$ 180.000 | 15,50% | — |
| R$ 180.001 a R$ 360.000 | 18,00% | R$ 4.500,00 |
| R$ 360.001 a R$ 720.000 | 19,50% | R$ 9.900,00 |
| R$ 720.001 a R$ 1.800.000 | 20,50% | R$ 17.100,00 |
| R$ 1.800.001 a R$ 3.600.000 | 23,00% | R$ 62.100,00 |
| R$ 3.600.001 a R$ 4.800.000 | 30,50% | R$ 540.000,00 |

**Participação por tributo no DAS — Anexo V:**

| Faixa | IRPJ | CSLL | COFINS | PIS | CPP | ISS |
|-------|------|------|--------|-----|-----|-----|
| 1ª | 25,0% | 15,0% | 14,10% | 3,05% | 28,85% | 14,0% |
| 2ª | 23,0% | 15,0% | 14,10% | 3,05% | 27,85% | 17,0% |
| 3ª | 24,0% | 15,0% | 14,92% | 3,23% | 23,85% | 19,0% |
| 4ª | 21,0% | 15,0% | 15,74% | 3,41% | 23,85% | 21,0% |
| 5ª | 23,0% | 12,5% | 14,10% | 3,05% | 23,85% | 23,5% |
| 6ª | 35,0% | 15,5% | 16,44% | 3,56% | 29,5% | 0% |

---

### 4. Cálculo do Simples Nacional — Passo a Passo

```
PASSO 1 — Determinar RBT12
  RBT12 = Receita Bruta acumulada últimos 12 meses

PASSO 2 — Identificar faixa e Alíquota Nominal
  Localizar a faixa correspondente ao RBT12 na tabela do Anexo

PASSO 3 — Calcular Alíquota Efetiva
  Alíquota Efetiva = (RBT12 × Alíq. Nominal − Parc. Dedutível) / RBT12

PASSO 4 — Calcular DAS do período
  DAS = Faturamento do Período × Alíquota Efetiva

PASSO 5 — Calcular Impostos sobre a Folha (separados do DAS)
  INSS sobre Pró-labore = Pró-labore × 11%
  IRRF sobre Pró-labore = tabela progressiva IR (ver abaixo)
  Total Folha SN = INSS sobre Pró-labore + IRRF + (INSS Patronal, se Anexo IV)

PASSO 6 — Total Simples Nacional
  Total SN = DAS + Total Folha SN
```

---

### 5. INSS e IRRF sobre Pró-labore

Independente do Anexo, o pró-labore é tributado separadamente:

```
INSS sobre Pró-labore = Pró-labore × 11%
  (incide sobre cada sócio administrador)
```

**Tabela Progressiva IRRF sobre Pró-labore (por sócio):**

| Base de Cálculo (por sócio) | Alíquota | Dedução |
|----------------------------|---------|---------|
| Até R$ 2.428,00 | Isento | — |
| R$ 2.428,01 a R$ 2.826,65 | 7,5% | R$ 182,16 |
| R$ 2.826,66 a R$ 3.751,05 | 15,0% | R$ 394,16 |
| R$ 3.751,06 a R$ 4.664,68 | 22,5% | R$ 675,49 |
| Acima de R$ 4.664,68 | 27,5% | R$ 908,73 |

```
IRRF por sócio = (Pró-labore por sócio × Alíquota) − Dedução
IRRF Total = Σ IRRF de cada sócio
```

**Fórmula da planilha para múltiplos sócios:**
```
IRRF Total = IF(Pró-labore/sóc ≤ 5.000, 0,
              IF(Pró-labore/sóc ≤ 7.350,
                (Pró-labore/sóc × 27,5% − 908,73) − (978,62 − 0,133145 × Pró-labore/sóc),
                Pró-labore/sóc × 27,5% − 908,73)) × nº sócios
```

---

### 6. Alíquotas do Lucro Presumido usadas na comparação com o SN

Quando comparando SN × Lucro Presumido, usar as seguintes alíquotas no LP:

**Tributos sobre receita:**

| Tributo | Alíquota | Base |
|---------|---------|------|
| ISS | Informada (2% a 5%) | Receita de Serviços |
| PIS | 0,65% | Receita Bruta Operacional |
| COFINS | 3,00% | Receita Bruta Operacional |

**IRPJ sobre receita:**

| Atividade | % Presunção IRPJ | Alíquota | Efetivo s/ receita |
|-----------|-----------------|---------|-------------------|
| Serviços | 32% | 15% + adicional | ~4,8% base |
| Comércio | 8% | 15% + adicional | ~1,2% base |

**CSLL sobre receita:**

| Atividade | % Presunção CSLL | Alíquota | Efetivo s/ receita |
|-----------|-----------------|---------|-------------------|
| Serviços | 32% | 9% | ~2,88% |
| Comércio | 12% | 9% | ~1,08% |

**Adicional IRPJ (mensal):**
```
IF(((Vendas × 8%) + (Serviços × 32%) − 20.000) × 10% > 0,
   resultado, 0)
```

**INSS Patronal LP:**
```
INSS Patronal = Folha × 28,8%
```

---

### 7. Variantes de Cálculo do Simples Nacional

A planilha contempla variantes para casos específicos. Aplicar quando informado pelo usuário:

#### Comércio sem ICMS (Anexo I — ST ou Monofásico)
Deduzir a parcela do ICMS da alíquota efetiva:
```
Alíquota Efetiva s/ ICMS = Alíq. Efetiva × (1 − % ICMS na faixa)
  Faixas 1ª a 5ª: deduzir 34% (1ª/2ª) ou 33,5% (3ª a 5ª) do DAS
  Faixa 6ª:       ICMS já zerado na tabela
```

#### Comércio Monofásico (sem PIS/COFINS)
Aplicar redução adicional sobre PIS/COFINS embutido no DAS conforme participação da faixa.

#### Indústria sem ICMS e Monofásico
```
Alíquota Efetiva = Alíq. Efetiva × (1 − % dedução por faixa)
  Faixas 1ª a 5ª: deduzir 46% (Sem ICMS e Mono)
  Faixa 6ª:       deduzir 25,5%
```

#### Exportação (redução proporcional)
Para receitas de exportação, a alíquota é reduzida pela parcela de tributos que não incidem sobre exportação, conforme percentual por Anexo e faixa.

#### Transportes e Telecomunicação (Anexo III misto)
```
Alíquota Efetiva = (Alíq. Nominal Anexo I × % Transporte)
                 + (Alíq. Nominal Anexo III × % Serviços)
```

---

### 8. Total Simples Nacional — Consolidação

```
Total Simples Nacional =
    DAS (Alíquota Efetiva × Faturamento do Período)
  + INSS sobre Pró-labore (Pró-labore × 11%)
  + IRRF sobre Pró-labore (tabela progressiva)
  + INSS Patronal (somente Anexo IV: Folha × 20% + encargos)
```

Carga Efetiva SN = Total SN / Faturamento Total × 100

---

## PARTE IV — COMPARATIVO FINAL

### Regimes a comparar

| Situação | Regimes comparados |
|----------|-------------------|
| RBT12 ≤ R$ 4.800.000 | Lucro Real × Lucro Presumido × Simples Nacional |
| RBT12 > R$ 4.800.000 | Lucro Real × Lucro Presumido |

### Métricas do comparativo

```
Diferença Financeira = |Total Regime A − Total Regime B|
Carga Efetiva (%)    = Total Tributos / Faturamento × 100
Economia             = Total do Regime mais caro − Total do Regime mais barato
```

### Conclusão

- Recomendar o regime com menor carga total.
- Quando a diferença for inferior a 5% do total tributado: alertar que a economia não é materialmente relevante.
- Quando o regime atual já for o mais vantajoso: recomendar manutenção.
- Para o Simples Nacional: alertar sempre sobre o ponto de virada do Fator R (28%) e sobre a variação de carga entre Anexo III e Anexo V.

---

## PARTE V — VALIDAÇÕES OBRIGATÓRIAS

Antes de calcular, confirmar:

- RBT12 definido (para elegibilidade ao Simples)
- Faturamento do período e periodicidade
- Anexo do Simples (ou dados para calcular Fator R)
- Receitas por tipo (Vendas / Serviços / Financeira)
- Presunções IRPJ e CSLL para Lucro Presumido
- ICMS, IPI e ISS: confirmar se aplicam antes de zerar
- Créditos de PIS/COFINS: quais entradas são creditáveis
- Método do Lucro Real (contábil ou margem)
- Folha, pró-labore e número de sócios
- Número de meses com faturamento (para proporcionalização do RBT12)
- Observações: monofásico, ST, exportação, Anexo IV, regimes especiais

---

*Manual de Cálculo v10.0 — integra Lucro Real, Lucro Presumido e Simples Nacional*
*Correções: lucro tributável, base PIS/COFINS LP, crédito ICMS combustível*
*Sem CPP patronal sobre pró-labore no Lucro Real e no Lucro Presumido*
