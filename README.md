# Overview SQL (com exemplos)

## Tipos de Comandos SQL

### DDL (Linguagem de Definição de Dados)
Usada para **definir ou modificar a estrutura** do banco de dados.

- CREATE – Criar novos bancos de dados ou tabelas
- ALTER – Modificar a estrutura existente
- DROP – Deletar um banco ou tabela

### DQL (Linguagem de Consulta de Dados)
Usada para **recuperar dados** do banco de dados.

- SELECT – Comando principal para buscar dados

### DML (Linguagem de Manipulação de Dados)
Usada para **gerenciar dados dentro das tabelas**.

- INSERT – Adicionar novos registros
- UPDATE – Modificar registros existentes
- DELETE – Remover registros

### DCL (Linguagem de Controle de Dados)
Usada para **gerenciar permissões e controle de acesso**.

- GRANT – Concede privilégios de acesso
- REVOKE – Revoga privilégios

### TCL (Linguagem de Controle de Transações)
Usada para **gerenciar transações** no banco de dados.

- COMMIT – Salva mudanças permanentemente
- ROLLBACK – Desfaz mudanças se ocorrer um erro
- SAVEPOINT – Define um ponto para rollback parcial

---

## Anatomia de uma Declaração SQL

- Comentários (`--`) – Documentam o código
- Palavras-chave – Reservadas e com significado especial
- Cláusulas – Blocos que constroem a instrução
- Funções – Ferramentas internas que transformam dados
- Identificadores – Nomes de objetos do banco (tabelas/colunas)
- Operadores – Usados para comparações
- Literais – Valores constantes (números/strings)

---

## Estrutura Básica de Consulta

```sql
SELECT
  column_name
FROM
  table_name;

  Filtragem e Ordenação

WHERE – Filtra registros com condições específicas

ORDER BY – Ordena resultados (ascendente/descendente)

Ferramentas Avançadas de Seleção

DISTINCT – Remove duplicatas

TOP / LIMIT – Define o número de registros retornados

Aliases (AS)
SELECT
  ProductName AS NomeProduto,
  Price AS Preco
FROM Products;

Ordem Lógica de Avaliação

FROM

WHERE

SELECT

ORDER BY

INSERT (Adicionando Dados)

INSERT INTO Products (ProductID, ProductName, Price)
VALUES (1, 'Laptop', 1200.00);

Também pode ser com SELECT:

INSERT INTO TargetTable
SELECT * FROM SourceTable
WHERE condition;

UPDATE (Modificando Dados)

UPDATE table_name
SET column1 = value1, column2 = value2
WHERE <condition>;

DELETE (Removendo Dados)

DELETE FROM table_name
WHERE <condition>;

Resumo (DML)

Comando	Ação	Efeito nos dados
INSERT	Adicionar	Novas linhas são criadas
UPDATE	Editar	Valores existentes são alterados
DELETE	Remover	Linhas selecionadas são apagadas