# node-base-diplomado

Backend REST API construido con Node.js, Express, Sequelize y PostgreSQL.

## Stack

- Node.js + Express
- Sequelize + PostgreSQL (Neon)
- JWT para autenticación
- bcrypt para hash de passwords
- Desplegado en Render

## Variables de entorno

Crea un archivo `.env` basado en `.env.sample`:

```
PORT=3000
DB_HOST=
DB_PORT=5432
DB_USER=
DB_PASSWORD=
DB_DATABASE=
DB_DIALECT=postgres
DB_USE_SSL=false
JWT_SECRET=
JWT_EXPIRES=1d
SALT_ROUNDS=10
```

> En producción (Neon/Render) usar `DB_USE_SSL=true`

## Instalación y uso local

```bash
npm install
npm run start:dev
```

## Endpoints

### Auth
| Método | Ruta | Auth |
|--------|------|------|
| POST | `/api/login` | No |

### Usuarios
| Método | Ruta | Auth |
|--------|------|------|
| GET | `/api/users` | No |
| POST | `/api/users` | No |
| GET | `/api/users/list/pagination` | No |
| GET | `/api/users/:id/tasks` | No |
| GET | `/api/users/:id` | Bearer |
| PUT | `/api/users/:id` | Bearer |
| PATCH | `/api/users/:id` | Bearer |
| DELETE | `/api/users/:id` | Bearer |

### Tareas
| Método | Ruta | Auth |
|--------|------|------|
| GET | `/api/tasks` | Bearer |
| POST | `/api/tasks` | Bearer |
| GET | `/api/tasks/:id` | Bearer |
| PUT | `/api/tasks/:id` | Bearer |
| PATCH | `/api/tasks/:id` | Bearer |
| DELETE | `/api/tasks/:id` | Bearer |

### Paginación `GET /api/users/list/pagination`

Query params:
- `page` (default: 1)
- `limit` (valores: 5, 10, 15, 20 — default: 10)
- `search` (filtra username con ILIKE)
- `orderBy` (id, username, status — default: id)
- `orderDir` (ASC, DESC — default: DESC)

Respuesta:
```json
{ "total": 2, "page": 1, "pages": 1, "data": [] }
```

## Producción

URL: `https://node-base-diplomado.onrender.com`
