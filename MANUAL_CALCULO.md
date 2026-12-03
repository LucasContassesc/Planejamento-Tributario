# MANUAL DE CÁLCULO TRIBUTÁRIO (v11.2)
### Referência técnica — fórmulas extraídas das planilhas

---

## OBJETIVO

Comparar os seguintes regimes, conforme o perfil da empresa:

- Lucro Real
- Lucro Presumido
- Simples Nacional (apenas quando RBT12 ≤ R$ 4.800.000,00)
- Simples Híbrido: Simples Nacional com CBS e IBS pelo regime regular (apenas quando o Simples se aplica)

Identificar atividade predominante pela composição percentual das receitas.
Não utilizar CNAE. Não considerar estado ou município.

---

## REGRA DA REFORMA TRIBUTÁRIA (regra-base de todo planejamento)

Todo planejamento é calculado pela reforma tributária do consumo (LC 214/2025).
Método oficial: `Reforma Tributaria/Reforma_Metodo_Calculo.md`, extraído das
calculadoras da Receita Federal. Ler esse arquivo em todo planejamento.

| Item | Regra |
|---|---|
| Ano-base do comparativo | 2027 |
| Projeção | 2027 a 2033, em aba própria (PARTE VI) |
| PIS e COFINS | Extintos a partir de 2027. Substituídos pela CBS |
| CBS 2027 | Alíquota de referência − 0,1 p.p. (art. 347). Padrão: 11,3% − 0,1 = **11,20%** |
| IBS 2027 | 0,05% estadual + 0,05% municipal = **0,10%** (art. 344) |
| ICMS e ISS | Mantidos em 2027. Reduzidos de 2029 a 2032 e extintos em 2033 |
| IPI | Mantido em 2027 pela alíquota da TIPI. Zero só para os produtos com alíquota inferior a 6,5% na TIPI de 31/12/2023 que tenham sido industrializados na ZFM em 2024 ou tenham projeto aprovado pelo CAS da Suframa entre 1º/1/2022 e a publicação da LC 214, conforme a lista do Poder Executivo (art. 454, caput e § 3º). Bens de TIC ficam fora da redução (§ 2º). IPI informado pelo usuário é mantido; zerar só com o produto confirmado na lista |
| Base da CBS e do IBS | Receita − ICMS − ISS (até 2032), sem a própria CBS/IBS (art. 12) |

Alíquota de referência da CBS de 11,3%: cálculo do TCU de 28/10/2026, pendente
de resolução do Senado até 15/12/2026. Confirmar no plano a alíquota vigente e
registrar como premissa. Alíquota informada pelo usuário prevalece.

Premissa de valores: receitas e entradas informadas sem CBS e IBS (valor da
operação). CBS e IBS são calculados por fora sobre a base. Dados históricos com
PIS/COFINS embutidos são usados como aproximação, com ressalva no relatório.

Redução por classificação: cada receita recebe a cClassTrib e o percentual de
redução da seção 9 do `Reforma_Metodo_Calculo.md` (0% quando tributação integral).

```
Alíquota efetiva CBS = CBS × (1 − Redução)
Alíquota efetiva IBS = IBS × (1 − Redução)
```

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

### 1. CBS e IBS — Débitos sobre Saídas

```
Base RG por receita = Receita − ICMS − ISS          (seção 2 do Reforma_Metodo_Calculo)
CBS Débito = Σ Base RG × CBS × (1 − Redução da receita)
IBS Débito = Σ Base RG × IBS × (1 − Redução da receita)
```

IPI fora da base. Imposto Seletivo, quando houver, soma na base (seção 1 do
`Reforma_Metodo_Calculo.md`). Receita financeira: fora do cálculo da CBS/IBS no
modelo, salvo instrução do usuário (operações financeiras têm regime específico,
arts. 181–233).

### 2. CBS e IBS — Créditos sobre Entradas

Crédito amplo: toda aquisição com CBS/IBS gera crédito, exceto uso e consumo
pessoal (arts. 47 e 57). Folha não gera crédito.

| Fornecedor da entrada | Crédito CBS | Crédito IBS |
|---|---|---|
| Regime regular | (Valor − ICMS da entrada) × CBS × (1 − Redução) | (Valor − ICMS da entrada) × IBS × (1 − Redução) |
| Optante pelo Simples (no DAS) | Valor × pCBSSN do fornecedor | Valor × pIBSSN do fornecedor |
| Optante pelo Simples Híbrido | igual ao regime regular | igual ao regime regular |
| Sem CBS/IBS (alíquota zero, isenção, pessoa física) | 0 | 0 |

pCBSSN e pIBSSN: seção 5 do `Reforma_Metodo_Calculo.md`. Sem a informação,
considerar fornecedor do regime regular e registrar ressalva.

**Base de ICMS por tipo de entrada (inalterada):**

| Tipo de Entrada | Base ICMS |
|----------------|-----------|
| Compra MP, Embalagens, Fretes, Peças, Energia, Compra Merc, Bonificações | Valor × alíq. informada |
| Compra MP Importada | Valor × 4% |
| Compra Combustível | (Valor / 6) × 1,17 ¹ |
| Uso e Consumo, Serviços (custo) | 0 |
| **Folha** | — |

```
CBS Líquida = CBS Débito − Σ Créditos CBS
IBS Líquido = IBS Débito − Σ Créditos IBS
Saldo credor (crédito > débito): CBS/IBS do período = 0; saldo registrado como
ressarcível (art. 39) e informado no relatório, fora do total de tributos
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

> Custos e Despesas Dedutíveis já devem incluir ISS, encargos sobre folha e
> demais despesas operacionais escrituradas. CBS e IBS não cumulativos não são
> custo: entram por fora e o crédito das entradas os neutraliza.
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
> despesas operacionais, ISS, encargos e impostos sobre o lucro.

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
    CBS Líquida
  + IBS Líquido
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

### 1. CBS e IBS

O regime cumulativo de PIS/COFINS deixa de existir em 2027. A empresa do Lucro
Presumido apura CBS e IBS no regime regular, não cumulativo, com as mesmas
regras do Lucro Real:

```
CBS Líquida = CBS Líquida (Lucro Real)
IBS Líquido = IBS Líquido (Lucro Real)
```

Consequência: a diferença entre Lucro Real e Lucro Presumido fica restrita a
IRPJ, adicional e CSLL. Registrar essa condição na conclusão.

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
    CBS Líquida
  + IBS Líquido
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
Base majorada = Parcela excedente × (Presunção × Fator)

Fator = 1,10 em 2026 (LC 224/2025)
Fator = 1,20 a partir de 2027 (LC 239/2026, substitui o 1,10)
```

**Presunções majoradas:**

| Original | 2026 (+10%, LC 224/2025) | A partir de 2027 (+20%, LC 239/2026) |
|----------|---------|---------|
| 8% | 8,8% | 9,6% |
| 12% | 13,2% | 14,4% |
| 16% | 17,6% | 19,2% |
| 32% | 35,2% | 38,4% |

**Vigência do fator 1,20 (LC 239/2026, publicada em 24/11/2026, art. 4º):**

IRPJ e CSLL a partir de 01/01/2027. Limite de R$ 5.000.000,00 anual mantido.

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

Fonte única das tabelas: `Reforma Tributaria/Reforma_LC214_Anexos_Simples_Nacional.md`
(Anexos XVIII a XXII da LC 214, nova redação dos Anexos I a V da LC 123).

| Ano | Tabela a usar |
|---|---|
| 2027 e 2028 | "Alíquotas e Partilha" com vigência 1º/1/2027 a 31/12/2028 |
| 2029 a 2033 | "Alíquotas" com vigência a partir de 1º/1/2029 e "Partilha" do ano |

A partir de 2027 a partilha substitui PIS e COFINS por CBS e inclui o IBS.
Na 6ª faixa (RBT12 acima de R$ 3.600.000), ICMS, ISS e IBS saem do DAS e são
apurados fora dele.

```
pCBSSN = Alíquota Efetiva × % CBS da faixa
pIBSSN = Alíquota Efetiva × % IBS da faixa
```

pCBSSN e pIBSSN são o crédito que o cliente do regime regular toma na compra
(art. 47, § 9º, II). Demonstrar no relatório sempre que houver venda a empresas.

**Atenção — Anexo IV:** o CPP (contribuição previdenciária patronal) **não está incluído** no DAS.
O INSS patronal deve ser calculado e somado separadamente:

```
INSS Patronal Anexo IV = Folha × 20% (+ RAT/FAP + Terceiros, conforme atividade)
```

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

### 6. Simples Híbrido (opção pelo regime regular do IBS e da CBS)

Optante que exerce a opção do art. 41, § 3º: o DAS recolhe os demais tributos e
a CBS e o IBS são apurados no regime regular (seção 1 do `Reforma_Metodo_Calculo.md`).

```
DAS Híbrido = Faturamento × Alíquota Efetiva × (1 − % CBS da faixa − % IBS da faixa)
CBS Híbrido = CBS Débito − Créditos CBS        (PARTE I, itens 1 e 2)
IBS Híbrido = IBS Débito − Créditos IBS        (PARTE I, itens 1 e 2)
Total Híbrido = DAS Híbrido + CBS Híbrido + IBS Híbrido + Total Folha SN
```

Crédito ao cliente: CBS e IBS integrais destacados, iguais ao regime regular.
Saldo credor: mesma regra do Lucro Real.

Comparar o Simples Híbrido com o Simples Nacional sempre que o Simples se aplicar.
Registrar o efeito no cliente: crédito pelo DAS (pCBSSN + pIBSSN) contra crédito
integral (CBS + IBS) no Híbrido.

---

### 7. Variantes de Cálculo do Simples Nacional

A planilha contempla variantes para casos específicos. Aplicar quando informado pelo usuário:

Percentuais de dedução: os da partilha da faixa na tabela do ano (PARTE III, item 3).

#### Comércio sem ICMS (Anexo I — ST ou Monofásico)
```
Alíquota Efetiva s/ ICMS = Alíq. Efetiva × (1 − % ICMS na faixa)
  Faixa 6ª: ICMS fora do DAS
```

#### Comércio Monofásico (sem CBS)
```
Alíquota Efetiva s/ CBS = Alíq. Efetiva × (1 − % CBS na faixa)
```

#### Indústria sem ICMS e Monofásico
```
Alíquota Efetiva = Alíq. Efetiva × (1 − % ICMS na faixa − % CBS na faixa)
```

#### Exportação (redução proporcional)
Deduzir da alíquota efetiva as parcelas que não incidem sobre a exportação:
ICMS ou ISS, CBS e IBS. Exportação direta: fator de receita zero para CBS e IBS
(seção 5.2 do `Reforma_Metodo_Calculo.md`).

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
| RBT12 ≤ R$ 4.800.000 | Lucro Real × Lucro Presumido × Simples Nacional × Simples Híbrido |
| RBT12 > R$ 4.800.000 | Lucro Real × Lucro Presumido |

### Métricas do comparativo

```
Diferença Financeira = |Total Regime A − Total Regime B|
Carga Efetiva (%)    = Total Tributos / Faturamento × 100
Economia             = Total do Regime mais caro − Total do Regime mais barato
```

Faturamento: receita sem CBS e IBS (base da comparação em todos os regimes).

### Conclusão

- Recomendar o regime com menor carga total no ano-base 2027.
- Informar se a recomendação se mantém na projeção 2027–2033 (PARTE VI) e o ano em que se inverte, quando houver.
- Quando a diferença for inferior a 5% do total tributado: alertar que a economia não é materialmente relevante.
- Quando o regime atual já for o mais vantajoso: recomendar manutenção.
- Para o Simples Nacional: alertar sempre sobre o ponto de virada do Fator R (28%) e sobre a variação de carga entre Anexo III e Anexo V.
- Simples × Simples Híbrido: informar a proporção de compras com crédito sobre a receita em que o Híbrido passa a ser vantajoso e o efeito no crédito do cliente.
- Lucro Real × Lucro Presumido: com CBS e IBS iguais nos dois, a diferença vem só de IRPJ, adicional e CSLL.

---

## PARTE V — VALIDAÇÕES OBRIGATÓRIAS

Antes de calcular, confirmar:

- RBT12 definido (para elegibilidade ao Simples)
- Faturamento do período e periodicidade
- Anexo do Simples (ou dados para calcular Fator R)
- Receitas por tipo (Vendas / Serviços / Financeira)
- cClassTrib e redução de CBS/IBS por receita (0% quando tributação integral)
- Alíquotas de CBS e IBS do ano-base (padrão 11,20% e 0,10% em 2027)
- Presunções IRPJ e CSLL para Lucro Presumido
- ICMS, IPI e ISS: confirmar se aplicam antes de zerar
- Créditos de CBS/IBS: entradas com crédito e regime do fornecedor (regular ou Simples, com pCBSSN/pIBSSN)
- Método do Lucro Real (contábil ou margem)
- Folha, pró-labore e número de sócios
- Número de meses com faturamento (para proporcionalização do RBT12)
- Observações: monofásico, ST, exportação, Anexo IV, regimes especiais

---

## PARTE VI — PROJEÇÃO 2027–2033

Mesmos dados do ano-base, sem crescimento, salvo cenário pedido. Recalcular cada
regime em cada ano com os parâmetros abaixo. Valores de 2029 em diante são
estimativa e aparecem marcados como tal no relatório.

| Ano | CBS | IBS | ICMS e ISS | Tabela do Simples |
|---|---|---|---|---|
| 2027 | ref − 0,1 p.p. | 0,10% | 100% | 2027–2028 |
| 2028 | ref − 0,1 p.p. | 0,10% | 100% | 2027–2028 |
| 2029 | ref | ref IBS × 10% | 90% | 2029 |
| 2030 | ref | ref IBS × 20% | 80% | partilha 2030 |
| 2031 | ref | ref IBS × 30% | 70% | partilha 2031 |
| 2032 | ref | ref IBS × 40% | 60% | partilha 2032 |
| 2033 | ref | ref IBS | 0% | partilha 2033 |

Parâmetros padrão (editáveis no dashboard):

| Parâmetro | Valor | Fonte |
|---|---|---|
| ref (CBS) | 11,3% | Cálculo do TCU para 2027 (28/10/2026) |
| ref IBS | 18,7% | Estimativa do Comitê Gestor do IBS (Resolução CGIBS 14/2026) |

Regras:

- ICMS e ISS: alíquota informada × percentual do ano; créditos de ICMS na mesma proporção.
- Base da CBS e do IBS: receita − ICMS − ISS do ano (seção 2 do `Reforma_Metodo_Calculo.md`).
- IPI: mesma regra do ano-base (art. 454).
- IRPJ, CSLL, encargos e Simples: mesmas regras do ano-base.
- A soma de ref e ref IBS estimada (30,0%) supera o teto de 26,5% da LC 214 (art. 475). Registrar que as alíquotas de 2029 em diante serão revistas.

---

*Manual de Cálculo v11.2 — integra Lucro Real, Lucro Presumido, Simples Nacional e Simples Híbrido*
*Reforma tributária como regra: CBS e IBS no lugar de PIS e COFINS, Simples Híbrido e projeção 2027–2033*
*Sem CPP patronal sobre pró-labore no Lucro Real e no Lucro Presumido*
