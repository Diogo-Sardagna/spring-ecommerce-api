# Spring E-commerce API

![Java](https://img.shields.io/badge/Java-25-orange?style=flat-square&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0-brightgreen?style=flat-square&logo=springboot)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-blue?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/status-in_development-yellow?style=flat-square)

API REST de e-commerce construída com Java e Spring Boot: catálogo de produtos com busca, carrinho de compras persistido no banco e criação de pedidos a partir do carrinho.

---

## Stack

| Camada | Tecnologias |
|---|---|
| Linguagem | Java 25 |
| Framework | Spring Boot 4 (Web MVC, Data JPA, Actuator) |
| Persistência | Hibernate, PostgreSQL |
| Infraestrutura | Docker Compose (PostgreSQL + pgAdmin) |
| Build | Maven (wrapper incluso) |
| Outros | Lombok |

**Arquitetura em camadas:** `Controller → Service → Repository`, com DTOs de request/response entre a API e as entidades.

---

## Como executar

**Pré-requisitos:** Java 25 e Docker.

```bash
git clone https://github.com/Diogo-Sardagna/spring-ecommerce-api.git
cd spring-ecommerce-api/ecom-application

# Sobe o PostgreSQL (porta 5432) e o pgAdmin (porta 5050)
docker compose up -d

# Inicia a API em http://localhost:8080
./mvnw spring-boot:run
```

As tabelas são criadas automaticamente pelo Hibernate (`ddl-auto=update`).

---

## Endpoints

> Ainda não há autenticação. O usuário do carrinho e do pedido é identificado pelo header `X-User-ID` (veja o [Roadmap](#roadmap)).

### Produtos: `/api/products`
| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/products` | Cria um produto |
| `GET` | `/api/products` | Lista os produtos ativos |
| `PUT` | `/api/products/{id}` | Atualiza um produto |
| `DELETE` | `/api/products/{id}` | Desativa o produto (soft delete) |
| `GET` | `/api/products/search?keyword=` | Busca por nome (só ativos e com estoque) |

### Usuários: `/api/users`
| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/users` | Cria um usuário (com endereço opcional) |
| `GET` | `/api/users` | Lista os usuários |
| `GET` | `/api/users/{id}` | Busca um usuário por id |
| `PUT` | `/api/users/{id}` | Atualiza um usuário |

### Carrinho: `/api/cart` (header `X-User-ID`)
| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/cart` | Adiciona um produto ao carrinho |
| `GET` | `/api/cart` | Lista os itens do carrinho |
| `DELETE` | `/api/cart/items/{productId}` | Remove um produto do carrinho |

### Pedidos: `/api/orders` (header `X-User-ID`)
| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/orders` | Cria um pedido com os itens do carrinho |

<details>
<summary><strong>Exemplo de fluxo completo (curl)</strong></summary>

```bash
# 1. Criar um usuário
curl -X POST localhost:8080/api/users -H "Content-Type: application/json" -d '{
  "firstName": "Ana", "lastName": "Silva", "email": "ana@email.com", "phone": "47999999999",
  "address": { "street": "Rua A, 100", "city": "Itajaí", "state": "SC", "country": "Brasil", "zipcode": "88300-000" }
}'

# 2. Criar um produto
curl -X POST localhost:8080/api/products -H "Content-Type: application/json" -d '{
  "name": "Camiseta Básica", "description": "100% algodão", "price": 59.90,
  "stockQuantity": 20, "category": "Vestuário", "imageUrl": "https://exemplo.com/camiseta.png"
}'

# 3. Adicionar ao carrinho
curl -X POST localhost:8080/api/cart -H "X-User-ID: 1" -H "Content-Type: application/json" \
  -d '{ "productId": 1, "quantity": 2 }'

# 4. Fechar o pedido
curl -X POST localhost:8080/api/orders -H "X-User-ID: 1"
```
</details>

---

## Funcionalidades

### Produtos
- Cadastro, listagem, atualização e soft delete (`active = false`)
- Listagem e busca retornam apenas produtos ativos
- Busca por nome, sem diferenciar maiúsculas e minúsculas, via JPQL (`LOWER ... LIKE`)

### Carrinho
- Carrinho persistido no banco, não em memória
- Se o produto já está no carrinho, a quantidade é somada; se não está, um novo item é criado (`findByUserAndProduct`)
- O estoque disponível é conferido antes de adicionar

### Pedidos
1. Busca os itens do carrinho do usuário
2. Calcula o total com `BigDecimal`
3. Cria o `Order` e converte cada `CartItem` em `OrderItem`, copiando o preço
4. Salva o pedido e os itens em cascata (`CascadeType.ALL`)
5. Limpa o carrinho e retorna um `OrderResponse`

Status modelados em enum: `PENDING`, `CONFIRMED`, `SHIPPED`, `DELIVERED`, `CANCELLED`. Hoje o pedido já é criado como `CONFIRMED`.

### Usuários
- Cadastro, consulta e atualização
- Endereço em entidade própria (`@OneToOne` com cascade e `orphanRemoval`)
- Papéis `CUSTOMER` e `ADMIN` já modelados para a autorização futura

---

## Decisões de design

| Decisão | Motivo |
|---|---|
| **`CartItem` e `OrderItem` separados** | O carrinho é temporário; o item do pedido é um registro histórico |
| **Preço copiado para o `OrderItem`** | Se o preço do produto mudar depois, os pedidos antigos continuam com o valor da compra |
| **`BigDecimal` para valores monetários** | `double`/`float` causam erros de arredondamento |
| **Soft delete de produtos** | Excluir um produto quebraria a referência nos pedidos antigos |
| **DTOs de request/response** | Desacoplam o contrato da API do modelo de persistência |
| **Auditoria com `@CreationTimestamp` / `@UpdateTimestamp`** | Datas de criação e alteração preenchidas automaticamente |

---

## Roadmap

- [ ] Baixar o estoque ao confirmar o pedido, com lock (otimista ou pessimista) contra condições de corrida
- [ ] Endpoints de consulta de pedidos e de transição de status
- [ ] Autenticação com Spring Security + JWT, substituindo o header `X-User-ID`
- [ ] Validação de entrada (`@Valid`, Bean Validation) e tratamento global de erros (`@RestControllerAdvice`)
- [ ] Testes unitários (JUnit + Mockito) e de integração (Testcontainers)
- [ ] Documentação interativa com Swagger (springdoc-openapi)
- [ ] Busca também por descrição e categoria, com paginação
- [ ] Migrations com Flyway e pipeline de CI no GitHub Actions

---

## Autor

**Diogo Sardagna**: Backend Developer (Java & Spring Boot)
[LinkedIn](https://www.linkedin.com/in/diogo-sardagna)
