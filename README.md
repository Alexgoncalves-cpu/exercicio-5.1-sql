# Exercício 5.1 — SQL por prompt

Nome: Alexandre Gonçalves

## Sobre

Este repositório contém os prompts usados para gerar, via LLM, as consultas SQL das 5 tarefas do exercício 5.1 sobre a base de dados de exemplo do W3Schools (tabelas `Products` e `Customers`).

## Prompts usados

**Tarefa 1 — SELECT + WHERE**
> Na tabela Products, retorne as colunas ProductName e Price de todas as linhas em que a coluna CategoryID é igual a 1.

**Tarefa 2 — COUNT**
> Na tabela Customers, conte quantas linhas têm a coluna Country igual a 'France'. Retorne apenas esse número total, como uma única coluna com a contagem.

**Tarefa 3 — SUM**
> Na tabela Products, some a coluna Price considerando apenas as linhas em que CategoryID é igual a 1.

**Tarefa 4 — GROUP BY**
> Na tabela Customers, agrupe as linhas pela coluna Country e, para cada país, conte quantos clientes existem. Retorne duas colunas, uma por linha: o país (Country) e a quantidade de clientes desse país.

**Tarefa 5 — GROUP BY + SUM**
> Na tabela Products, agrupe as linhas pela coluna CategoryID e, para cada categoria, some os valores da coluna Price dos produtos dessa categoria. Retorne duas colunas, uma por linha: o CategoryID e a soma dos preços.
