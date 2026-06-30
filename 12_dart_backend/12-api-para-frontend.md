# 12. API preparada para el frontend Jaspr

## Introducción

Las lecciones anteriores construyeron todas las piezas por separado: servidor HTTP, routing, JWT, CRUD, seguridad. Esta lección las ensambla en un servidor listo para ser consumido por el frontend Jaspr del módulo 13. El resultado es la mitad del stack full-stack Dart: mismo lenguaje, modelos compartidos, un solo `dart pub get`.

---

## CORS: permitir peticiones del frontend

El navegador bloquea peticiones cross-origin a menos que el servidor incluya los headers correctos. En desarrollo el frontend Jaspr corre en `http://localhost:8080`; la API, en `http://localhost:8181`. Necesitas un middleware de CORS configurable por variable de entorno:

```dart
// lib/middleware/cors.dart
import 'package:shelf/shelf.dart';

Middleware corsMiddleware() {
  final origenes = (Platform.environment['ALLOWED_ORIGINS'] ?? 'http://localhost:8080')
      .split(',')
      .map((s) => s.trim())
      .toSet();

  return (Handler inner) => (Request request) async {
        final origin = request.headers['origin'] ?? '';
        final permitido = origenes.contains(origin) || origenes.contains('*');

        // Preflight OPTIONS
        if (request.method == 'OPTIONS') {
          return Response.ok('', headers: _headers(origin, permitido));
        }

        final response = await inner(request);
        return response.change(headers: _headers(origin, permitido));
      };
}

Map<String, String> _headers(String origin, bool permitido) => {
      'Access-Control-Allow-Origin': permitido ? origin : '',
      'Access-Control-Allow-Methods': 'GET, POST, PUT, PATCH, DELETE, OPTIONS',
      'Access-Control-Allow-Headers': 'Content-Type, Authorization',
      'Access-Control-Max-Age': '86400',
    };
```

---

## Contrato JSON de la API

El frontend Jaspr esperará exactamente estos formatos. Defínelos como tipos Dart en el paquete `compartido` (lección del proyecto full-stack).

### Autenticación

**POST /api/auth/registro**

```json
// Request
{ "email": "ana@ejemplo.com", "nombre": "Ana", "contrasena": "S3gura!" }

// Response 201
{ "token": "eyJ...", "usuario": { "id": 1, "email": "ana@ejemplo.com", "nombre": "Ana" } }
```

**POST /api/auth/login**

```json
// Request
{ "email": "ana@ejemplo.com", "contrasena": "S3gura!" }

// Response 200
{ "token": "eyJ...", "usuario": { "id": 1, "email": "ana@ejemplo.com", "nombre": "Ana" } }

// Response 401 (credenciales incorrectas)
{ "error": "Credenciales inválidas", "codigo": 401 }
```

### Tareas

**GET /api/tareas** ← requiere `Authorization: Bearer <token>`

```json
// Response 200
[
  { "id": 1, "titulo": "Comprar café", "completada": false, "creada_en": "2026-06-30T10:00:00Z" },
  { "id": 2, "titulo": "Revisar PR", "completada": true, "creada_en": "2026-06-30T09:00:00Z" }
]
```

**POST /api/tareas**

```json
// Request
{ "titulo": "Nueva tarea" }

// Response 201
{ "id": 3, "titulo": "Nueva tarea", "completada": false, "creada_en": "2026-06-30T11:00:00Z" }
```

**PUT /api/tareas/:id**

```json
// Request
{ "titulo": "Tarea editada", "completada": true }

// Response 200
{ "id": 3, "titulo": "Tarea editada", "completada": true, "creada_en": "2026-06-30T11:00:00Z" }
```

**DELETE /api/tareas/:id** → Response 204 (sin body)

**Errores genéricos:**

```json
// 400 Validación
{ "error": "El título es obligatorio", "codigo": 400 }

// 401 Sin token o token inválido
{ "error": "No autorizado", "codigo": 401 }

// 404 Tarea no encontrada
{ "error": "Tarea no encontrada", "codigo": 404 }
```

---

## Implementación del servidor completo

```dart
// bin/server.dart
import 'dart:io';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as io;
import 'package:shelf_router/shelf_router.dart';
import '../lib/config.dart';
import '../lib/db/conexion.dart';
import '../lib/middleware/cors.dart';
import '../lib/middleware/seguridad.dart';
import '../lib/middleware/rate_limiter.dart';
import '../lib/handlers/auth_handler.dart';
import '../lib/handlers/tarea_handler.dart';
import '../lib/middleware/jwt_middleware.dart';

Future<void> main() async {
  final config = Config.fromEnv();
  final pool = crearPool(config.databaseUrl);

  // Handlers
  final authHandler = AuthHandler(pool: pool, jwtSecret: config.jwtSecret);
  final tareaHandler = TareaHandler(pool: pool);

  // Rutas protegidas (requieren JWT)
  final rutasProtegidas = Router()
    ..get('/tareas', tareaHandler.listar)
    ..post('/tareas', tareaHandler.crear)
    ..put('/tareas/<id|[0-9]+>', tareaHandler.actualizar)
    ..delete('/tareas/<id|[0-9]+>', tareaHandler.eliminar);

  // Router principal
  final api = Router()
    ..post('/auth/registro', authHandler.registro)
    ..post('/auth/login', authHandler.login)
    ..mount('/tareas', Pipeline()
        .addMiddleware(autenticacionJwt(config.jwtSecret))
        .addHandler(rutasProtegidas.call));

  final handler = Pipeline()
      .addMiddleware(corsMiddleware())           // CORS primero
      .addMiddleware(securityHeaders())
      .addMiddleware(rateLimiter(maxPorMinuto: 60))
      .addMiddleware(logRequests())
      .addHandler(Router()..mount('/api', api.call));

  final server = await io.serve(handler, '0.0.0.0', config.port);
  print('Servidor en http://${server.address.host}:${server.port}');
}
```

```dart
// lib/config.dart
import 'dart:io';

class Config {
  const Config({
    required this.databaseUrl,
    required this.jwtSecret,
    required this.port,
    required this.allowedOrigins,
  });

  final String databaseUrl;
  final String jwtSecret;
  final int port;
  final String allowedOrigins;

  factory Config.fromEnv() {
    final env = Platform.environment;
    return Config(
      databaseUrl: env['DATABASE_URL'] ?? 'postgres://postgres:postgres@localhost:5432/tareas',
      jwtSecret: env['JWT_SECRET'] ?? 'dev-secret-cambiar-en-produccion',
      port: int.tryParse(env['PORT'] ?? '') ?? 8181,
      allowedOrigins: env['ALLOWED_ORIGINS'] ?? 'http://localhost:8080',
    );
  }
}
```

---

## Handler de autenticación

```dart
// lib/handlers/auth_handler.dart
import 'dart:convert';
import 'package:bcrypt/bcrypt.dart';
import 'package:dart_jsonwebtoken/dart_jsonwebtoken.dart';
import 'package:postgres/postgres.dart';
import 'package:shelf/shelf.dart';

class AuthHandler {
  AuthHandler({required this.pool, required this.jwtSecret});

  final Pool pool;
  final String jwtSecret;

  Future<Response> registro(Request request) async {
    final body = jsonDecode(await request.readAsString()) as Map<String, dynamic>;
    final email = body['email'] as String?;
    final nombre = body['nombre'] as String?;
    final contrasena = body['contrasena'] as String?;

    if (email == null || nombre == null || contrasena == null) {
      return _error(400, 'email, nombre y contrasena son obligatorios');
    }
    if (!email.contains('@')) return _error(400, 'Email inválido');
    if (contrasena.length < 6) return _error(400, 'Contraseña demasiado corta');

    return pool.withConnection((conn) async {
      // Verificar si ya existe (sin revelar cuál campo falla → evitar enumeración)
      final existe = await conn.execute(
        Sql.named('SELECT 1 FROM usuarios WHERE email = @email'),
        parameters: {'email': email},
      );
      if (existe.isNotEmpty) return _error(409, 'No se pudo completar el registro');

      final hash = BCrypt.hashpw(contrasena, BCrypt.gensalt());
      final resultado = await conn.execute(
        Sql.named(
          'INSERT INTO usuarios (email, nombre, contrasena_hash) '
          'VALUES (@email, @nombre, @hash) RETURNING id, email, nombre',
        ),
        parameters: {'email': email, 'nombre': nombre, 'hash': hash},
      );

      final row = resultado.first;
      final usuario = {'id': row[0], 'email': row[1], 'nombre': row[2]};
      final token = _generarToken(row[0] as int);

      return Response(201,
          body: jsonEncode({'token': token, 'usuario': usuario}),
          headers: {'content-type': 'application/json'});
    });
  }

  Future<Response> login(Request request) async {
    final body = jsonDecode(await request.readAsString()) as Map<String, dynamic>;
    final email = body['email'] as String? ?? '';
    final contrasena = body['contrasena'] as String? ?? '';

    return pool.withConnection((conn) async {
      final resultado = await conn.execute(
        Sql.named('SELECT id, email, nombre, contrasena_hash FROM usuarios WHERE email = @email'),
        parameters: {'email': email},
      );

      // Siempre verificar hash aunque no exista el usuario (prevenir timing attacks)
      final hashFalso = r'$2b$10$invalidhashpadding000000000000000000000000000000000000';
      final hashReal = resultado.isNotEmpty ? resultado.first[3] as String : hashFalso;
      final coincide = BCrypt.checkpw(contrasena, hashReal);

      if (resultado.isEmpty || !coincide) {
        return _error(401, 'Credenciales inválidas');
      }

      final row = resultado.first;
      final usuario = {'id': row[0], 'email': row[1], 'nombre': row[2]};
      final token = _generarToken(row[0] as int);

      return Response.ok(
        jsonEncode({'token': token, 'usuario': usuario}),
        headers: {'content-type': 'application/json'},
      );
    });
  }

  String _generarToken(int userId) {
    final jwt = JWT({'sub': userId.toString(), 'iat': DateTime.now().millisecondsSinceEpoch});
    return jwt.sign(SecretKey(jwtSecret), expiresIn: const Duration(hours: 24));
  }

  Response _error(int status, String mensaje) => Response(
        status,
        body: jsonEncode({'error': mensaje, 'codigo': status}),
        headers: {'content-type': 'application/json'},
      );
}
```

---

## Handler de tareas

```dart
// lib/handlers/tarea_handler.dart
import 'dart:convert';
import 'package:postgres/postgres.dart';
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';

class TareaHandler {
  TareaHandler({required this.pool});
  final Pool pool;

  // El middleware JWT añade el userId en un header interno
  int _userId(Request req) => int.parse(req.headers['x-user-id']!);

  Future<Response> listar(Request request) async {
    final userId = _userId(request);
    return pool.withConnection((conn) async {
      final rows = await conn.execute(
        Sql.named(
          'SELECT id, titulo, completada, creada_en FROM tareas '
          'WHERE usuario_id = @uid AND eliminada_en IS NULL ORDER BY creada_en DESC',
        ),
        parameters: {'uid': userId},
      );
      final lista = rows.map(_rowToJson).toList();
      return Response.ok(jsonEncode(lista), headers: {'content-type': 'application/json'});
    });
  }

  Future<Response> crear(Request request) async {
    final userId = _userId(request);
    final body = jsonDecode(await request.readAsString()) as Map<String, dynamic>;
    final titulo = (body['titulo'] as String?)?.trim() ?? '';
    if (titulo.isEmpty) {
      return _error(400, 'El título es obligatorio');
    }

    return pool.withConnection((conn) async {
      final rows = await conn.execute(
        Sql.named(
          'INSERT INTO tareas (titulo, usuario_id) VALUES (@titulo, @uid) '
          'RETURNING id, titulo, completada, creada_en',
        ),
        parameters: {'titulo': titulo, 'uid': userId},
      );
      return Response(201,
          body: jsonEncode(_rowToJson(rows.first)),
          headers: {'content-type': 'application/json'});
    });
  }

  Future<Response> actualizar(Request request) async {
    final userId = _userId(request);
    final id = int.parse(request.params['id']!);
    final body = jsonDecode(await request.readAsString()) as Map<String, dynamic>;

    return pool.withConnection((conn) async {
      final rows = await conn.execute(
        Sql.named(
          'UPDATE tareas SET titulo = COALESCE(@titulo, titulo), '
          'completada = COALESCE(@completada, completada) '
          'WHERE id = @id AND usuario_id = @uid AND eliminada_en IS NULL '
          'RETURNING id, titulo, completada, creada_en',
        ),
        parameters: {
          'titulo': body['titulo'],
          'completada': body['completada'],
          'id': id,
          'uid': userId,
        },
      );
      if (rows.isEmpty) return _error(404, 'Tarea no encontrada');
      return Response.ok(jsonEncode(_rowToJson(rows.first)),
          headers: {'content-type': 'application/json'});
    });
  }

  Future<Response> eliminar(Request request) async {
    final userId = _userId(request);
    final id = int.parse(request.params['id']!);

    return pool.withConnection((conn) async {
      final rows = await conn.execute(
        Sql.named(
          'UPDATE tareas SET eliminada_en = NOW() '
          'WHERE id = @id AND usuario_id = @uid AND eliminada_en IS NULL',
        ),
        parameters: {'id': id, 'uid': userId},
      );
      if (rows.affectedRows == 0) return _error(404, 'Tarea no encontrada');
      return Response(204);
    });
  }

  Map<String, dynamic> _rowToJson(ResultRow row) => {
        'id': row[0],
        'titulo': row[1],
        'completada': row[2],
        'creada_en': (row[3] as DateTime).toUtc().toIso8601String(),
      };

  Response _error(int status, String mensaje) => Response(
        status,
        body: jsonEncode({'error': mensaje, 'codigo': status}),
        headers: {'content-type': 'application/json'},
      );
}
```

---

## Migración SQL

```sql
-- migrations/001_inicial.sql
CREATE TABLE IF NOT EXISTS usuarios (
  id            SERIAL PRIMARY KEY,
  email         TEXT UNIQUE NOT NULL,
  nombre        TEXT NOT NULL,
  contrasena_hash TEXT NOT NULL,
  creado_en     TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS tareas (
  id          SERIAL PRIMARY KEY,
  titulo      TEXT NOT NULL,
  completada  BOOLEAN DEFAULT FALSE,
  usuario_id  INT NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,
  creada_en   TIMESTAMPTZ DEFAULT NOW(),
  eliminada_en TIMESTAMPTZ
);

CREATE INDEX ON tareas (usuario_id) WHERE eliminada_en IS NULL;
```

---

## Variables de entorno para desarrollo

```bash
# .env  (no commitear — añadir al .gitignore)
DATABASE_URL=postgres://postgres:postgres@localhost:5432/tareas
JWT_SECRET=dev-secret-local-cambiar-en-prod
PORT=8181
ALLOWED_ORIGINS=http://localhost:8080
```

```bash
# Ejecutar con dotenv
dart pub add --dev dotenv
dart run --define=ENV=.env bin/server.dart

# O exportar manualmente en la terminal
export DATABASE_URL=postgres://postgres:postgres@localhost:5432/tareas
export JWT_SECRET=dev-secret
export PORT=8181
export ALLOWED_ORIGINS=http://localhost:8080
dart run bin/server.dart
```

---

## Verificar con curl antes de conectar el frontend

```bash
# Registro
curl -s -X POST http://localhost:8181/api/auth/registro \
  -H 'Content-Type: application/json' \
  -d '{"email":"ana@test.com","nombre":"Ana","contrasena":"S3gura!"}' | jq

# Login
TOKEN=$(curl -s -X POST http://localhost:8181/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"ana@test.com","contrasena":"S3gura!"}' | jq -r .token)
echo $TOKEN

# Listar tareas
curl -s http://localhost:8181/api/tareas \
  -H "Authorization: Bearer $TOKEN" | jq

# Crear tarea
curl -s -X POST http://localhost:8181/api/tareas \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"titulo":"Revisar PR"}' | jq
```

---

**Siguiente paso:** Con la API funcionando y verificada con curl, continúa al [módulo 13](../13_dart_web/README.md) para construir el frontend Jaspr que la consume.
