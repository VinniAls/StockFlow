# Modelo de dados — StockFlow

Primeira modelagem entidade-relacionamento (ER) do banco. O diagrama abaixo é renderizado automaticamente pelo GitHub.

## Diagrama ER

```mermaid
erDiagram
    CATEGORY ||--o{ PRODUCT : "classifica"
    SUPPLIER |o--o{ PRODUCT : "fornece"
    PRODUCT ||--o{ STOCK_MOVEMENT : "tem"
    USER ||--o{ STOCK_MOVEMENT : "realiza"

    USER {
        int id PK
        string name
        string email UK
        string password_hash
        enum role
        boolean active
        datetime created_at
    }

    CATEGORY {
        int id PK
        string name UK
        string description
        datetime created_at
    }

    SUPPLIER {
        int id PK
        string name
        string document UK
        string email
        string phone
        boolean active
        datetime created_at
    }

    PRODUCT {
        int id PK
        string sku UK
        string name
        string description
        decimal cost_price
        decimal sale_price
        int min_stock
        boolean active
        int category_id FK
        int supplier_id FK
        datetime created_at
        datetime updated_at
    }

    STOCK_MOVEMENT {
        int id PK
        enum type
        enum reason
        int quantity
        string notes
        datetime created_at
        int product_id FK
        int user_id FK
    }
```

## Dicionário de dados

### User
Quem usa o sistema e, principalmente, **quem fez cada movimentação**.

| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | int | PK | Identificador |
| name | string | obrigatório | Nome do usuário |
| email | string | único, obrigatório | Login |
| password_hash | string | obrigatório | Senha com hash (nunca em texto puro) |
| role | enum | `ADMIN`, `OPERATOR` | Perfil de acesso |
| active | boolean | padrão `true` | Usuário ativo |
| created_at | datetime | padrão agora | Data de criação |

### Category
| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | int | PK | Identificador |
| name | string | único, obrigatório | Nome da categoria |
| description | string | opcional | Descrição |
| created_at | datetime | padrão agora | Data de criação |

### Supplier
| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | int | PK | Identificador |
| name | string | obrigatório | Razão social ou nome |
| document | string | único, opcional | CNPJ/CPF |
| email | string | opcional | Contato |
| phone | string | opcional | Contato |
| active | boolean | padrão `true` | Fornecedor ativo |
| created_at | datetime | padrão agora | Data de criação |

### Product
| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | int | PK | Identificador |
| sku | string | único, obrigatório | Código interno do produto |
| name | string | obrigatório | Nome |
| description | string | opcional | Descrição |
| cost_price | decimal(10,2) | ≥ 0 | Preço de custo |
| sale_price | decimal(10,2) | ≥ 0 | Preço de venda |
| min_stock | int | ≥ 0, padrão 0 | Estoque mínimo (base do alerta) |
| active | boolean | padrão `true` | Produto ativo (desativar em vez de excluir) |
| category_id | int | **FK → Category.id**, obrigatório | Categoria do produto |
| supplier_id | int | **FK → Supplier.id**, opcional | Fornecedor principal |
| created_at / updated_at | datetime | automáticos | Auditoria |

### StockMovement
O coração do sistema: **cada linha é um fato que aconteceu**, e nunca é editada nem apagada.

| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | int | PK | Identificador |
| type | enum | `IN`, `OUT` | Direção: entrada ou saída |
| reason | enum | ver abaixo | Motivo da movimentação |
| quantity | int | > 0 | Quantidade (sempre positiva) |
| notes | string | opcional | Observação livre |
| created_at | datetime | padrão agora | Quando ocorreu |
| product_id | int | **FK → Product.id**, obrigatório | Produto movimentado |
| user_id | int | **FK → User.id**, obrigatório | Quem registrou |

**Valores de `reason`:** `PURCHASE` (compra), `SALE` (venda), `RETURN` (devolução), `LOSS` (perda/avaria), `ADJUSTMENT` (correção de inventário).

> Um ajuste de inventário é uma movimentação `IN` ou `OUT` com `reason = ADJUSTMENT`. Assim o histórico nunca precisa ser editado.

## Relacionamentos e cardinalidade

| Relação | Cardinalidade | Leitura |
|---|---|---|
| Category → Product | 1:N | Uma categoria tem vários produtos; cada produto tem **exatamente uma** categoria |
| Supplier → Product | 1:N (opcional) | Um fornecedor fornece vários produtos; um produto tem **zero ou um** fornecedor principal |
| Product → StockMovement | 1:N | Um produto tem várias movimentações; cada movimentação é de **um** produto |
| User → StockMovement | 1:N | Um usuário realiza várias movimentações; cada movimentação tem **um** responsável |

## Regras de integridade

1. `quantity` deve ser maior que zero.
2. O saldo de um produto é `soma(IN) − soma(OUT)` e nunca pode ficar negativo.
3. `StockMovement` é imutável: só inserção, sem `UPDATE` nem `DELETE`.
4. Produto, categoria e fornecedor com histórico são **desativados**, não excluídos.
5. Excluir uma categoria só é permitido se ela não tiver produtos (`ON DELETE RESTRICT`).

## Normalização

- **1FN:** todos os campos são atômicos, sem listas dentro de uma coluna.
- **2FN:** não há chaves compostas, então não existem dependências parciais.
- **3FN:** nenhum dado é repetido por dependência transitiva. O nome da categoria e os dados do fornecedor ficam nas suas próprias tabelas, e o produto só guarda a chave estrangeira.

## Decisões de modelagem

| Decisão | Motivo |
|---|---|
| Saldo **não** é uma coluna em Product | Evita divergência: o saldo é sempre consequência das movimentações. Se houver problema de desempenho, pode virar um campo atualizado na mesma transação. |
| `type` + `reason` separados | `type` diz se o saldo sobe ou desce; `reason` diz o porquê. Facilita relatórios (ex.: produtos mais vendidos = `OUT` com `SALE`). |
| Um fornecedor por produto | Simples para o MVP. Se for preciso vários, vira uma tabela N:N `ProductSupplier`. |
| `User` já no modelo | O histórico precisa registrar **quem** movimentou. A tela de login fica para depois do MVP; até lá, usa-se um usuário padrão. |
| Nome da tabela `users` | `user` é palavra reservada no PostgreSQL; no Prisma, usaremos `@@map("users")`. |

## Conceitos aplicados

- **Entidade:** algo sobre o qual guardamos dados (Product, Category...).
- **PK (chave primária):** identifica cada linha de forma única (`id`).
- **FK (chave estrangeira):** campo que aponta para a PK de outra tabela (`category_id`).
- **UK (unique):** valor que não pode se repetir (`sku`, `email`).
- **Cardinalidade:** quantos registros de um lado se relacionam com o outro (1:1, 1:N, N:N).
- **Normalização:** organizar os dados para eliminar repetição e inconsistência.
