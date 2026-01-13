# 📊 Case Fintech — Análise de Pagamentos Sem Atraso

Este repositório apresenta um **case de Business/Data Analytics em fintech**, analisando o desempenho de clientes aprovados em empréstimos pessoais online.

O objetivo é transformar **estatística em decisão de negócio**, aplicando **probabilidade, SQL e Python**.

---

## 🔹 Contexto

* Empresa fintech de empréstimos pessoais online
* Meta: analisar se o número de clientes que pagam em dia está dentro do esperado
* Objetivos:

  * Avaliar risco de inadimplência
  * Identificar segmentos de clientes com problemas
  * Apoiar decisões do time de produto

---

## 🔹 Dados Históricos

| Métrica                            | Valor      |
| ---------------------------------- | ---------- |
| Leads                              | 5.000      |
| Clientes aprovados                 | 1.000      |
| Clientes que pagam em dia          | 850        |
| Lead → Cliente aprovado            | 20%        |
| Cliente aprovado paga em dia       | 85%        |
| Valor médio do empréstimo          | R$ 1.000   |
| Valor total esperado em pagamentos | R$ 850.000 |

## 🔹 Observado no mês

* Clientes que pagaram em dia: 760
* Pagamento total: R$ 760.000

> Observado abaixo da média histórica

---

## 🔹 Análise Estatística

### 1️⃣ Modelagem

Cada cliente aprovado é um evento binário:

* 1 = pagou em dia
* 0 = não pagou

Distribuição Binomial:
(X \sim Binomial(n=1000, p=0.85))

### 2️⃣ Cálculos

* Média esperada: (\mu = 1000 \cdot 0.85 = 850)
* Desvio padrão: (\sigma = \sqrt{1000 \cdot 0.85 \cdot 0.15} \approx 11,3)
* Intervalo esperado 95%: [827, 873]

Observado: 760 → **fora do intervalo esperado**

### 3️⃣ Z-score

(Z = (760 - 850) / 11,3 \approx -7,96)

### 4️⃣ Probabilidade do ocorrido

* Probabilidade de ≤ 760 clientes pagar em dia ≈ 0
* Frequência esperada: evento extremamente raro, ocorreria **uma vez a cada centenas de anos**

> Indica alteração real no comportamento de pagamento

---

## 🔹 Perguntas de Negócio Respondidas

1. A queda para 760 clientes é natural? ❌ Não, é anormal
2. Onde investigar? ✅ Segmentos: idade, região, valor do empréstimo, canal de aquisição
3. Impacto financeiro? ❌ R$ 90.000 a menos do que o esperado
4. Ação recomendada:

   * Revisar critérios de aprovação
   * Analisar comportamento de clientes
   * Ajustar comunicação e cobrança

---

## 🔹 SQL: Segmentação de risco

```sql
SELECT
    age_group,
    region,
    COUNT(*) AS total_clients,
    SUM(CASE WHEN paid_on_time = 1 THEN 1 ELSE 0 END) AS paid_clients,
    SUM(CASE WHEN paid_on_time = 1 THEN 1 ELSE 0 END) * 1.0 / COUNT(*) AS on_time_rate
FROM loans
WHERE loan_date BETWEEN '2026-01-01' AND '2026-01-31'
GROUP BY age_group, region;
```

> Permite identificar segmentos de clientes com maior inadimplência

---

## 🔹 Python: Simulação de cenários

```python
import numpy as np

n_clients = 1000
p_on_time = 0.85
simulations = np.random.binomial(n_clients, p_on_time, size=10000)

# Probabilidade de <= 760 clientes pagarem
prob = np.mean(simulations <= 760)
print(f"Probabilidade de <=760 clientes pagando: {prob:.8f}")
```

> Simula cenários futuros e calcula risco financeiro

---

## 🔹 Insights de Negócio

* Observado (760 clientes) está fora da variação natural → **investigação necessária**
* SQL identifica segmentos de maior risco
* Python permite simulação e análise de impacto financeiro
* Estatística transforma dados em decisão clara e defensável

---

## 🔹 Estrutura do Repositório

```
/case-fintech
  README.md
  /sql
    segmentation_analysis.sql
  /python
    payment_simulation.py
```

> Combina análise estatística, SQL e Python em um case completo de fin
