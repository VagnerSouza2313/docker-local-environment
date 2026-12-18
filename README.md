# Docker Local Environment

Ambiente Docker centralizado para desenvolvimento local, utilizando PostgreSQL e pgAdmin.

## Tecnologias

- Docker
- Docker Compose
- PostgreSQL 16
- pgAdmin 4

## Arquitetura

A infraestrutura utiliza um único container PostgreSQL compartilhado entre diferentes projetos, mantendo bancos de dados independentes para cada aplicação.

O pgAdmin é utilizado para administrar os bancos de dados através de uma interface gráfica.

## Estrutura

```text
Docker/
├── pgadmin/
│   └── servers.json
├── .env
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

## Configuração

### Pré-requisitos

- Docker Desktop instalado.
- Docker Compose disponível.

### 1. Clonar o repositório

```bash
git clone https://github.com/SEU_USUARIO/docker-local-environment.git
cd docker-local-environment
```

### 2. Configurar variáveis de ambiente

Copie o arquivo de exemplo:

```bash
cp .env.example .env
```

Edite o `.env` e configure suas próprias senhas.

### 3. Iniciar a infraestrutura

```bash
docker compose up -d
```

### 4. Acessar o pgAdmin

Acesse:

http://localhost:5050

Utilize as credenciais configuradas no arquivo `.env`.

### 5. Conectar ao PostgreSQL

No pgAdmin, registre um servidor com as seguintes configurações:

| Campo | Valor |
|---|---|
| Host | postgres |
| Port | 5432 |
| Maintenance DB | postgres |
| Username | postgres |

A senha é a definida em `POSTGRES_PASSWORD`.

## Comandos úteis

```bash
# Iniciar os serviços
docker compose up -d

# Ver containers ativos
docker ps

# Visualizar logs
docker compose logs -f

# Parar os serviços
docker compose stop

# Reiniciar os serviços
docker compose restart

# Remover containers sem apagar volumes
docker compose down
```

## Persistência de dados

Os dados do PostgreSQL e do pgAdmin são armazenados em volumes Docker, permitindo preservar as informações durante a recriação dos containers.

**Atenção:** não utilize `docker compose down -v` sem entender que isso remove os volumes associados.

## Objetivo

Centralizar os serviços de infraestrutura utilizados nos projetos de desenvolvimento, evitando múltiplas instâncias desnecessárias de bancos de dados e facilitando a manutenção do ambiente local.