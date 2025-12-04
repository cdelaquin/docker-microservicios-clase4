# docker-microservicios-clase4.
# docker-microservicios-clase4
Proyecto: Microservicios con Cache y API Gateway

Este proyecto es una aplicación tipo Blog basada en microservicios.
Implementa:

Backend en Node.js + Express

Base de datos PostgreSQL

Cache con Redis

Nginx como API Gateway

Frontend estático servido desde Nginx

Docker Compose con redes, volúmenes y healthchecks

🚀 Tecnologías utilizadas
Tecnología	Uso
Docker / Docker Compose	Orquestación de todos los servicios
Node.js + Express	Backend API de Posts
PostgreSQL	Base de datos persistente
Redis	Cache para mejorar rendimiento
Nginx	API Gateway + servidor del frontend
HTML / JavaScript	Interfaz de usuario
Curl	Pruebas desde consola
🏗️ Arquitectura del Sistema
                            ┌─────────────────────┐
                            │     Frontend        │
                            │  (Nginx - HTML/JS)  │
                            └───────────┬─────────┘
                                        │
                                        ▼
                              Port 8080 (Gateway)
                         ┌───────────────────────────┐
                         │         NGINX             │
                         │     API Gateway           │
                         │  / → frontend             │
                         │  /api/* → backend         │
                         └───────────┬──────────────┘
                                     │
                                     ▼
                           ┌───────────────────┐
                           │     Backend       │
                           │ Node.js + Express │
                           │ /api/posts*       │
                           └─────────┬─────────┘
                ┌────────────────────┼───────────────────────┐
                ▼                    ▼                       ▼
        ┌────────────┐     ┌────────────────┐      ┌────────────────┐
        │ PostgreSQL │     │ Redis (Cache) │      │ Docker Network │
        │  persiste  │     │ HIT / MISS    │      │  bridge custom │
        └────────────┘     └────────────────┘      └────────────────┘

📦 Servicios del Proyecto
Servicio	Tecnología	Puerto Interno	Puerto Host	Descripción
gateway	Nginx	80	8080	API Gateway que enruta / y /api/*
backend	Node.js	5000	–	CRUD de posts con DB + cache
db	PostgreSQL	5432	–	Base de datos persistente
redis	Redis	6379	–	Sistema de cache
frontend	Nginx	80	–	Interfaz del blog
📁 Estructura del Repositorio
mi-microservicios/
├── docker-compose.yml
├── gateway/
│   └── nginx.conf
├── service1/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── Dockerfile
│   └── index.html
├── docs/
│   └── screenshots/
└── README.md

▶️ Cómo ejecutar el proyecto
# Clonar el repositorio
git clone https://github.com/cdelaquin/docker-microservicios-clase4.git

cd docker-microservicios-clase4/mi-microservicios

# Levantar todos los servicios
docker compose up -d

# Ver estados
docker compose ps

# Ver logs del backend (importante para ver HIT/MISS)
docker compose logs -f backend

# Acceder a la aplicación
http://localhost:8080

🔌 Endpoints de la API
1. GET /api/posts

Lista todos los posts.
Usa cache en Redis.

Ejemplo de respuesta:

{
  "source": "cache",
  "data": [ ... ]
}

2. GET /api/posts/:id

Obtiene un post por ID.
Incluye cache individual.

3. POST /api/posts

Crea un nuevo post y invalida el cache.

Ejemplo:

curl -X POST http://localhost:8080/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Nuevo Post","content":"Contenido"}'

4. PUT /api/posts/:id

Actualiza un post.
Invalida cache del ID y la lista.

5. DELETE /api/posts/:id

Elimina un post.
También invalida el cache.

6. GET /api/health

Health check del backend (DB + Redis).

7. GET /gateway/health

Health check del gateway Nginx.

🧪 Pruebas realizadas
✅ 1. Cache HIT / MISS
MISS (primera vez)
curl http://localhost:8080/api/posts


Log esperado:

Cache MISS: /api/posts

HIT (segunda vez)
curl http://localhost:8080/api/posts


Log esperado:

Cache HIT: /api/posts

✅ 2. Invalidación de Cache
curl -X POST http://localhost:8080/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Test","content":"Cache invalidation"}'


En logs del backend:

Invalidando cache de posts (POST)

✅ 3. Persistencia de Datos

Crear post

docker compose down

docker compose up -d

Ejecutar:

curl http://localhost:8080/api/posts


El post sigue ahí → persistencia OK.

✅ 4. Verificación del Gateway
curl http://localhost:8080/
curl http://localhost:8080/api/health
curl http://localhost:8080/gateway/health

📸 Capturas de pantalla

Ubicadas en:

docs/screenshots/


Incluyen:

Frontend funcionando

docker compose ps

Logs con Cache HIT y Cache MISS

Respuesta de API "source": "cache"

Respuesta "source": "database"

✔️ Estado Final

El sistema cumple:

5 microservicios

Cache con Redis

CRUD completo

API Gateway funcional

Persistencia con PostgreSQL

Documentación completa

Capturas incluidas

docker-compose.yml funcional
