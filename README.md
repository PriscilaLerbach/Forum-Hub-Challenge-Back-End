# ForumHub API

API REST para um sistema de fórum de discussão, desenvolvida com Spring Boot 3.

## Tecnologias Utilizadas

- Java 21
- Spring Boot 3.5.4
- Spring Security com JWT
- Spring Data JPA
- MySQL 8
- Flyway para migrações de banco de dados

## Requisitos

- Java 21+
- Maven 4+

## Variáveis de Ambiente

O projeto utiliza variáveis de ambiente para configuração de credenciais e outros parâmetros
sensíveis:

| Variável           | Descrição                                | Valor Padrão |
|--------------------|------------------------------------------|--------------|
| `DB_ROOT_PASSWORD` | Senha do usuário root do MySQL           | root         |
| `DB_USERNAME`      | Nome de usuário do banco de dados        | root         |
| `DB_PASSWORD`      | Senha do usuário do banco de dados       | root         |
| `DB_NAME`          | Nome do banco de dados                   | forumhub     |
| `JWT_SECRET`       | Chave secreta para geração de tokens JWT | 12345678     |

## Endpoints da API

A API possui os seguintes endpoints:

### Autenticação

| Método | URL      | Descrição          | Acesso  |
|--------|----------|--------------------|---------|
| POST   | `/login` | Autenticar usuário | Público |

### Tópicos

| Método | URL              | Descrição        | Acesso      |
|--------|------------------|------------------|-------------|
| GET    | `/topicos`       | Listar tópicos   | Público     |
| GET    | `/topicos/{id}`  | Detalhar tópico  | Público     |
| GET    | `/topicos/curso` | Listar por curso | Público     |
| POST   | `/topicos`       | Criar tópico     | Autenticado |
| PUT    | `/topicos/{id}`  | Atualizar tópico | Autenticado |
| DELETE | `/topicos/{id}`  | Excluir tópico   | Autenticado |

### Respostas

| Método | URL                      | Descrição          | Acesso      |
|--------|--------------------------|--------------------|-------------|
| GET    | `/respostas`             | Listar respostas   | Público     |
| GET    | `/respostas/{id}`        | Detalhar resposta  | Público     |
| GET    | `/respostas/topico/{id}` | Listar por tópico  | Público     |
| POST   | `/respostas`             | Criar resposta     | Autenticado |
| PUT    | `/respostas/{id}`        | Atualizar resposta | Autenticado |
| DELETE | `/respostas/{id}`        | Excluir resposta   | Autenticado |

### Cursos

| Método | URL                        | Descrição            | Acesso  |
|--------|----------------------------|----------------------|---------|
| GET    | `/cursos`                  | Listar cursos        | Público |
| GET    | `/cursos/{id}`             | Detalhar curso       | Público |
| GET    | `/cursos/categoria/{nome}` | Listar por categoria | Público |
| GET    | `/cursos/busca`            | Buscar por nome      | Público |
| POST   | `/cursos`                  | Criar curso          | ADMIN   |
| PUT    | `/cursos/{id}`             | Atualizar curso      | ADMIN   |
| DELETE | `/cursos/{id}`             | Excluir curso        | ADMIN   |

### Usuários

| Método | URL              | Descrição         | Acesso      |
|--------|------------------|-------------------|-------------|
| GET    | `/usuarios`      | Listar usuários   | ADMIN       |
| GET    | `/usuarios/{id}` | Detalhar usuário  | Autenticado |
| POST   | `/usuarios`      | Criar usuário     | ADMIN       |
| PUT    | `/usuarios/{id}` | Atualizar usuário | Autenticado |
| DELETE | `/usuarios/{id}` | Excluir usuário   | ADMIN       |

## Autenticação

A API utiliza autenticação JWT (JSON Web Token). Para acessar endpoints protegidos:

1. Faça login através do endpoint `/login` com email e senha
2. Receba o token JWT
3. Inclua o token no header `Authorization` das requisições no formato: `Bearer {token}`

## Paginação

Os endpoints de listagem suportam paginação através dos parâmetros:

- `page`: número da página (começando em 0)
- `size`: quantidade de itens por página
- `sort`: campo para ordenação (ex: `data_criacao,desc`)

Exemplo: `/topicos?page=0&size=10&sort=data_criacao,desc`

## Dados de Teste

A aplicação é inicializada com dados de teste, incluindo:

- Usuário admin: `admin@forumhub.com` / senha: `123456`
- Usuário comum: `joao@forumhub.com` / senha: `123456`
- Cursos, tópicos e respostas de exemplo

## Estrutura do Projeto

```
src/main/java/br/com/alura/forumhubbackend/
├── controller/           # Controladores REST
├── domain/
│   ├── dto/              # Objetos de transferência de dados
│   ├── model/            # Entidades JPA
│   ├── repository/       # Repositórios Spring Data
│   └── service/          # Serviços de negócio
└── infra/
    └── security/         # Configurações de segurança
```

## Banco de Dados

O esquema do banco de dados inclui as seguintes tabelas:

- `usuario`: Armazena dados dos usuários
- `perfil`: Armazena perfis de acesso (ROLE_ADMIN, ROLE_USER)
- `usuario_perfil`: Relacionamento N:N entre usuários e perfis
- `curso`: Armazena dados dos cursos
- `topico`: Armazena tópicos do fórum
- `resposta`: Armazena respostas aos tópicos
