# Cidade Raiz

Monorepo full stack da plataforma **Cidade Raiz**, voltada à digitalização de solicitações de mudas, acompanhamento de plantios urbanos e conscientização ambiental.

- [`frontend/`](frontend/): interface web em React, Vite e TypeScript.
- [`backend/`](backend/): API REST em Node.js, Express, Prisma e PostgreSQL.

## Arquitetura

```text
cidade-raiz/
├── frontend/   # Interface web e painel de gestão
├── backend/    # API, banco de dados e regras de negócio
└── README.md
```

## Tecnologias

**Frontend:** React 19, TypeScript, Vite, React Router, TanStack Query, Material UI, Bootstrap, jsPDF e XLSX.

**Backend:** Node.js, TypeScript, Express 5, Prisma ORM, PostgreSQL, Supabase Auth/Storage, Zod, Helmet e CORS.

## Pré-requisitos

- Node.js 18 ou superior
- npm
- PostgreSQL ou um projeto Supabase
- Projeto Supabase configurado para autenticação e armazenamento

## Instalação

```bash
git clone https://github.com/guilhermebatista7/cidade-raiz.git
cd cidade-raiz
cd backend && npm install
cd ../frontend && npm install
```

## Configuração

### Backend

```bash
cd backend
cp .env.example .env
npx prisma generate
npx prisma migrate dev
```

```env
PORT=3000
DATABASE_URL="postgresql://usuario:senha@host:5432/cidade_raiz?schema=public"
DIRECT_URL="postgresql://usuario:senha@host:5432/cidade_raiz?schema=public"
SUPABASE_URL="https://seu-projeto.supabase.co"
SUPABASE_ANON_KEY="sua-chave-publica-anon"
```

### Frontend

```bash
cd frontend
cp .env.example .env
```

```env
VITE_API_URL=http://localhost:3000/api
```

## Executando

```bash
# Terminal 1
cd backend
npm start

# Terminal 2
cd frontend
npm run dev
```

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:3000`
- API: `http://localhost:3000/api`

## Comandos disponíveis

```bash
# Backend
cd backend
npm start       # Desenvolvimento com watch
npm run build   # Compilação TypeScript

# Frontend
cd frontend
npm run dev     # Servidor de desenvolvimento
npm run build   # Build de produção
npm run preview # Visualiza o build
npm run lint    # Verifica o código
```

## API

Todas as rotas utilizam o prefixo `/api`.

| Módulo | Prefixo | Descrição |
|---|---|---|
| Auth | `/api/auth` | Login, logout, refresh e sessão |
| Árvores | `/api/arvores` | Catálogo de espécies e disponibilidade |
| Cidades | `/api/cidades` | Municípios e configurações |
| Usuários | `/api/usuario` | Perfis e dados de usuários |
| Requisições | `/api/requisicao` | Solicitações e acompanhamento de plantios |
| Blog | `/api/blog` | Notícias e conteúdos informativos |
| Relatórios | `/api/relatorio` | Métricas e exportação de dados |
| Endereços | `/api/endereco` | Endereços de entrega e plantio |

## Perfis de acesso

- `CIDADAO`: consulta árvores e solicita ou acompanha pedidos.
- `FUNCIONARIO`: atende solicitações e atualiza o status das operações.
- `ADMIN_LOCAL`: administra operações da cidade.
- `GLOBAL`: administra a plataforma em todo o território.

## Documentação complementar

- [Frontend](frontend/README.md)
- [Backend](backend/README.md)
