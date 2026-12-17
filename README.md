# 💰 Análise Financeira com SQL

Projeto que simula contas e transações bancárias em SQL Server (T-SQL), com consultas para analisar saldo e movimentação financeira.

## Estrutura do banco

- **Clientes** — nome e cidade do cliente
- **Contas** — cada conta pertence a um cliente e tem um saldo inicial
- **Transacoes** — entradas e saídas de cada conta

## Tecnologias

- SQL Server
- T-SQL

## Estrutura do projeto

```
analise-financeira-sql/
├── schema.sql      # criação do banco, tabelas e relacionamentos
├── inserts.sql     # dados de exemplo
├── queries.sql     # consultas e análises
└── README.md
```

## Como executar

1. Abra o SSMS ou o Azure Data Studio e conecte-se à sua instância
2. Rode `schema.sql`
3. Rode `inserts.sql`
4. Rode `queries.sql`

## Análises em `queries.sql`

- Saldo por cliente (entradas menos saídas)
- Total de entradas vs saídas
- Clientes com maior movimentação

## Insights

- Identificação de clientes com maior volume financeiro
- Análise de comportamento de gastos

## Objetivo

Simular cenários reais de análise de dados financeiros.
