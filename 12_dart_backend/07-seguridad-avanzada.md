# 9. Seguridad avanzada en el backend

## Introducción

La seguridad en una API no es un add-on: es parte del diseño desde el principio. Este módulo cubre las capas de defensa que debe tener cualquier API en producción: cabeceras de seguridad HTTP, rate limiting, validación y sanitización de entrada, protección contra ataques comunes y gestión segura de secretos.

## Security headers

Las cabeceras HTTP de seguridad protegen a los clientes web contra ataques como clickjacking, MIME-sniffing y XSS. Aunque una API JSON no sirve HTML, si en algún momento expone una UI o es consumida desde un navegador, estas cabeceras son necesarias.

```dart
// lib/middleware/security_headers.dart
import 'package:shelf/shelf.dart';

Middleware securityHeaders() {
  return (Handler next) {
    return (Request req) async {
      final response = await next(req);
      return response.change(headers: {
        // Evita que el navegador infiera el tipo MIME
        'x-content-type-options': 'nosniff',
        // Evita que la página se muestre en un iframe (clickjacking)
        'x-frame-options': 'DENY',
        // Fuerza HTTPS durante 1 año (solo en producción con TLS)
        'strict-transport-security': 'max-age=31536000; includeSubDomains',
        // Política de referencias de URL
        'referrer-policy': 'strict-origin-when-cross-origin',
        // Desactiva la detección automática XSS del navegador (obsoleto pero útil)
        'x-xss-protection': '0',
        // Elimina la cabecera que revela que usas Dart/Shelf
        'server': 'mi-api',
        // Evita cachear respuestas de la API en proxies públicos
        'cache-control': 'no-store',
      });
    };
  };
}
```

## Rate limiting

Limita la cantidad de peticiones que un cliente puede hacer en un periodo de tiempo para prevenir abuso, fuerza bruta y DDoS a nivel de aplicación.

```dart
// lib/middleware/rate_limiter.dart
import 'package:shelf/shelf.dart';

class _Ventana {
  int conteo = 0;
  DateTime inicio = DateTime.now();
}

Middleware rateLimiter({
  int maxPeticiones = 100,
  Duration ventana = const Duration(minutes: 1),
}) {
  final _contadores = <String, _Ventana>{};

  return (Handler next) {
    return (Request req) async {
      // Identificar al cliente por IP (o por user-id si está autenticado)
      final ip = req.headers['x-forwarded-for']?.split(',').first.trim() ??
          req.headers['host'] ??
          'desconocido';

      final ahora = DateTime.now();
      final ventanaCliente = _contadores.putIfAbsent(ip, _Ventana.new);

      // Reiniciar ventana si expiró
      if (ahora.difference(ventanaCliente.inicio) >= ventana) {
        ventanaCliente.conteo = 0;
        ventanaCliente.inicio = ahora;
      }

      ventanaCliente.conteo++;

      if (ventanaCliente.conteo > maxPeticiones) {
        final resetEn = ventana.inSeconds -
            ahora.difference(ventanaCliente.inicio).inSeconds;
        return Response(
          429, // Too Many Requests
          body: '{"error":"Demasiadas peticiones. Intenta en ${resetEn}s"}',
          headers: {
            'content-type': 'application/json',
            'retry-after': resetEn.toString(),
            'x-ratelimit-limit': maxPeticiones.toString(),
            'x-ratelimit-remaining': '0',
            'x-ratelimit-reset': resetEn.toString(),
          },
        );
      }

      final response = await next(req);
      return response.change(headers: {
        'x-ratelimit-limit': maxPeticiones.toString(),
        'x-ratelimit-remaining':
            (maxPeticiones - ventanaCliente.conteo).toString(),
      });
    };
  };
}

// Rate limit estricto para endpoints sensibles (login, registro)
Middleware rateLimiterEstricto() =>
    rateLimiter(maxPeticiones: 10, ventana: const Duration(minutes: 15));
```

## Validación y sanitización de entrada

Nunca confíes en los datos del cliente. Valida forma (tipos, rangos, longitud) y sanitiza para eliminar caracteres peligrosos.

```dart
// lib/validacion/validadores.dart
class ErrorValidacion implements Exception {
  const ErrorValidacion(this.campo, this.mensaje);
  final String campo;
  final String mensaje;

  @override
  String toString() => '$campo: $mensaje';
}

class Validador {
  final _errores = <Map<String, String>>[];

  Validador texto(
    String valor,
    String campo, {
    int? minLength,
    int? maxLength,
    RegExp? patron,
    String? mensajePatron,
  }) {
    if (minLength != null && valor.length < minLength) {
      _errores.add({'campo': campo, 'error': 'Mínimo $minLength caracteres'});
    }
    if (maxLength != null && valor.length > maxLength) {
      _errores.add({'campo': campo, 'error': 'Máximo $maxLength caracteres'});
    }
    if (patron != null && !patron.hasMatch(valor)) {
      _errores.add({'campo': campo, 'error': mensajePatron ?? 'Formato inválido'});
    }
    return this;
  }

  Validador email(String valor, String campo) {
    return texto(
      valor,
      campo,
      maxLength: 254,
      patron: RegExp(r'^[\w.+\-]+@[\w\-]+\.[a-z]{2,}$'),
      mensajePatron: 'Email inválido',
    );
  }

  Validador password(String valor, String campo) {
    if (valor.length < 8) {
      _errores.add({'campo': campo, 'error': 'Mínimo 8 caracteres'});
    }
    if (!RegExp(r'[A-Z]').hasMatch(valor)) {
      _errores.add({'campo': campo, 'error': 'Debe contener una mayúscula'});
    }
    if (!RegExp(r'[0-9]').hasMatch(valor)) {
      _errores.add({'campo': campo, 'error': 'Debe contener un número'});
    }
    return this;
  }

  Validador entero(dynamic valor, String campo, {int? min, int? max}) {
    if (valor is! int) {
      _errores.add({'campo': campo, 'error': 'Debe ser un entero'});
      return this;
    }
    if (min != null && valor < min) {
      _errores.add({'campo': campo, 'error': 'Mínimo $min'});
    }
    if (max != null && valor > max) {
      _errores.add({'campo': campo, 'error': 'Máximo $max'});
    }
    return this;
  }

  void lanzarSiHayErrores() {
    if (_errores.isNotEmpty) throw _ErroresValidacion(_errores);
  }
}

class _ErroresValidacion implements Exception {
  const _ErroresValidacion(this.errores);
  final List<Map<String, String>> errores;
}
```

```dart
// Uso en un handler
Future<Response> _crearUsuario(Request req) async {
  final body = jsonDecode(await req.readAsString()) as Map<String, dynamic>;

  Validador()
      .email(body['email'] as String? ?? '', 'email')
      .password(body['password'] as String? ?? '', 'password')
      .texto(body['nombre'] as String? ?? '', 'nombre',
             minLength: 2, maxLength: 100)
      .lanzarSiHayErrores();

  // ...
}
```

```dart
// Middleware que captura errores de validación
Middleware manejarValidacion() {
  return (Handler next) {
    return (Request req) async {
      try {
        return await next(req);
      } on _ErroresValidacion catch (e) {
        return Response(422,
            body: jsonEncode({'errores': e.errores}),
            headers: {'content-type': 'application/json'});
      }
    };
  };
}
```

## Prevención de inyección SQL

La regla es simple: **usa siempre consultas parametrizadas**, nunca interpolación de strings.

```dart
// INCORRECTO: vulnerable a SQL injection
final query = "SELECT * FROM usuarios WHERE email = '${req.email}'";
// Un email como: ' OR '1'='1  vacía la tabla entera

// CORRECTO: parametrizado
await conn.execute(
  'SELECT * FROM usuarios WHERE email = \$1',
  parameters: [req.email],
);
```

## Prevención de enumeración de usuarios

Si el login devuelve mensajes distintos para "usuario no existe" vs "contraseña incorrecta", un atacante puede enumerar qué emails están registrados:

```dart
// INCORRECTO: revela si el email existe
if (usuario == null) return Response(404, body: 'Usuario no encontrado');
if (!checkpw(password, usuario.hash)) return Response(401, body: 'Contraseña incorrecta');

// CORRECTO: mismo mensaje para ambos casos + tiempo constante
Future<Response> login(Request req) async {
  final body = jsonDecode(await req.readAsString());
  final email = body['email'] as String;
  final password = body['password'] as String;

  final usuario = await _repo.porEmail(email);
  // Siempre ejecuta checkpw para que el tiempo de respuesta sea constante
  final hashFalso = r'$2b$12$invalidhashfortimingnnnnnnnnnnnnnnnnn';
  final hashAVerificar = usuario?.passwordHash ?? hashFalso;
  final valido = BCrypt.checkpw(password, hashAVerificar);

  if (usuario == null || !valido) {
    return Response(401, body: '{"error":"Credenciales invalidas"}',
        headers: {'content-type': 'application/json'});
  }
  // ...
}
```

## HTTPS y certificados TLS

En producción el TLS lo gestiona el proxy inverso (nginx, Caddy, Load Balancer del cloud), no el servidor Dart directamente. El servidor escucha en HTTP interno y el proxy termina el TLS:

```
Cliente → HTTPS:443 → [nginx/Caddy TLS] → HTTP:8080 → [Servidor Dart]
```

Si necesitas TLS directo en Dart (sin proxy):

```dart
import 'dart:io';
import 'package:shelf/shelf_io.dart' as io;

void main() async {
  final context = SecurityContext()
    ..useCertificateChain('/ruta/cert.pem')
    ..usePrivateKey('/ruta/key.pem');

  await io.serve(handler, InternetAddress.anyIPv4, 443,
      securityContext: context);
}
```

## Gestión segura de secretos

```dart
// INCORRECTO: secret hardcodeado en el código
const _secret = SecretKey('mi_password');

// CORRECTO: leído de variables de entorno con fallo explícito si falta
SecretKey _leerSecret() {
  final valor = Platform.environment['JWT_SECRET'];
  if (valor == null || valor.length < 32) {
    throw StateError(
        'JWT_SECRET debe estar definido y tener al menos 32 caracteres');
  }
  return SecretKey(valor);
}
```

Herramientas recomendadas para gestión de secretos en cloud:
- **Google Secret Manager** — GCP
- **AWS Secrets Manager** — AWS
- **HashiCorp Vault** — agnóstico al cloud
- **Doppler** — SaaS multiplataforma

## Pipeline de seguridad completo

```dart
final handler = Pipeline()
    .addMiddleware(manejarErrores())        // más externo: captura todo
    .addMiddleware(securityHeaders())       // cabeceras en todas las respuestas
    .addMiddleware(rateLimiter())           // limita peticiones por IP
    .addMiddleware(logRequests())           // registra accesos
    .addMiddleware(cors(origenes: [...]))   // cabeceras CORS
    .addMiddleware(manejarValidacion())     // errores 422 de validación
    .addHandler(router.call);
```

## Buenas prácticas

- El principio de mínimo privilegio: cada token JWT solo debe tener los permisos que necesita, no más.
- Devuelve siempre `application/json` en respuestas de error; nunca devuelvas stack traces al cliente.
- Aplica rate limiting más estricto a endpoints de autenticación (`/login`, `/registro`, `/renovar`).
- Usa `dart analyze` con el paquete `lints` habilitado; muchos problemas de seguridad se detectan en análisis estático.
- Audita las dependencias periódicamente: `dart pub outdated` y revisa los advisories en pub.dev.

## Errores comunes

- Confiar en el header `x-forwarded-for` sin validarlo: puede ser falsificado si no viene de un proxy de confianza.
- Usar `Math.random()` para generar tokens o nonces: no es criptográficamente seguro. Usa `dart:math Random.secure()`.
- Almacenar el JWT secret en el código fuente o en el `pubspec.yaml`.
- No limitar el tamaño máximo del body: un atacante puede enviar un JSON de 100 MB para agotar la memoria.

```dart
// Limitar tamaño del body (agrega a la pipeline)
Middleware limitarBody({int maxBytes = 1024 * 1024}) { // 1 MB
  return (Handler next) {
    return (Request req) async {
      final longitud = int.tryParse(req.headers['content-length'] ?? '');
      if (longitud != null && longitud > maxBytes) {
        return Response(413, body: '{"error":"Payload demasiado grande"}',
            headers: {'content-type': 'application/json'});
      }
      return next(req);
    };
  };
}
```
