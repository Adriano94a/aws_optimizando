# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data: 26/03/2026
**Empresa: Adriano Industria_lab  
**Responsável:** Adriano Souza  

---

## 📌 1. Introdução

Este relatório apresenta a implementação de soluções em nuvem utilizando a AWS com foco na **redução de custos operacionais**, melhoria da eficiência dos recursos e aplicação de boas práticas de governança em cloud (FinOps).

A análise identificou desperdícios significativos relacionados ao uso inadequado de recursos computacionais e armazenamento sem política de otimização.

---

## 🎯 2. Objetivo do Projeto

- Reduzir custos imediatos em infraestrutura cloud
- Melhorar visibilidade de consumo
- Otimizar uso de recursos computacionais e armazenamento
- Implementar boas práticas de FinOps

---

## 🧠 3. Arquitetura da Solução

A solução foi estruturada utilizando serviços nativos da AWS com foco em análise, otimização e automação.

### Componentes:

- AWS Cost Explorer → Monitoramento e análise de custos
- AWS Compute Optimizer → Rightsizing de instâncias EC2
- Amazon S3 + Intelligent-Tiering → Otimização de armazenamento

---

## ⚙️ 4. Implementação

### 🔹 Etapa 1: AWS Cost Explorer

**Foco:** Análise de custos

**Implementação:**
- Ativação do Cost Explorer
- Análise de gastos por serviço
- Identificação de picos de consumo

**Resultado:**
- Identificação de recursos com alto custo
- Base para tomada de decisão

---

### 🔹 Etapa 2: AWS Compute Optimizer

**Foco:** Otimização de recursos computacionais

**Implementação:**
- Ativação do Compute Optimizer
- Análise de uso de CPU, memória e rede
- Aplicação de recomendações de rightsizing

**Resultado:**
- Redução de instâncias superdimensionadas
- Melhor aproveitamento de recursos

---

### 🔹 Etapa 3: Amazon S3 Intelligent-Tiering

**Foco:** Redução de custos de armazenamento

**Implementação:**
- Configuração de buckets S3
- Ativação do Intelligent-Tiering
- Definição de políticas automáticas

**Resultado:**
- Redução automática de custo conforme uso
- Eliminação de gestão manual de storage

---

## 💰 5. Resultados Obtidos

| Recurso | Antes | Depois | Economia |
|--------|------|--------|---------|
| EC2    | $120 | $70    | -41%    |
| S3     | $80  | $35    | -56%    |
| Total  | $200 | $105   | -47%    |

---

## 📊 6. Análise Técnica

- 60% das instâncias estavam superdimensionadas
- Falta de políticas de armazenamento gerava custos desnecessários
- Ausência de monitoramento contínuo

---

## 🧱 7. Recomendações

- Implementar AWS Budgets para controle financeiro
- Automatizar desligamento de recursos ociosos (Lambda + EventBridge)
- Criar estratégia de tagging para governança
- Monitoramento contínuo com dashboards

---

## 📎 8. Anexos

- Arquitetura do projeto
- Prints do Cost Explorer
- Recomendações do Compute Optimizer
- Configuração do S3

---

## ✅ 9. Conclusão

A implementação demonstrou que é possível reduzir significativamente os custos em ambientes AWS através de:

- análise baseada em dados reais
- otimização de recursos
- automação de processos

O projeto reforça a importância da cultura **FinOps** como prática essencial para empresas que utilizam cloud computing.

---

## ✍️ Assinatura

**Adriano Souza**