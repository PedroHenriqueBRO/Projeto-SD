# API REST - Trabalho de Faculdade

API REST simples com Spring Boot e PostgreSQL.

## Estrutura do Banco de Dados

- **roles** - Tabela de roles/perfis
- **users** - Tabela de usuários (relacionado com roles)
- **carros** - Tabela de carros (relacionado com users)

## Configuração

1. Edite o arquivo `src/main/resources/application.properties` e substitua `SUA_SENHA_AQUI` pela senha do PostgreSQL.

2. Certifique-se que o banco de dados `sd` existe no PostgreSQL.

## Executar

```bash
mvn spring-boot:run
```

## Endpoints

### Roles
- `GET /api/roles` - Listar todas
- `GET /api/roles/{id}` - Buscar por ID
- `POST /api/roles` - Criar nova
- `PUT /api/roles/{id}` - Atualizar
- `DELETE /api/roles/{id}` - Deletar

### Users
- `GET /api/users` - Listar todos
- `GET /api/users/{id}` - Buscar por ID
- `POST /api/users` - Criar novo
- `PUT /api/users/{id}` - Atualizar
- `DELETE /api/users/{id}` - Deletar

### Carros
- `GET /api/carros` - Listar todos
- `GET /api/carros/{id}` - Buscar por ID
- `POST /api/carros` - Criar novo
- `PUT /api/carros/{id}` - Atualizar
- `DELETE /api/carros/{id}` - Deletar

## Exemplos de JSON

### Criar Role
```json
{
  "nome": "ADMIN",
  "descricao": "Administrador do sistema"
}
```

### Criar User
```json
{
  "nome": "João Silva",
  "email": "joao@email.com",
  "role": { "id": 1 }
}
```

### Criar Carro
```json
{
  "marca": "Toyota",
  "modelo": "Corolla",
  "ano": 2023,
  "cor": "Prata",
  "proprietario": { "id": 1 }
}
```
