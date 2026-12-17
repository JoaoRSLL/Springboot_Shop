# Spring Shop

API REST de uma loja virtual, desenvolvida com Java e Spring Boot. Ela modela usuários, produtos, categorias, pedidos e pagamentos, com persistência via JPA/Hibernate.

## Funcionalidades

- Cadastro, consulta, atualização e exclusão de usuários
- Consulta de produtos, categorias e pedidos
- Cálculo do subtotal de cada item e do total do pedido
- Respostas de erro padronizadas para as operações de usuário
- Carga automática de dados de exemplo no perfil `test`

## Tecnologias

- Java 25
- Spring Boot 4.0.8 (Web MVC e Data JPA)
- H2 (banco em memória)
- Maven (via Maven Wrapper)

O driver do PostgreSQL já está entre as dependências, mas ainda não há um perfil configurado para ele.

## Como executar

Pré-requisito: JDK 25. Não é preciso instalar o Maven nem um banco de dados.

```bash
git clone https://github.com/JoaoRSLL/Springboot_Shop.git
cd Springboot_Shop
```

Linux ou macOS:

```bash
./mvnw spring-boot:run
```

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

A API ficará disponível em `http://localhost:8080`.

## Banco de dados

O perfil `test` é o padrão. Ele usa o H2 em memória, então os dados são recriados a cada inicialização.

Para acessar o console, abra `http://localhost:8080/h2-console` e informe:

| Campo    | Valor                |
|----------|----------------------|
| JDBC URL | `jdbc:h2:mem:testdb` |
| Usuário  | `sa`                 |
| Senha    | (em branco)          |

## Endpoints

| Método | Rota              | Descrição                      | Sucesso |
|--------|-------------------|--------------------------------|---------|
| GET    | `/users`          | Lista os usuários              | 200     |
| GET    | `/users/{id}`     | Busca um usuário               | 200     |
| POST   | `/users`          | Cadastra um usuário            | 201     |
| PUT    | `/users/{id}`     | Atualiza nome, e-mail e telefone | 200   |
| DELETE | `/users/{id}`     | Exclui um usuário              | 204     |
| GET    | `/products`       | Lista os produtos              | 200     |
| GET    | `/products/{id}`  | Busca um produto               | 200     |
| GET    | `/categorys`      | Lista as categorias            | 200     |
| GET    | `/categorys/{id}` | Busca uma categoria            | 200     |
| GET    | `/orders`         | Lista os pedidos               | 200     |
| GET    | `/orders/{id}`    | Busca um pedido                | 200     |

### Exemplo: cadastrar um usuário

`POST /users`, com `Content-Type: application/json`:

```json
{
  "name": "Ana Silva",
  "email": "ana@example.com",
  "phone": "999999999",
  "password": "senha-de-exemplo"
}
```

### Erros

| Status | Quando ocorre                                        |
|--------|------------------------------------------------------|
| 404    | Consulta ou atualização de um usuário inexistente    |
| 400    | Exclusão de um usuário que possui pedidos            |

O corpo dessas respostas contém `timestamp`, `status`, `error`, `message` e `path`.

## Modelo de domínio

```mermaid
erDiagram
    USER ||--o{ ORDER : "realiza"
    ORDER ||--o{ ORDER_ITEM : "contém"
    PRODUCT ||--o{ ORDER_ITEM : "compõe"
    ORDER ||--o| PAYMENT : "possui"
    PRODUCT }o--o{ CATEGORY : "pertence a"
```

Status possíveis de um pedido: `WAITING_PAYMENT`, `PAID`, `SHIPPED`, `DELIVERED` e `CANCELLED`.

## Estrutura do projeto

```text
src/main/java/com/springtest/spring_shop
├── config         # carga de dados do perfil test
├── entities       # entidades JPA e enum de status
│   └── pk         # chave composta de OrderItem
├── repositories   # acesso a dados com Spring Data JPA
├── resources      # controllers REST
│   └── exceptions # tratamento global de erros
└── services       # regras de negócio
    └── exceptions # exceções da aplicação
```


## Limitações atuais

- Não há autenticação, e as senhas são armazenadas em texto puro e retornadas pela API.
- Produtos, categorias e pedidos são somente leitura.
- Buscar um produto, categoria ou pedido inexistente retorna erro 500.

## Autor

[JoaoRSLL](https://github.com/JoaoRSLL)
