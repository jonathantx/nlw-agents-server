# NLW Agents

Projeto backend da aplicação NLW Agents, construído com Node.js e TypeScript.

## 🚀 Tecnologias

- **Node.js** - Runtime JavaScript
- **TypeScript** - Tipagem estática para JavaScript
- **Fastify** - Framework web rápido e minimalista
- **Drizzle ORM** - ORM type-safe para TypeScript
- **PostgreSQL** - Banco de dados relacional
- **pgvector** - Extensão PostgreSQL para vetores
- **Zod** - Validação de esquemas TypeScript
- **Biome** - Linter e formatter

## 📁 Estrutura do Projeto

```
src/
├── db/
│   ├── schema/         # Esquemas do banco de dados
│   ├── migrations/     # Migrações do banco
│   └── seed.ts        # Scripts de população do banco
├── http/
│   └── routes/        # Rotas da API
├── env.ts             # Configuração de variáveis de ambiente
└── server.ts          # Configuração do servidor
```

## ⚙️ Configuração

### 1. Pré-requisitos

- Node.js 18+
- Docker e Docker Compose

### 2. Instalação

```bash
# Clone o repositório
git clone <url-do-repositorio>
cd server

# Instale as dependências
npm install
```

### 3. Configuração do Ambiente

```bash
# Copie o arquivo de exemplo
cp .env-example .env

# Configure as variáveis de ambiente
# PORT=3333
# DATABASE_URL=postgresql://docker:docker@localhost:5433/agents
```

### 4. Banco de Dados

```bash
# Inicie o PostgreSQL com Docker
docker-compose up -d

# Execute as migrações
npm run db:migrate

# (Opcional) Popule o banco com dados de exemplo
npm run db:seed
```

## 🏃‍♂️ Execução

```bash
# Desenvolvimento (com hot reload)
npm run dev

# Produção
npm start
```

## 📊 Scripts Disponíveis

- `npm run dev` - Inicia o servidor em modo desenvolvimento
- `npm start` - Inicia o servidor em modo produção
- `npm run db:generate` - Gera migrações do banco
- `npm run db:migrate` - Executa migrações pendentes
- `npm run db:seed` - Popula o banco com dados de exemplo
- `npm run db:studio` - Abre o Drizzle Studio para visualizar o banco

## 🎯 Padrões de Projeto

- **Type-safe API** - Uso do Zod para validação e tipagem automática
- **Arquitetura modular** - Separação clara entre rotas, schemas e configurações
- **ORM type-safe** - Drizzle ORM para consultas tipadas
- **Barrel exports** - Organização de exportações em arquivos index
- **Environment validation** - Validação de variáveis de ambiente com Zod

## 📡 API

O servidor roda na porta `3333` por padrão e possui:

- `GET /health` - Endpoint de verificação de saúde
- `GET /rooms` - Lista todas as salas

## 🐳 Docker

O projeto utiliza PostgreSQL com a extensão pgvector via Docker Compose:

```yaml
# Banco roda na porta 5433
# Usuário: docker
# Senha: docker
# Database: agents
```
