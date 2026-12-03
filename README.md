# Tienda de Juan Manuel Barreiro (Docker Compose)

Aplicación web multicontenedor (Frontend React + Vite en Nginx, Backend Node.js + Express, Base de datos MySQL 8.4 y Adminer) orquestada con Docker Compose.

## Requisitos
- Docker y Docker Compose

## Cómo desplegar
1. Clonar el repositorio
2. Copiar `.env.example` a `.env` y completar los valores
3. Ejecutar: `docker compose up -d --build`
4. Abrir `http://localhost:8085` (Tienda) y `http://localhost:8081` (Adminer)

## Servicios y puertos
| Servicio | Imagen | Puerto |
| --- | --- | --- |
| web | `barreiro09/web-tienda:3.0` | `8085:80` |
| api | `barreiro09/api-tienda:3.0` | `3000:3000` |
| db | `mysql:8.4` | Interno `3306` (sin `-p`) |
| adminer | `adminer` | `8081:8080` |

## Imágenes en Docker Hub
- https://hub.docker.com/r/barreiro09/api-tienda
- https://hub.docker.com/r/barreiro09/web-tienda

## Prueba de persistencia y Adminer
1. Registra un producto desde `http://localhost:8085`.
2. Ejecuta `docker compose down` y luego `docker compose up -d`.
3. Recarga `http://localhost:8085`: los datos se conservan en el volumen nombrado `datos` (`/var/lib/mysql`).
4. Para inspeccionar la base de datos en Adminer (`http://localhost:8081`):
   - **Sistema:** MySQL
   - **Servidor:** `db`
   - **Usuario:** `root`
   - **Contraseña:** la definida en `DB_PASSWORD` dentro de `.env`
   - **Base de datos:** `tienda`

## Comandos útiles
| Comando | Descripción |
| --- | --- |
| `docker compose config` | Valida el `compose.yaml` y las variables del `.env` |
| `docker compose up -d --build` | Construye las imágenes y levanta los servicios en segundo plano |
| `docker compose ps` | Muestra el estado y salud (`healthy`) de los contenedores |
| `docker compose logs -f api` | Muestra los registros en vivo de la API |
| `docker compose down` | Detiene y elimina contenedores y red conservando el volumen `datos` |

## Autor
Juan Manuel Barreiro Polo · Ficha de origen 3407799
