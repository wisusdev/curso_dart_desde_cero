# 1. Uso de HTTP en Dart

## Introduccion

El protocolo HTTP es la base de la comunicacion en la web. Dart ofrece `package:http` 1.x como la solucion recomendada para aplicaciones Dart y Flutter. Para casos avanzados en plataformas nativas, `dart:io HttpClient` da control total sobre la conexion.

## Explicacion

- `package:http` 1.x expone funciones de conveniencia (`http.get`, `http.post`, etc.) y la clase `Client` para multiples peticiones.
- `http.Client` es preferible para peticiones repetidas: reutiliza conexiones y debe cerrarse al terminar.
- `Response` contiene `statusCode`, `body` (String), `bodyBytes` (Uint8List) y `headers`.
- Con Dart 3, el `switch` con pattern matching sobre enteros permite manejar rangos de codigos HTTP de forma expresiva.
- `dart:io HttpClient` esta disponible solo en plataformas nativas (no en Flutter web) y ofrece control sobre SSL, proxies y timeouts a nivel de socket.

```yaml
dependencies:
  http: ^1.2.0
```

## Ejemplo practico basico

```dart
import 'package:http/http.dart' as http;

void main() async {
  final url = Uri.parse('https://jsonplaceholder.typicode.com/posts/1');
  final respuesta = await http.get(url);
  print('Status: ${respuesta.statusCode}');
  print(respuesta.body);
}
```

## Ejemplo: Client reutilizable con manejo de errores

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() async {
  final client = http.Client();
  try {
    final resp = await client.get(
      Uri.parse('https://jsonplaceholder.typicode.com/posts/1'),
      headers: {'Accept': 'application/json'},
    );

    switch (resp.statusCode) {
      case 200:
        final datos = jsonDecode(resp.body) as Map<String, dynamic>;
        print(datos['title']);
      case 404:
        print('Recurso no encontrado');
      case >= 500:
        print('Error del servidor: ${resp.statusCode}');
      default:
        print('Respuesta inesperada: ${resp.statusCode}');
    }
  } on http.ClientException catch (e) {
    print('Error de red: $e');
  } finally {
    client.close();
  }
}
```

## Ejemplo: patron interceptor / middleware

En proyectos reales se encapsula la logica comun (autenticacion, logging, reintentos) en una clase que envuelve `http.Client`:

```dart
import 'package:http/http.dart' as http;

class AuthClient extends http.BaseClient {
  AuthClient(this._inner, this._token);

  final http.Client _inner;
  final String _token;

  @override
  Future<http.StreamedResponse> send(http.BaseRequest request) {
    request.headers['Authorization'] = 'Bearer $_token';
    request.headers['Accept'] = 'application/json';
    return _inner.send(request);
  }
}

void main() async {
  final client = AuthClient(http.Client(), 'mi-token-secreto');
  try {
    final resp = await client.get(Uri.parse('https://api.ejemplo.com/perfil'));
    print(resp.body);
  } finally {
    client.close();
  }
}
```

## Ejemplo: reintentos con backoff exponencial

```dart
import 'package:http/http.dart' as http;

Future<http.Response> getConReintentos(
  Uri url, {
  int maxIntentos = 3,
}) async {
  var intento = 0;
  while (true) {
    try {
      final resp = await http.get(url);
      if (resp.statusCode < 500 || intento >= maxIntentos - 1) {
        return resp;
      }
    } on http.ClientException {
      if (intento >= maxIntentos - 1) rethrow;
    }
    final espera = Duration(seconds: 1 << intento); // 1s, 2s, 4s
    print('Reintento ${intento + 1} en ${espera.inSeconds}s...');
    await Future.delayed(espera);
    intento++;
  }
}

void main() async {
  final resp = await getConReintentos(
    Uri.parse('https://jsonplaceholder.typicode.com/posts/1'),
  );
  print(resp.statusCode);
}
```

## Ejemplo: peticion pesada en Isolate

Para peticiones que procesan grandes volumenes de datos y no deben bloquear la UI:

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';
import 'dart:isolate';

Future<List<String>> cargarTitulosEnBackground(String urlStr) async {
  return Isolate.run(() async {
    final resp = await http.get(Uri.parse(urlStr));
    final lista = jsonDecode(resp.body) as List<dynamic>;
    return lista.map((e) => e['title'] as String).toList();
  });
}

void main() async {
  final titulos = await cargarTitulosEnBackground(
    'https://jsonplaceholder.typicode.com/posts',
  );
  print('Total: ${titulos.length}');
  print(titulos.first);
}
```

## Ejercicios propuestos

1. Realiza una peticion GET a `https://jsonplaceholder.typicode.com/users` usando `http.Client` y cierra el cliente correctamente.
2. Implementa una clase `LoggingClient` que extienda `http.BaseClient` e imprima cada URL solicitada antes de enviar la peticion.
3. Usa `Isolate.run` para descargar y procesar una lista de posts en background.

### Soluciones

```dart
// Ejercicio 1
import 'package:http/http.dart' as http;
void main() async {
  final client = http.Client();
  try {
    final resp = await client.get(Uri.parse('https://jsonplaceholder.typicode.com/users'));
    print('Status: ${resp.statusCode}, bytes: ${resp.bodyBytes.length}');
  } finally {
    client.close();
  }
}

// Ejercicio 2
import 'package:http/http.dart' as http;
class LoggingClient extends http.BaseClient {
  LoggingClient(this._inner);
  final http.Client _inner;
  @override
  Future<http.StreamedResponse> send(http.BaseRequest request) {
    print('GET ${request.url}');
    return _inner.send(request);
  }
}
void main() async {
  final client = LoggingClient(http.Client());
  try {
    await client.get(Uri.parse('https://jsonplaceholder.typicode.com/posts/1'));
  } finally {
    client.close();
  }
}

// Ejercicio 3
import 'package:http/http.dart' as http;
import 'dart:convert';
import 'dart:isolate';
void main() async {
  final titulos = await Isolate.run(() async {
    final resp = await http.get(Uri.parse('https://jsonplaceholder.typicode.com/posts'));
    return (jsonDecode(resp.body) as List).map((e) => e['title'] as String).toList();
  });
  print(titulos.take(3).join('\n'));
}
```

## Buenas practicas

- Usa `http.Client` en lugar de las funciones sueltas cuando hagas mas de una peticion.
- Implementa `http.BaseClient` para logica transversal (auth, logging, reintentos).
- Cierra siempre el cliente en un bloque `finally`.
- Usa backoff exponencial para reintentos y evita saturar el servidor.
- Delega procesamiento pesado de respuestas a un `Isolate` para no bloquear el hilo principal.

## Errores comunes

- No cerrar `http.Client`, causando fugas de conexiones.
- Reintentar inmediatamente sin espera, causando rate limiting o bans del servidor.
- Bloquear el hilo principal con procesamiento intensivo de grandes respuestas JSON.
- No diferenciar errores de red (`ClientException`) de respuestas HTTP con error (`4xx`/`5xx`).
