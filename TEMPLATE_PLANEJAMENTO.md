==================================================
DADOS PARA PLANEJAMENTO TRIBUTÁRIO (v11.2)
==================================================

CONFIGURAÇÃO DO PERÍODO

Período:            [ ] Mensal   [ ] Trimestral   [ ] Anual
Nº de períodos:     ____  (ex: 4 trimestres = anual completo)
Regime atual:       ________________________________

==================================================
IDENTIFICAÇÃO DO PORTE
==================================================

RBT12 (Receita Bruta últimos 12 meses):   R$ ____________________________
  (Usado para definir elegibilidade ao Simples Nacional — limite R$ 4.800.000)

Se empresa com menos de 12 meses:
  Faturamento total até hoje:   R$ ____________________________
  Meses em operação:            ____

==================================================
RECEITAS
==================================================

Receita 1
Tipo:                ________________________________
                     (Vendas / Mercadorias / Serviços / Aluguéis / Financeira)
Valor:               R$ ____________________________
ICMS médio (%):      ____________  (deixar em branco se não incide)
IPI médio (%):       ____________  (deixar em branco se não incide)
ISS médio (%):       ____________  (deixar em branco se não incide)
Presunção IRPJ (%):  ____________  (8%, 16%, 32% ou 100%)
Presunção CSLL (%):  ____________  (12% ou 32%)
cClassTrib:          ____________  (classificação CBS/IBS; em branco = 000001, tributação integral)
Redução CBS/IBS (%): ____________  (0, 30, 40, 50, 60, 70, 80 ou 100)
Observações:         ________________________________

--------------------------------------------------

Receita 2
Tipo:                ________________________________
Valor:               R$ ____________________________
ICMS médio (%):      ____________
IPI médio (%):       ____________
ISS médio (%):       ____________
Presunção IRPJ (%):  ____________
Presunção CSLL (%):  ____________
cClassTrib:          ____________
Redução CBS/IBS (%): ____________
Observações:         ________________________________

--------------------------------------------------

Devoluções de Vendas (se houver)
Valor:               R$ ____________________________

Receita Financeira (se houver)
Valor:               R$ ____________________________

==================================================
ENTRADAS — CUSTOS (com crédito CBS/IBS/ICMS/IPI)
==================================================

Entrada 1
Tipo:                      ________________________________
                           (Compra MP / Embalagens / Fretes MP / Energia / etc.)
Valor:                     R$ ____________________________
Gera crédito CBS/IBS?      ( ) Sim   ( ) Não
Fornecedor:                ( ) Regime regular   ( ) Simples Nacional
pCBSSN / pIBSSN (%):       ____________  (só fornecedor do Simples; em branco = regime regular)
Crédito ICMS (%):          ____________  (deixar em branco se não gera)
Crédito IPI (%):           ____________  (deixar em branco se não gera)
Observações:               ________________________________

--------------------------------------------------

Entrada 2
Tipo:                      ________________________________
Valor:                     R$ ____________________________
Gera crédito CBS/IBS?      ( ) Sim   ( ) Não
Fornecedor:                ( ) Regime regular   ( ) Simples Nacional
pCBSSN / pIBSSN (%):       ____________  (só fornecedor do Simples; em branco = regime regular)
Crédito ICMS (%):          ____________
Crédito IPI (%):           ____________
Observações:               ________________________________

--------------------------------------------------

(Repetir para cada tipo de entrada com crédito)

==================================================
ENTRADAS — DESPESAS (com crédito CBS/IBS)
==================================================

Folha de Pagamento
Valor:                     R$ ____________________________
Gera crédito CBS/IBS?      ( ) Não  [folha não gera crédito]

--------------------------------------------------

Despesa 1
Tipo:                      ________________________________
                           (Serviços terceiros / Aluguel / Energia elétrica /
                            Combustível / Conserto / Depreciação / etc.)
Valor:                     R$ ____________________________
Gera crédito CBS/IBS?      ( ) Sim   ( ) Não
Fornecedor:                ( ) Regime regular   ( ) Simples Nacional
pCBSSN / pIBSSN (%):       ____________  (só fornecedor do Simples; em branco = regime regular)
Observações:               ________________________________

--------------------------------------------------

Despesa 2
Tipo:                      ________________________________
Valor:                     R$ ____________________________
Gera crédito CBS/IBS?      ( ) Sim   ( ) Não
Fornecedor:                ( ) Regime regular   ( ) Simples Nacional
pCBSSN / pIBSSN (%):       ____________  (só fornecedor do Simples; em branco = regime regular)
Observações:               ________________________________

--------------------------------------------------

(Repetir para cada despesa)

==================================================
CUSTOS E DESPESAS — LUCRO REAL
==================================================

(Preencher apenas se o método for Resultado Contábil)

Total de Custos Dedutíveis:    R$ ____________________________
Total de Despesas Dedutíveis:  R$ ____________________________

==================================================
FOLHA E ENCARGOS
==================================================

Folha de Pagamento (salários):   R$ ____________________________
Pró-labore total (todos sócios): R$ ____________________________
Nº de sócios com pró-labore:     ____
Pró-labore por sócio:            R$ ____________________________
CPRB (se houver):                R$ ____________________________
Observações:                     ________________________________

==================================================
PARÂMETROS DO LUCRO REAL
==================================================

Método de Apuração:
  [ ] Resultado Contábil  →  informar Custos e Despesas acima
  [ ] Margem Informada    →  Margem (%): ____________

==================================================
REFORMA TRIBUTÁRIA (ano-base 2027 e projeção)
==================================================

Alíquota CBS 2027 (%):              ____________  (padrão 11,20% = referência 11,3% − 0,1)
Alíquota IBS 2027 (%):              ____________  (padrão 0,10%)
Referência CBS para a projeção (%): ____________  (padrão 11,3%, TCU 28/10/2026)
Referência IBS para a projeção (%): ____________  (padrão 18,7%, estimativa CGIBS)
Vendas a empresas do regime regular (% da receita): ____________
  (define o peso do crédito ao cliente na comparação Simples × Híbrido)

==================================================
PARÂMETROS DO SIMPLES NACIONAL
==================================================

(Preencher apenas se RBT12 ≤ R$ 4.800.000)

Anexo aplicável (se souber):
  [ ] Anexo I   — Comércio
  [ ] Anexo II  — Indústria
  [ ] Anexo III — Serviços com Fator R
  [ ] Anexo IV  — Serviços com INSS Patronal separado
  [ ] Anexo V   — Serviços sem Fator R
  [ ] Não sei — calcular pelo Fator R

Para cálculo do Fator R (Serviços):
  Folha total últimos 12 meses: R$ ____________________________
  (inclui salários + pró-labore + encargos INSS/FGTS)

Variantes (marcar se aplicável):
  [ ] Receitas com ICMS por ST ou monofásico (sem ICMS no DAS)
  [ ] Receitas de exportação
  [ ] Anexo IV (INSS Patronal separado)
  [ ] Transportes e Telecomunicação

Simples Híbrido (CBS e IBS no regime regular): comparado sempre.

Observações SN:              ________________________________

==================================================
RETENÇÕES E ANTECIPAÇÕES (se houver)
==================================================

Retenção IRRF (Receita Financeira):    R$ ____________________________
Antecipação IRPJ:                      R$ ____________________________
Retenção CSLL:                         R$ ____________________________
Antecipação CSLL:                      R$ ____________________________

==================================================
OBSERVAÇÕES TRIBUTÁRIAS
==================================================

Receitas monofásicas:          ________________________________
Substituição tributária:       ________________________________
Alíquota zero:                 ________________________________
Isenções:                      ________________________________
Benefícios fiscais:            ________________________________
Créditos extemporâneos:        ________________________________
Regimes especiais:             ________________________________
Outras observações:            ________________________________

==================================================
FORMATO DO RELATÓRIO
==================================================

[ ] Relatório Executivo (Resumo + Comparativo)
[ ] Relatório Executivo + Gráficos
[ ] Relatório Completo (dashboard HTML com todas as abas, gráficos e memória de cálculo editável)

==================================================

---

*Template de Coleta v11.2*
