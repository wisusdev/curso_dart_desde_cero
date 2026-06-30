# 16. Compilación y despliegue

## Introducción

Dart ofrece dos modos de compilación para producción: **AOT** (Ahead-Of-Time) que genera un ejecutable nativo sin VM, y **JIT** (solo para desarrollo). Un servidor Dart AOT arranca en milisegundos, consume poca memoria y no requiere instalar el SDK Dart en el servidor, solo el binario compilado.

## Compilar a ejecutable nativo

```bash
# Compilar a binario nativo (AOT)
dart compile exe bin/server.dart -o bin/server

# Ejecutar el binario (no necesita Dart instalado)
./bin/server
```

El tamaño típico del binario es 5–15 MB dependiendo de las dependencias.

```bash
# Ver el tamaño y verificar que es un ejecutable válido
ls -lh bin/server
file bin/server  # ELF 64-bit / Mach-O 64-bit executable
```

## Variables de entorno

Nunca hardcodees puertos, URLs ni credenciales. Lee toda la configuración de variables de entorno:

```dart
// lib/config.dart
import 'dart:io';

class Config {
  static final int puerto = int.parse(Platform.environment['PORT'] ?? '8080');
  static final String dbUrl = Platform.environment['DATABASE_URL'] ??
      (throw StateError('DATABASE_URL no definida'));
  static final String jwtSecret = Platform.environment['JWT_SECRET'] ??
      (throw StateError('JWT_SECRET no definida'));
  static final bool produccion =
      Platform.environment['DART_ENV'] == 'production';
}
```

Para desarrollo local usa un archivo `.env` cargado con el paquete `dotenv`:

```yaml
dev_dependencies:
  dotenv: ^4.1.0
```

```dart
// bin/server.dart (solo en desarrollo)
import 'package:dotenv/dotenv.dart';

void main() async {
  if (!Config.produccion) {
    final env = DotEnv()..load();
    // Las variables ya están en Platform.environment tras load()
  }
  // ...
}
```

```text
# .env (nunca subir a git)
PORT=8080
DATABASE_URL=postgres://user:pass@localhost:5432/mi_db
JWT_SECRET=secreto_muy_largo
```

## Dockerfile

```dockerfile
# Etapa 1: compilar
FROM dart:3.12 AS build

WORKDIR /app
COPY pubspec.* ./
RUN dart pub get

COPY . .
RUN dart pub get --offline
RUN dart compile exe bin/server.dart -o bin/server

# Etapa 2: imagen mínima de producción
FROM debian:bookworm-slim

# Dependencias del runtime de Dart AOT
RUN apt-get update && apt-get install -y --no-install-recommends \
    libssl3 ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY --from=build /app/bin/server ./server

# Usuario sin privilegios
RUN useradd -m appuser
USER appuser

EXPOSE 8080
ENV DART_ENV=production

ENTRYPOINT ["./server"]
```

```bash
# Construir imagen
docker build -t mi-api:latest .

# Ejecutar con variables de entorno
docker run --rm -p 8080:8080 \
  -e DATABASE_URL=postgres://... \
  -e JWT_SECRET=secreto \
  mi-api:latest
```

## docker-compose para desarrollo

```yaml
# docker-compose.yml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      PORT: "8080"
      DATABASE_URL: "postgres://dart:dart@db:5432/tareas"
      JWT_SECRET: "dev-secret-no-usar-en-produccion"
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: dart
      POSTGRES_PASSWORD: dart
      POSTGRES_DB: tareas
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U dart"]
      interval: 5s
      timeout: 3s
      retries: 5
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

```bash
docker compose up       # levantar todo
docker compose down -v  # detener y borrar volúmenes
```

## Health check endpoint

Todos los servidores en producción deben exponer un endpoint de salud para que el orquestador (Kubernetes, Fly.io, Railway) compruebe que el servicio está listo:

```dart
// Agrega esta ruta al router principal
router.get('/health', (Request req) {
  return Response.ok(
    '{"status":"ok"}',
    headers: {'content-type': 'application/json'},
  );
});
```

```bash
# Verificar desde el host
curl http://localhost:8080/health
# {"status":"ok"}
```

## Despliegue en plataformas cloud

### Fly.io

```bash
fly launch          # detecta el Dockerfile automáticamente
fly secrets set JWT_SECRET=... DATABASE_URL=...
fly deploy
```

### Railway

```bash
# Railway detecta el Dockerfile y configura el puerto con la variable PORT
railway up
railway variables set JWT_SECRET=... DATABASE_URL=...
```

### Google Cloud Run

```bash
gcloud run deploy mi-api \
  --image gcr.io/proyecto/mi-api:latest \
  --platform managed \
  --region us-central1 \
  --set-env-vars JWT_SECRET=...,DATABASE_URL=...
```

## Resumen del flujo de producción

```bash
# 1. Compilar y verificar localmente
dart compile exe bin/server.dart -o bin/server && ./bin/server

# 2. Construir imagen Docker
docker build -t mi-api .

# 3. Probar la imagen
docker run --rm -p 8080:8080 -e PORT=8080 mi-api
curl http://localhost:8080/health

# 4. Publicar y desplegar
docker tag mi-api registry.example.com/mi-api:latest
docker push registry.example.com/mi-api:latest
# (cada plataforma tiene su comando de deploy)
```

## Buenas prácticas

- Usa compilación multi-stage en Docker para que la imagen de producción no incluya el SDK Dart.
- Lee toda la configuración de variables de entorno y falla rápido al arrancar si faltan valores obligatorios.
- Expón siempre un `/health` para que el orquestador no envíe tráfico antes de que el servidor esté listo.
- Añade `.env` y `bin/server` al `.gitignore`: los binarios compilados no van al repositorio.

## Errores comunes

- Olvidar `--offline` en el segundo `dart pub get` dentro del Dockerfile: el contexto de build no tiene acceso a internet en algunos CI.
- No exponer el puerto correcto: Cloud Run y Railway inyectan `PORT` como variable de entorno; el servidor debe leer esa variable.
- Usar `dart run bin/server.dart` en producción: esto es JIT, con arranque lento y mayor consumo de memoria.
- Copiar el código fuente a la imagen final en lugar de solo el binario: aumenta el tamaño innecesariamente.
