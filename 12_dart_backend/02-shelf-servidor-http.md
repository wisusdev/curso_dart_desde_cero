# 2. Shelf: servidor HTTP oficial

## Introducción

Shelf es el paquete HTTP oficial del equipo de Dart. Su diseño es funcional y componible: un servidor es una cadena de funciones `Handler` que transforman `Request` en `Response`. No hay magia ni reflexión, solo funciones puras.

## Conceptos clave

| Concepto | Descripción |
| --- | --- |
| `Handler` | `typedef Handler = FutureOr<Response> Function(Request)` |
| `Request` | Petición HTTP inmutable con método, URL, headers y body |
| `Response` | Respuesta HTTP con status, headers y body |
| `Middleware` | Función que envuelve un `Handler`: `Handler Function(Handler)` |
| `Pipeline` | Cadena de middlewares que termina en un handler |
| `Cascade` | Prueba varios handlers en orden; usa el primero que no devuelva 404 |

## Ejemplo básico

```dart
// bin/server.dart
import 'dart:io';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as io;

Response _handler(Request request) {
  return Response.ok('Hola desde Shelf!');
}

void main() async {
  final servidor = await io.serve(_handler, InternetAddress.anyIPv4, 8080);
  print('Servidor en http://localhost:${servidor.port}');
}
```

```bash
dart run bin/server.dart
curl http://localhost:8080   # Hola desde Shelf!
```

## Request: leer datos de la petición

```dart
Future<Response> handler(Request request) async {
  // Método HTTP
  print(request.method); // GET, POST, etc.

  // URL y path
  print(request.url);           // Uri completo
  print(request.url.path);      // /usuarios/42
  print(request.url.queryParameters); // {'page': '1'}

  // Headers
  final tipo = request.headers['content-type'];

  // Body como String
  final cuerpo = await request.readAsString();

  // Body como bytes
  final bytes = await request.read().toList();

  return Response.ok('OK');
}
```

## Response: construir respuestas

```dart
import 'dart:convert';

Response respuestaJson(Map<String, dynamic> datos) {
  return Response.ok(
    jsonEncode(datos),
    headers: {'content-type': 'application/json'},
  );
}

// Códigos de estado comunes
Response.ok(body);                     // 200
Response.notFound('No existe');        // 404
Response(201, body: jsonEncode(obj));  // 201 Created
Response(400, body: 'Datos invalidos'); // 400 Bad Request
Response(500, body: 'Error interno');   // 500
```

## Pipeline: encadenar middleware

```dart
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as io;

// Middleware de logging incluido en shelf
Middleware loggerMiddleware = logRequests();

// Middleware personalizado: medir tiempo de respuesta
Middleware tiempoRespuesta() {
  return (Handler next) {
    return (Request request) async {
      final inicio = DateTime.now();
      final response = await next(request);
      final duracion = DateTime.now().difference(inicio);
      print('${request.method} ${request.url} -> ${response.statusCode} (${duracion.inMilliseconds}ms)');
      return response;
    };
  };
}

void main() async {
  final handler = Pipeline()
      .addMiddleware(logRequests())     // middleware de shelf
      .addMiddleware(tiempoRespuesta()) // middleware personalizado
      .addHandler(_miHandler);

  await io.serve(handler, 'localhost', 8080);
}

Response _miHandler(Request req) => Response.ok('OK');
```

## Cascade: múltiples handlers

```dart
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as io;
import 'dart:io' as dart_io;

// Sirve archivos estáticos; si no existe devuelve 404 y Cascade prueba el siguiente
Handler archivosEstaticos = createStaticHandler('public', defaultDocument: 'index.html');

Response apiHandler(Request req) {
  if (req.url.path.startsWith('api/')) return Response.ok('API');
  return Response.notFound('No encontrado');
}

void main() async {
  final handler = Cascade()
      .add(archivosEstaticos)
      .add(apiHandler)
      .handler;

  await io.serve(handler, 'localhost', 8080);
}
```

## Ejercicios propuestos

1. Crea un servidor que responda con la fecha y hora actual en JSON cuando se hace GET a `/hora`.
2. Agrega un middleware que rechace todas las peticiones que no incluyan el header `X-API-Key: secreto` con una respuesta `401`.

### Soluciones

```dart
// Ejercicio 1
import 'dart:convert';
import 'dart:io';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as io;

Response horaHandler(Request req) {
  if (req.url.path != 'hora') return Response.notFound('No encontrado');
  return Response.ok(
    jsonEncode({'hora': DateTime.now().toIso8601String()}),
    headers: {'content-type': 'application/json'},
  );
}

void main() async {
  await io.serve(horaHandler, InternetAddress.anyIPv4, 8080);
}

// Ejercicio 2
Middleware autenticacion() {
  return (Handler next) {
    return (Request req) async {
      if (req.headers['x-api-key'] != 'secreto') {
        return Response(401, body: 'No autorizado');
      }
      return next(req);
    };
  };
}
```

## Buenas prácticas

- Mantén los handlers como funciones puras; mueve la lógica de negocio a servicios separados.
- Devuelve siempre `content-type: application/json` en respuestas JSON.
- Maneja excepciones dentro del handler o con un middleware global de errores.
- Usa `logRequests()` de Shelf en desarrollo; en producción usa un logger estructurado.

## Errores comunes

- Leer el body dos veces: `request.readAsString()` consume el stream; si necesitas leerlo varias veces, guarda el resultado en una variable.
- Olvidar `await` en handlers async; el servidor devolverá una `Future` sin resolver.
- No cerrar el servidor en tests: usa `servidor.close()` en `tearDown`.
