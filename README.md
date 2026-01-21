# 📊 SQL – Fundamentos e Prática

Este repositório reúne meus estudos em **SQL**, desde os conceitos fundamentais até consultas mais completas com **JOINs**, **funções agregadas**, **transações** e **relacionamentos entre tabelas**.

---

## 📌 Linguagem SQL

A SQL é dividida em subconjuntos de comandos, cada um com uma finalidade específica:

- **DDL (Data Definition Language)** – definição da estrutura  
  `CREATE`, `ALTER`, `DROP`, `TRUNCATE`

- **DML (Data Manipulation Language)** – manipulação de dados  
  `INSERT`, `UPDATE`, `DELETE`

- **DQL (Data Query Language)** – consulta de dados  
  `SELECT`

- **TCL (Transaction Control Language)** – controle de transações  
  `BEGIN TRAN`, `COMMIT`, `ROLLBACK`

---

## 🔹 INSERT INTO

### O que é
O comando `INSERT INTO` é utilizado para **inserir novos registros (linhas)** em uma tabela.

Cada execução adiciona uma nova linha ao banco de dados.

### Boas práticas
- Sempre especificar as colunas
- Não inserir valores manualmente em colunas `IDENTITY`
- Facilita leitura, manutenção e evita erros futuros

### Exemplo recomendado
```sql
INSERT INTO Clientes (Nome, Sobrenome, Email, AceitaComunicados, DataCadastro)
VALUES ('Leonardo','Buta','email@email.com',1,GETDATE());
```

---

## 🔹 UPDATE

### O que é
O `UPDATE` é usado para **alterar dados existentes** em uma tabela.

### Atenção ⚠
Sem a cláusula `WHERE`, **todas as linhas da tabela serão atualizadas**.

### Boa prática
Sempre executar um `SELECT` antes para validar os dados afetados.

```sql
SELECT * FROM Produtos WHERE Id = 5;

UPDATE Produtos
SET Preco = 99.90
WHERE Id = 5;
```

---

## 🔹 DELETE

### O que é
Remove registros de uma tabela.

### Atenção ⚠
Sem `WHERE`, remove **todos os dados da tabela**.

```sql
DELETE FROM Produtos
WHERE Id = 3;
```

---

## 🔹 Transações (BEGIN TRAN, COMMIT, ROLLBACK)

### O que é
Uma transação garante que um conjunto de comandos seja executado como uma **única unidade lógica**.

- **BEGIN TRAN** – inicia a transação
- **COMMIT** – confirma definitivamente as alterações
- **ROLLBACK** – desfaz todas as alterações feitas na transação

```sql
BEGIN TRAN;

UPDATE Produtos
SET Preco = 120
WHERE Id = 10;

ROLLBACK;
```

---

## 🔹 SELECT, WHERE e ORDER BY

### O que é
- `SELECT`: consulta dados
- `WHERE`: filtra registros
- `ORDER BY`: ordena os resultados

```sql
SELECT Nome, Ano, Duracao
FROM Filmes
WHERE Ano > 2000
ORDER BY Ano ASC;
```

### Evite `SELECT *`
Selecionar apenas as colunas necessárias melhora **legibilidade** e **performance**.

---

## 🔹 LIKE (Busca Parcial)

Permite buscas por padrões em colunas de texto.

```sql
-- Começa com G
WHERE Nome LIKE 'G%'

-- Termina com G
WHERE Nome LIKE '%G'

-- Contém G
WHERE Nome LIKE '%G%'
```

---

## 🔹 Funções Agregadas

### COUNT
Conta registros.
```sql
SELECT COUNT(*) QuantidadeProdutos FROM Produtos;
```

### SUM
Soma valores numéricos.
```sql
SELECT SUM(Preco) PrecoTotal FROM Produtos;
```

### MAX / MIN
Maior e menor valor.
```sql
SELECT MAX(Preco) FROM Produtos;
SELECT MIN(Preco) FROM Produtos;
```

### AVG
Calcula a média.
```sql
SELECT AVG(Preco) FROM Produtos;
```

---

## 🔹 GROUP BY

### O que é
Agrupa registros com valores iguais, permitindo análises com funções agregadas.

```sql
SELECT
    Tamanho,
    COUNT(*) Quantidade
FROM Produtos
WHERE Tamanho <> ''
GROUP BY Tamanho
ORDER BY Quantidade DESC;
```

---

## 🔹 Chaves Primária (PK) e Estrangeira (FK)

### Primary Key (PK)
- Identifica exclusivamente cada registro
- Não aceita `NULL` nem valores duplicados

### Foreign Key (FK)
- Relaciona tabelas
- Garante integridade referencial

```sql
CREATE TABLE Enderecos (
    Id int IDENTITY(1,1) PRIMARY KEY NOT NULL,
    IdCliente int,
    Rua varchar(255),
    Bairro varchar(255),
    Cidade varchar(255),
    Estado char(2),

    CONSTRAINT FK_Enderecos_Clientes
    FOREIGN KEY(IdCliente)
    REFERENCES Clientes(Id)
);
```

---

## 🔹 SQL JOINs

### O que são
JOINs permitem consultar dados relacionados entre tabelas.

### INNER JOIN
Retorna apenas registros presentes em ambas as tabelas.

```sql
SELECT
    C.Nome,
    C.Sobrenome,
    C.Email,
    E.Rua,
    E.Bairro,
    E.Cidade,
    E.Estado
FROM Clientes C
INNER JOIN Enderecos E ON C.Id = E.IdCliente
WHERE C.Id = 4;
```

---

## 🔹 Criação de Tabela (DDL)

```sql
CREATE TABLE Produtos2 (
    Id int IDENTITY(1,1) PRIMARY KEY NOT NULL,
    Nome varchar(255) NOT NULL,
    Cor varchar(50),
    Preco decimal(13,2) NOT NULL,
    Tamanho varchar(5),
    Genero char(1)
);
```

---

## 🎯 Objetivo educacional

- Consolidar fundamentos de SQL  
- Documentar boas práticas  
- Servir como material de estudo e consulta  
- Demonstrar evolução técnica no GitHub  

---

## 👩‍💻 Autora

**Heloisa Giacometti**  
Estudante de Ciência da Computação  
Interesse em desenvolvimento backend

---

📌 *Projeto desenvolvido durante estudos iniciais em Banco de Dados e SQL na plataforma DIO, com adaptações e organização próprias para fins de aprendizado e portfólio.*
