# 📦 Projeto: Comparação entre PostgreSQL (JSONB) e MongoDB

## 🎯 Objetivo

Este projeto tem como objetivo comparar a facilidade e o esforço necessário para manipular dados profundamente aninhados (15 níveis) em dois bancos de dados:

* PostgreSQL (utilizando JSONB)
* MongoDB

---

## 🚀 Tecnologias utilizadas

* Docker
* Docker Compose
* PostgreSQL 15
* MongoDB 6

---

## ⚙️ Como executar o projeto

### 1. Clonar o repositório

```bash
git clone <seu-repositorio>
cd <seu-repositorio>
```

---

### 2. Subir os containers

```bash
docker compose up -d
```

---

### 3. Verificar containers ativos

```bash
docker ps
```

---

## 🧩 Estrutura do JSON utilizado

Foi utilizado um JSON com 15 níveis de profundidade:

```json
{
  "nivel1": {
    "nivel2": {
      "nivel3": {
        "nivel4": {
          "nivel5": {
            "nivel6": {
              "nivel7": {
                "nivel8": {
                  "nivel9": {
                    "nivel10": {
                      "nivel11": {
                        "nivel12": {
                          "nivel13": {
                            "nivel14": {
                              "nivel15": "valor_final"
                            }
                          }
                        }
                      }
                    }
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}
```

---

## 🐘 PostgreSQL (JSONB)

### Acessar o container

```bash
docker exec -it pg-jsonb psql -U admin -d testdb
```

### Criar tabela

```sql
CREATE TABLE dados_json (
  id SERIAL PRIMARY KEY,
  data JSONB
);
```

### Inserir JSON

```sql
INSERT INTO dados_json (data) VALUES ('{...}');
```

### Query no nível 15

```sql
SELECT data #>> '{nivel1,nivel2,nivel3,nivel4,nivel5,nivel6,nivel7,nivel8,nivel9,nivel10,nivel11,nivel12,nivel13,nivel14,nivel15}'
FROM dados_json;
```

---

## 🍃 MongoDB

### Acessar o container

```bash
docker exec -it mongo-json mongosh -u admin -p admin
```

### Inserir JSON

```js
use testdb

db.dados.insertOne({ ... })
```

### Query no nível 15

```js
db.dados.find(
  {},
  {
    "nivel1.nivel2.nivel3.nivel4.nivel5.nivel6.nivel7.nivel8.nivel9.nivel10.nivel11.nivel12.nivel13.nivel14.nivel15": 1
  }
)
```

---

## 📊 Comparação

### 🔎 Dificuldade de Query

| Critério     | PostgreSQL (JSONB) | MongoDB |
| ------------ | ------------------ | ------- |
| Sintaxe      | Complexa           | Simples |
| Legibilidade | Baixa              | Alta    |
| Facilidade   | Média/Difícil      | Fácil   |

---

### ⏱️ Tempo e esforço

* **PostgreSQL**

  * Maior esforço para escrever queries profundas
  * Sintaxe mais verbosa
  * Maior controle e robustez

* **MongoDB**

  * Escrita rápida com dot notation
  * Mais intuitivo para dados aninhados
  * Menor esforço inicial

---

## ⚖️ Análise Final

* PostgreSQL é mais adequado para:

  * Sistemas com forte consistência (ACID)
  * Relacionamentos complexos
  * Queries estruturadas

* MongoDB é mais adequado para:

  * Dados hierárquicos/aninhados
  * Flexibilidade de schema
  * Desenvolvimento rápido

---

## 🧾 Conclusão

A consulta em estruturas profundamente aninhadas mostrou-se significativamente mais simples no MongoDB devido à sua sintaxe baseada em dot notation.

Por outro lado, o PostgreSQL com JSONB apresentou maior complexidade na escrita da query, exigindo navegação explícita por cada nível da estrutura.

Entretanto, o PostgreSQL se destaca em cenários que exigem consistência forte e relacionamentos complexos, enquanto o MongoDB é mais adequado para dados hierárquicos e flexíveis.

---

## 💡 Melhorias futuras

* Medir tempo real de execução das queries
* Testar com volumes maiores de dados
* Criar scripts automatizados de benchmark

---

## 📎 Evidências

* Print dos containers ativos (`docker ps`)
* Prints das queries executadas
* Logs de execução

---

## 👨‍💻 Autor

Felipe Damasceno - 6325128

---
