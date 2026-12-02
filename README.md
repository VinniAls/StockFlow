# StockFlow

> Sistema de gestão de estoque com histórico completo de movimentações e prevenção de inconsistências.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Fase](https://img.shields.io/badge/fase-dia%2001%20%E2%80%93%20defini%C3%A7%C3%A3o-blue)

---

## Sobre o projeto

O **StockFlow** é uma aplicação web para controlar o estoque de pequenas e médias empresas: cadastro de produtos, entradas e saídas de mercadorias, alertas de estoque baixo e relatórios gerenciais.

Este projeto faz parte de um desafio de **30 dias** para construir um sistema real, do zero, documentando cada etapa.

## Problema

Empresas perdem dinheiro com estoque desorganizado:

- Produtos que acabam sem ninguém perceber (venda perdida).
- Excesso de mercadoria parada (capital imobilizado).
- Divergência entre o que está registrado e o que existe de fato.
- Falta de histórico: ninguém sabe quem mexeu, quando e por quê.

## Objetivo

Oferecer uma ferramenta simples e confiável que mantenha o estoque **sempre consistente**, registre **toda movimentação** e avise **antes** que um produto acabe.

## 👥 Público-alvo

- Pequenos comércios e lojas (varejo, papelarias, farmácias, lojas de conveniência).
- Microempreendedores e autônomos que ainda controlam estoque em planilhas.
- Pequenos almoxarifados e depósitos internos de empresas.

## Problemas que o StockFlow resolve

| Problema | Como o StockFlow resolve |
|---|---|
| Falta de produto sem aviso | Alertas de estoque baixo com base no estoque mínimo |
| Estoque negativo / contagem errada | Validação em toda saída; saldo nunca fica negativo |
| Não saber quem alterou o quê | Histórico imutável de movimentações |
| Decisões de compra no "achismo" | Relatório de produtos mais vendidos |
| Dados presos na ferramenta | Exportação de relatórios (CSV/PDF) |

## Funcionalidades

### MVP (versão mínima para entregar valor)

- [ ] Cadastro de produtos e categorias
- [ ] Entrada e saída de mercadorias
- [ ] Controle de estoque mínimo
- [ ] Alertas de estoque baixo
- [ ] Histórico de movimentações

### Pós-MVP

- [ ] Relatório de produtos mais vendidos
- [ ] Exportação de relatórios (CSV/PDF)
- [ ] Dashboard com gráficos
- [ ] Autenticação e perfis de usuário

### Futuro (fora do escopo dos 30 dias)

- Múltiplos depósitos
- Leitura de código de barras
- Integração com sistemas de venda / nota fiscal

## Diferencial

**Histórico de movimentação e prevenção de inconsistências.** Toda alteração de saldo gera um registro (quem, quando, quanto, motivo). O saldo é consequência das movimentações, nunca editado "na mão".

---

## Requisitos funcionais

| ID | Requisito |
|---|---|
| RF01 | O sistema deve permitir cadastrar, editar, listar e desativar produtos. |
| RF02 | O sistema deve permitir cadastrar e gerenciar categorias de produtos. |
| RF03 | O sistema deve registrar entradas de mercadoria (quantidade, data, motivo/observação). |
| RF04 | O sistema deve registrar saídas de mercadoria (quantidade, data, motivo/observação). |
| RF05 | O sistema deve impedir saídas maiores que o saldo disponível. |
| RF06 | O sistema deve permitir definir o estoque mínimo de cada produto. |
| RF07 | O sistema deve alertar quando o saldo ficar igual ou abaixo do estoque mínimo. |
| RF08 | O sistema deve manter o histórico de todas as movimentações, com filtros por produto, tipo e período. |
| RF09 | O sistema deve gerar relatório de produtos mais vendidos por período. |
| RF10 | O sistema deve exportar relatórios em CSV e/ou PDF. |

## Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF01 | **Consistência:** movimentações devem ser transacionais (ou grava tudo, ou nada). |
| RNF02 | **Rastreabilidade:** o histórico de movimentações não pode ser editado nem apagado. |
| RNF03 | **Desempenho:** listagens devem responder em até 2 segundos para até 10 mil produtos. |
| RNF04 | **Usabilidade:** interface responsiva, utilizável em desktop e celular. |
| RNF05 | **Segurança:** senhas com hash, rotas protegidas por autenticação (pós-MVP). |
| RNF06 | **Manutenibilidade:** código organizado em camadas, com testes nas regras de negócio. |
| RNF07 | **Portabilidade:** ambiente reproduzível via Docker. |

## Regras de negócio

1. O saldo de um produto é calculado a partir das movimentações (entradas − saídas).
2. Não é permitido registrar saída maior que o saldo atual.
3. Quantidades devem ser números inteiros positivos.
4. Produtos com movimentação não podem ser excluídos, apenas desativados.
5. Correções de erro são feitas por **nova movimentação de ajuste**, nunca editando o histórico.

---

## Stack

| Camada | Tecnologia |
|---|---|
| Front-end | React + TypeScript + Vite |
| Back-end | Node.js + TypeScript (Express ou NestJS) |
| Banco de dados | PostgreSQL |
| ORM | Prisma |
| Testes | Vitest / Jest |
| Infra | Docker + Docker Compose |
| Versionamento | Git + GitHub (GitHub Actions para CI) |

> A stack pode ser ajustada conforme o projeto evolui; mudanças serão registradas neste README.

## Estrutura planejada

```
StockFlow/
├── backend/      # API REST
├── frontend/     # Interface web
├── docs/         # Documentação, diagramas, decisões
├── docker-compose.yml
└── README.md
```

## Roadmap (30 dias)

| Período | Foco |
|---|---|
| Dias 1–3 | Definição, modelagem de dados, setup do projeto |
| Dias 4–10 | API: produtos, categorias, movimentações |
| Dias 11–18 | Front-end: telas e integração |
| Dias 19–24 | Alertas, histórico, relatórios e exportação |
| Dias 25–28 | Testes, correções e Docker |
| Dias 29–30 | Documentação final e deploy |

## Como rodar

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
npm run install:all   # instala as dependências do backend e do frontend
npm run db:up         # sobe o PostgreSQL com Docker
npm run dev           # sobe API (3333) e frontend (5173)
```

## Licença

Distribuído sob a licença MIT. Veja o arquivo `LICENSE` para mais informações.

---

Feito como parte de um desafio de 30 dias. Acompanhe o progresso pelos commits e issues!