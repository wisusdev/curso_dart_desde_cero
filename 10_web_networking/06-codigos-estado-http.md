# 6. Codigos de estado HTTP

## Introduccion

Los codigos de estado HTTP son numeros de tres digitos que el servidor incluye en cada respuesta para indicar el resultado de la peticion. Interpretarlos correctamente es fundamental para implementar un manejo de errores robusto. Dart 3 ofrece pattern matching que hace el manejo de rangos de codigos mucho mas expresivo.

## Explicacion

Los codigos se agrupan en cinco clases:

| Rango | Clase         | Significado                                      |
|-------|---------------|--------------------------------------------------|
| 1xx   | Informacional | Peticion recibida, procesando                    |
| 2xx   | Exito         | Peticion completada correctamente                |
| 3xx   | Redireccion   | Se requiere accion adicional del cliente         |
| 4xx   | Error cliente | El cliente envio una peticion incorrecta         |
| 5xx   | Error servidor| El servidor no pudo procesar la peticion         |

Los codigos mas comunes en APIs REST:

- `200 OK` - Peticion exitosa (GET, PUT, PATCH, DELETE).
- `201 Created` - Recurso creado exitosamente (POST).
- `204 No Content` - Exito sin cuerpo de respuesta (DELETE).
- `301 / 302` - Redireccion permanente / temporal.
- `304 Not Modified` - El recurso no cambio; usar cache local.
- `400 Bad Request` - Datos invalidos o malformados.
- `401 Unauthorized` - No autenticado; se requieren credenciales.
- `403 Forbidden` - Autenticado pero sin permisos.
- `404 Not Found` - Recurso no existe.
- `409 Conflict` - Conflicto con el estado actual del recurso.
- `422 Unprocessable Entity` - Datos semanticamente invalidos.
- `429 Too Many Requests` - Rate limiting; esperar antes de reintentar.
- `500 Internal Server Error` - Error generico del servidor.
- `503 Service Unavailable` - Servidor sobrecargado o en mantenimiento.

## Ejemplo: pattern matching de Dart 3 sobre statusCode

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

Future<Map<String, dynamic>> obtenerPost(int id) async {
  final resp = await http.get(
    Uri.parse('https://jsonplaceholder.typicode.com/posts/$id'),
  );

  return switch (resp.statusCode) {
    200 => jsonDecode(resp.body) as Map<String, dynamic>,
    404 => throw Exception('Post $id no encontrado'),
    401 => throw Exception('No autorizado'),
    403 => throw Exception('Sin permisos'),
    429 => throw Exception('Demasiadas peticiones, intenta mas tarde'),
    >= 500 => throw Exception('Error del servidor: ${resp.statusCode}'),
    _ => throw Exception('Respuesta inesperada: ${resp.statusCode}'),
  };
}

void main() async {
  try {
    final post = await obtenerPost(1);
    print(post['title']);
  } catch (e) {
    print('Error: $e');
  }
}
```

## Ejemplo: manejador de errores centralizado

```dart
import 'package:http/http.dart' as http;

class HttpException implements Exception {
  const HttpException(this.statusCode, this.mensaje);
  final int statusCode;
  final String mensaje;
  @override
  String toString() => 'HttpException($statusCode): $mensaje';
}

void verificarRespuesta(http.Response resp) {
  switch (resp.statusCode) {
    case >= 200 && < 300:
      return; // exito, no hacer nada
    case 400:
      throw const HttpException(400, 'Peticion incorrecta');
    case 401:
      throw const HttpException(401, 'Autenticacion requerida');
    case 403:
      throw const HttpException(403, 'Acceso denegado');
    case 404:
      throw const HttpException(404, 'Recurso no encontrado');
    case 409:
      throw const HttpException(409, 'Conflicto con el estado actual');
    case 422:
      throw const HttpException(422, 'Datos invalidos');
    case 429:
      throw const HttpException(429, 'Limite de peticiones excedido');
    case >= 500:
      throw HttpException(resp.statusCode, 'Error interno del servidor');
    default:
      throw HttpException(resp.statusCode, 'Respuesta inesperada');
  }
}

void main() async {
  final resp = await http.get(
    Uri.parse('https://jsonplaceholder.typicode.com/posts/1'),
  );
  try {
    verificarRespuesta(resp);
    print('Exito: ${resp.body.substring(0, 50)}...');
  } on HttpException catch (e) {
    print('Error HTTP: $e');
  }
}
```

## Ejemplo: manejo de 429 con Retry-After

```dart
import 'package:http/http.dart' as http;

Future<http.Response> getConRateLimit(Uri url) async {
  while (true) {
    final resp = await http.get(url);

    if (resp.statusCode == 429) {
      final retryAfter = resp.headers['retry-after'];
      final segundos = int.tryParse(retryAfter ?? '') ?? 5;
      print('Rate limited. Esperando $segundos segundos...');
      await Future.delayed(Duration(seconds: segundos));
      continue;
    }

    return resp;
  }
}

void main() async {
  final resp = await getConRateLimit(
    Uri.parse('https://jsonplaceholder.typicode.com/posts'),
  );
  print('Status: ${resp.statusCode}');
}
```

## Ejemplo: distincion entre errores de cliente y servidor

```dart
import 'package:http/http.dart' as http;

bool esErrorCliente(int code) => code >= 400 && code < 500;
bool esErrorServidor(int code) => code >= 500;
bool esExito(int code) => code >= 200 && code < 300;

void clasificar(http.Response resp) {
  final code = resp.statusCode;
  if (esExito(code)) {
    print('Exito ($code)');
  } else if (esErrorCliente(code)) {
    print('Error del cliente ($code): revisa la peticion');
  } else if (esErrorServidor(code)) {
    print('Error del servidor ($code): reintenta mas tarde');
  }
}
```

## Ejercicios propuestos

1. Realiza una peticion y muestra un mensaje descriptivo para cada clase de codigo (2xx, 4xx, 5xx).
2. Implementa una funcion que reintente automaticamente peticiones que devuelven 503, hasta 3 veces.
3. Usa pattern matching de Dart 3 para manejar los codigos 200, 201, 204 con logica diferente en cada caso.

### Soluciones

```dart
// Ejercicio 1
import 'package:http/http.dart' as http;
void main() async {
  final resp = await http.get(Uri.parse('https://jsonplaceholder.typicode.com/posts/1'));
  final code = resp.statusCode;
  switch (code) {
    case >= 200 && < 300:
      print('Exito: $code');
    case >= 400 && < 500:
      print('Error del cliente: $code - revisa la peticion');
    case >= 500:
      print('Error del servidor: $code - reintenta mas tarde');
    default:
      print('Codigo: $code');
  }
}

// Ejercicio 2
import 'package:http/http.dart' as http;
Future<http.Response?> getConReintentos503(Uri url, {int max = 3}) async {
  for (var i = 0; i < max; i++) {
    final resp = await http.get(url);
    if (resp.statusCode != 503) return resp;
    await Future.delayed(Duration(seconds: 1 << i));
  }
  return null;
}

// Ejercicio 3
import 'package:http/http.dart' as http;
import 'dart:convert';
void main() async {
  final resp = await http.post(
    Uri.parse('https://jsonplaceholder.typicode.com/posts'),
    headers: {'Content-Type': 'application/json'},
    body: jsonEncode({'title': 'test', 'body': 'body', 'userId': 1}),
  );
  switch (resp.statusCode) {
    case 200:
      print('Actualizado: ${resp.body}');
    case 201:
      final creado = jsonDecode(resp.body) as Map<String, dynamic>;
      print('Creado con ID: ${creado['id']}');
    case 204:
      print('Eliminado correctamente');
    default:
      print('Otro codigo: ${resp.statusCode}');
  }
}
```

## Buenas practicas

- Verifica siempre el `statusCode` antes de procesar el body.
- Usa pattern matching de Dart 3 con rangos (`>= 500`, `>= 400 && < 500`) para codigo mas limpio.
- Implementa manejo distinto para errores recuperables (503, 429) y errores definitivos (400, 404).
- Respeta el header `Retry-After` en respuestas 429 en lugar de usar un tiempo fijo.
- Registra (log) los codigos de error con el body de la respuesta para facilitar la depuracion.

## Errores comunes

- Ignorar el `statusCode` y asumir que toda respuesta es exitosa.
- No diferenciar entre `401` (no autenticado) y `403` (sin permisos); requieren acciones distintas.
- Reintentar peticiones `400` o `404`; son errores definitivos que no se resuelven con reintentos.
- Registrar en logs el body completo de respuestas de error que puedan contener datos sensibles.
