# 🚀 AWS Cost Optimization Project

## 📌 Objetivo
Este projeto demonstra a implementação de estratégias de **otimização de custos na AWS**, utilizando serviços nativos para análise, monitoramento e automação.

O foco é reduzir desperdícios operacionais, melhorar a governança financeira e aumentar a eficiência dos recursos em nuvem.

---

## 🏢 Cenário

Empresa fictícia: **Adriano Industrias_lab**

### 🔴 Problemas Identificados

- Instâncias EC2 superdimensionadas
- Armazenamento S3 sem política de lifecycle
- Falta de visibilidade sobre custos
- Ausência de governança financeira em cloud

---

## 🧠 Arquitetura da Solução

![Arquitetura](docs/arquitetura.png)

### 🔍 Descrição

A arquitetura foi projetada com foco em **observabilidade de custos e otimização automática**, utilizando:

- Monitoramento de custos com Cost Explorer
- Otimização de recursos computacionais
- Gestão inteligente de armazenamento

---

## ⚙️ Serviços Utilizados

### 1. 🧾 AWS Cost Explorer
- Análise detalhada de custos
- Identificação de picos de consumo
- Previsão de gastos (forecast)

📌 Benefício:
Visibilidade completa dos gastos

📸 Evidência:
![Cost Explorer](docs/cost-analysis.png)

---

### 2. ⚡ AWS Compute Optimizer
- Recomendações de rightsizing para EC2
- Baseado em métricas reais de uso

📌 Benefício:
Redução de custos por eliminação de overprovisioning

📸 Evidência:
![Compute Optimizer](docs/compute-optimizer.png)

---

### 3. 📦 Amazon S3 Intelligent-Tiering
- Movimentação automática entre camadas de armazenamento
- Redução de custo baseada no padrão de acesso

📌 Benefício:
Otimização automática sem intervenção manual

📸 Evidência:
![S3 Tiering](docs/s3-tiering.png)

---

## 💰 Resultados Obtidos

| Recurso | Antes | Depois | Economia |
|--------|------|--------|---------|
| EC2    | $120 | $70    | -41%    |
| S3     | $80  | $35    | -56%    |
| Total  | $200 | $105   | -47%    |

---

## 📊 Insights Técnicos

- 60% dos recursos estavam superdimensionados
- Ausência de políticas de lifecycle gerava custo passivo
- Falta de monitoramento contínuo de custos

---

## 🧱 Melhorias Futuras

- Implementar AWS Budgets com alertas
- Criar automação com Lambda para desligamento automático
- Aplicar estratégia de tagging (FinOps)
- Integração com dashboards (QuickSight ou Grafana)

---

## 🛠️ Tecnologias Utilizadas

- AWS Cost Explorer
- AWS Compute Optimizer
- Amazon S3
- AWS CLI

---

## 📂 Estrutura do Projeto

A organização do projeto foi pensada para simular um ambiente real de consultoria em cloud, separando documentação, evidências e entregáveis.

