# 7. JWT y autenticación

## Introducción

JSON Web Tokens (JWT) son el estándar de facto para autenticación sin estado en APIs REST. Un JWT es un string con tres partes separadas por puntos (`header.payload.signature`). El servidor firma el token al login y el cliente lo envía en cada petición; el servidor solo verifica la firma, sin necesidad de consultar una base de datos en cada request.

## Estructura de un JWT

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9   <- header  (Base64URL)
.eyJzdWIiOiIxMjMiLCJleHAiOjE3MDA...}    <- payload (Base64URL)
.SflKxwRJSMeKKF2QT4fwpMeJf36POk6...    <- signature (HMAC/RSA)
```

El **payload** contiene _claims_ estándar:

| Claim | Significado |
| --- | --- |
| `sub` | Subject: ID del usuario |
| `exp` | Expiration: timestamp de expiración |
| `iat` | Issued At: timestamp de creación |
| `iss` | Issuer: quien emitió el token |
| `jti` | JWT ID: ID único del token (útil para invalidación) |

## Paquete dart_jsonwebtoken

```yaml
dependencies:
  dart_jsonwebtoken: ^2.14.0
```

## Generar y verificar tokens

```dart
import 'package:dart_jsonwebtoken/dart_jsonwebtoken.dart';

const _secret = SecretKey('mi_secreto_de_al_menos_32_caracteres_!!');

// Generar access token (corta duración: 15 min)
String generarAccessToken(int usuarioId, String rol) {
  final jwt = JWT(
    {
      'sub': usuarioId.toString(),
      'rol': rol,
      'iss': 'mi-api',
    },
    jwtId: DateTime.now().microsecondsSinceEpoch.toString(),
  );
  return jwt.sign(_secret, expiresIn: const Duration(minutes: 15));
}

// Generar refresh token (larga duración: 30 días)
String generarRefreshToken(int usuarioId) {
  final jwt = JWT({'sub': usuarioId.toString(), 'tipo': 'refresh'});
  return jwt.sign(_secret, expiresIn: const Duration(days: 30));
}

// Verificar y decodificar
JWT? verificarToken(String token) {
  try {
    return JWT.verify(token, _secret);
  } on JWTExpiredException {
    return null; // token expirado
  } on JWTException {
    return null; // firma inválida u otro error
  }
}
```

## Modelo de usuario y repositorio de autenticación

```dart
// lib/models/usuario.dart
class Usuario {
  final int id;
  final String email;
  final String passwordHash;
  final String rol; // 'admin' | 'usuario'

  const Usuario({
    required this.id,
    required this.email,
    required this.passwordHash,
    required this.rol,
  });
}

// lib/repositories/usuario_repository.dart
import '../models/usuario.dart';

class UsuarioRepository {
  final _usuarios = <int, Usuario>{};
  int _contador = 0;

  Usuario? porEmail(String email) =>
      _usuarios.values.where((u) => u.email == email).firstOrNull;

  Usuario? porId(int id) => _usuarios[id];

  Usuario crear(String email, String passwordHash) {
    final u = Usuario(
        id: ++_contador, email: email, passwordHash: passwordHash, rol: 'usuario');
    _usuarios[u.id] = u;
    return u;
  }
}
```

## Hashing de contraseñas con bcrypt

```yaml
dependencies:
  bcrypt: ^1.1.3
```

```dart
import 'package:bcrypt/bcrypt.dart';

String hashPassword(String password) => BCrypt.hashpw(password, BCrypt.gensalt());

bool verificarPassword(String password, String hash) =>
    BCrypt.checkpw(password, hash);
```

## Servicio de autenticación

```dart
// lib/services/auth_service.dart
import 'package:bcrypt/bcrypt.dart';
import '../models/usuario.dart';
import '../repositories/usuario_repository.dart';
import '../jwt/tokens.dart'; // generarAccessToken, generarRefreshToken

class CredencialesInvalidasException implements Exception {
  const CredencialesInvalidasException();
}

class EmailExistenteException implements Exception {
  const EmailExistenteException();
}

class AuthService {
  AuthService(this._repo);

  final UsuarioRepository _repo;

  // Almacén simple en memoria de refresh tokens válidos
  // En producción: tabla en base de datos con jti + usuario_id
  final _refreshTokensValidos = <String>{};

  Map<String, String> registrar(String email, String password) {
    if (_repo.porEmail(email) != null) throw const EmailExistenteException();
    final hash = BCrypt.hashpw(password, BCrypt.gensalt());
    final usuario = _repo.crear(email, hash);
    return _emitirPar(usuario);
  }

  Map<String, String> login(String email, String password) {
    final usuario = _repo.porEmail(email);
    if (usuario == null || !BCrypt.checkpw(password, usuario.passwordHash)) {
      throw const CredencialesInvalidasException();
    }
    return _emitirPar(usuario);
  }

  Map<String, String> renovar(String refreshToken) {
    if (!_refreshTokensValidos.contains(refreshToken)) {
      throw const CredencialesInvalidasException();
    }
    final jwt = verificarToken(refreshToken);
    if (jwt == null || jwt.payload['tipo'] != 'refresh') {
      throw const CredencialesInvalidasException();
    }
    _refreshTokensValidos.remove(refreshToken); // rotación de refresh token
    final usuario = _repo.porId(int.parse(jwt.payload['sub'] as String));
    if (usuario == null) throw const CredencialesInvalidasException();
    return _emitirPar(usuario);
  }

  void logout(String refreshToken) => _refreshTokensValidos.remove(refreshToken);

  Map<String, String> _emitirPar(Usuario u) {
    final refresh = generarRefreshToken(u.id);
    _refreshTokensValidos.add(refresh);
    return {
      'access_token': generarAccessToken(u.id, u.rol),
      'refresh_token': refresh,
      'token_type': 'Bearer',
    };
  }
}
```

## Middleware de autenticación JWT

```dart
// lib/middleware/auth_middleware.dart
import 'package:shelf/shelf.dart';
import '../jwt/tokens.dart';

// Clave de contexto para pasar datos del token al handler
const _kUsuarioId = 'usuario_id';
const _kRol = 'usuario_rol';

Middleware autenticacionJwt() {
  return (Handler next) {
    return (Request req) async {
      final auth = req.headers['authorization'];
      if (auth == null || !auth.startsWith('Bearer ')) {
        return _noAutorizado('Token requerido');
      }
      final jwt = verificarToken(auth.substring(7));
      if (jwt == null) return _noAutorizado('Token invalido o expirado');

      // Propaga el ID y rol del usuario en headers internos
      final reqConUsuario = req.change(headers: {
        _kUsuarioId: jwt.payload['sub'] as String,
        _kRol: jwt.payload['rol'] as String? ?? 'usuario',
      });
      return next(reqConUsuario);
    };
  };
}

// Middleware que además requiere un rol específico
Middleware requiereRol(String rol) {
  return (Handler next) {
    return (Request req) async {
      final rolActual = req.headers[_kRol];
      if (rolActual != rol) return _prohibido('Se requiere rol: $rol');
      return next(req);
    };
  };
}

Response _noAutorizado(String mensaje) =>
    Response(401, body: '{"error":"$mensaje"}',
        headers: {'content-type': 'application/json'});

Response _prohibido(String mensaje) =>
    Response(403, body: '{"error":"$mensaje"}',
        headers: {'content-type': 'application/json'});

// Helpers para leer el usuario desde el request en los handlers
int usuarioIdDe(Request req) =>
    int.parse(req.headers[_kUsuarioId]!);

String rolDe(Request req) => req.headers[_kRol]!;
```

## Handlers de autenticación

```dart
// lib/handlers/auth_handler.dart
import 'dart:convert';
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import '../services/auth_service.dart';

class AuthHandler {
  AuthHandler(this._service);

  final AuthService _service;

  static const _json = {'content-type': 'application/json'};

  Router get router {
    final r = Router();
    r
      ..post('/registro', _registro)
      ..post('/login', _login)
      ..post('/renovar', _renovar)
      ..post('/logout', _logout);
    return r;
  }

  Future<Response> _registro(Request req) async {
    try {
      final body = jsonDecode(await req.readAsString()) as Map<String, dynamic>;
      final email = body['email'] as String?;
      final password = body['password'] as String?;
      if (email == null || password == null) {
        return Response(400, body: '{"error":"email y password requeridos"}', headers: _json);
      }
      if (password.length < 8) {
        return Response(400, body: '{"error":"La contraseña debe tener al menos 8 caracteres"}', headers: _json);
      }
      final tokens = _service.registrar(email, password);
      return Response(201, body: jsonEncode(tokens), headers: _json);
    } on EmailExistenteException {
      return Response(409, body: '{"error":"El email ya está registrado"}', headers: _json);
    }
  }

  Future<Response> _login(Request req) async {
    try {
      final body = jsonDecode(await req.readAsString()) as Map<String, dynamic>;
      final tokens = _service.login(
        body['email'] as String,
        body['password'] as String,
      );
      return Response.ok(jsonEncode(tokens), headers: _json);
    } on CredencialesInvalidasException {
      return Response(401, body: '{"error":"Credenciales invalidas"}', headers: _json);
    }
  }

  Future<Response> _renovar(Request req) async {
    try {
      final body = jsonDecode(await req.readAsString()) as Map<String, dynamic>;
      final tokens = _service.renovar(body['refresh_token'] as String);
      return Response.ok(jsonEncode(tokens), headers: _json);
    } on CredencialesInvalidasException {
      return Response(401, body: '{"error":"Refresh token invalido"}', headers: _json);
    }
  }

  Future<Response> _logout(Request req) async {
    final body = jsonDecode(await req.readAsString()) as Map<String, dynamic>;
    _service.logout(body['refresh_token'] as String);
    return Response(204);
  }
}
```

## Integración en el servidor

```dart
// bin/server.dart (fragmento)
import 'package:shelf_router/shelf_router.dart';
import '../lib/handlers/auth_handler.dart';
import '../lib/handlers/tarea_handler.dart';
import '../lib/middleware/auth_middleware.dart';

void main() async {
  final authHandler = AuthHandler(authService);
  final tareaHandler = TareaHandler(tareaService);

  // Rutas públicas
  final publico = Router()..mount('/auth/', authHandler.router.call);

  // Rutas protegidas (requieren JWT válido)
  final protegido = Pipeline()
      .addMiddleware(autenticacionJwt())
      .addHandler(
        (Router()..mount('/tareas/', tareaHandler.router.call)).call,
      );

  // Rutas de admin (JWT + rol admin)
  final admin = Pipeline()
      .addMiddleware(autenticacionJwt())
      .addMiddleware(requiereRol('admin'))
      .addHandler(adminRouter.call);

  final api = Cascade()
      .add(publico.call)
      .add(protegido)
      .add(admin)
      .handler;

  final handler = Pipeline()
      .addMiddleware(manejarErrores())
      .addMiddleware(logRequests())
      .addHandler(api);

  await io.serve(handler, InternetAddress.anyIPv4, 8080);
}
```

## Prueba manual con curl

```bash
# Registrar usuario
curl -s -X POST http://localhost:8080/auth/registro \
  -H 'content-type: application/json' \
  -d '{"email":"ana@ejemplo.com","password":"secreto123"}' | jq

# Login
TOKEN=$(curl -s -X POST http://localhost:8080/auth/login \
  -H 'content-type: application/json' \
  -d '{"email":"ana@ejemplo.com","password":"secreto123"}' | jq -r '.access_token')

# Petición autenticada
curl -s http://localhost:8080/tareas/ \
  -H "authorization: Bearer $TOKEN" | jq

# Renovar access token con refresh token
REFRESH=$(curl -s -X POST http://localhost:8080/auth/login \
  -H 'content-type: application/json' \
  -d '{"email":"ana@ejemplo.com","password":"secreto123"}' | jq -r '.refresh_token')

curl -s -X POST http://localhost:8080/auth/renovar \
  -H 'content-type: application/json' \
  -d "{\"refresh_token\":\"$REFRESH\"}" | jq
```

## Buenas prácticas

- Usa tiempos de expiración cortos para access tokens (15 min) y largos para refresh tokens (7–30 días).
- Rota los refresh tokens en cada uso (el servidor emite uno nuevo e invalida el anterior).
- Almacena los refresh tokens en base de datos, no en memoria, para sobrevivir reinicios y escalar.
- Nunca almacenes contraseñas en texto plano; usa bcrypt con factor de coste ≥ 12.
- Lee el `JWT_SECRET` siempre de variables de entorno; mínimo 32 caracteres aleatorios.

## Errores comunes

- Usar el mismo secret para access y refresh tokens: cualquiera que pueda forjar uno puede forjar el otro.
- No verificar `exp` manualmente: `dart_jsonwebtoken` lo hace automáticamente en `JWT.verify`.
- Usar HS256 con un secret corto o predecible: es equivalente a no firmar el token.
- No implementar logout real: si los refresh tokens se guardan en memoria, un reinicio del servidor los invalida todos.
