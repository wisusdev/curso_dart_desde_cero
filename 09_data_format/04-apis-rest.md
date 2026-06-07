# 4. Comunicacion con APIs REST

## Introduccion

Dart permite consumir APIs REST usando `package:http` 1.x. Esta version simplifica la API y introduce `Client` como objeto reutilizable para multiples peticiones. Es compatible con Dart nativo, Flutter y la web.

## Explicacion

- Agrega `http: ^1.2.0` en `pubspec.yaml`.
- `http.get`, `http.post`, etc. son funciones de conveniencia para peticiones puntuales.
- `http.Client()` es el objeto recomendado para multiples peticiones; debe cerrarse con `.close()`.
- `Response` contiene `statusCode`, `body`, `bodyBytes` y `headers`.
- Usa `jsonDecode(response.body)` de `dart:convert` para procesar respuestas JSON.
- En Dart 3, el pattern matching con `switch` sobre `statusCode` mejora la legibilidad del manejo de errores.

```yaml
dependencies:
  http: ^1.2.0
```

## Ejemplo practico basico: GET

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() async {
  final url = Uri.parse('https://jsonplaceholder.typicode.com/posts/1');
  final respuesta = await http.get(url);

  if (respuesta.statusCode == 200) {
    final datos = jsonDecode(respuesta.body) as Map<String, dynamic>;
    print(datos['title']);
  } else {
    print('Error: ${respuesta.statusCode}');
  }
}
```

## Ejemplo: POST con JSON y headers

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() async {
  final url = Uri.parse('https://jsonplaceholder.typicode.com/posts');
  final cuerpo = jsonEncode({'title': 'Nuevo post', 'body': 'Contenido', 'userId': 1});

  final respuesta = await http.post(
    url,
    headers: {
      'Content-Type': 'application/json; charset=UTF-8',
      'Accept': 'application/json',
    },
    body: cuerpo,
  );

  if (respuesta.statusCode == 201) {
    final creado = jsonDecode(respuesta.body) as Map<String, dynamic>;
    print('Creado con id: ${creado['id']}');
  } else {
    print('Error: ${respuesta.statusCode}');
  }
}
```

## Ejemplo: Client reutilizable y manejo de errores con pattern matching

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

Future<void> obtenerUsuarios(http.Client client) async {
  final url = Uri.parse('https://jsonplaceholder.typicode.com/users');

  try {
    final resp = await client.get(url, headers: {'Accept': 'application/json'});

    switch (resp.statusCode) {
      case 200:
        final lista = jsonDecode(resp.body) as List<dynamic>;
        for (final u in lista) {
          print('${u['id']}: ${u['name']}');
        }
      case 401:
        print('No autorizado. Verifica tu token.');
      case 404:
        print('Recurso no encontrado.');
      case >= 500:
        print('Error del servidor: ${resp.statusCode}');
      default:
        print('Respuesta inesperada: ${resp.statusCode}');
    }
  } on http.ClientException catch (e) {
    print('Error de red: $e');
  } catch (e) {
    print('Error inesperado: $e');
  }
}

void main() async {
  final client = http.Client();
  try {
    await obtenerUsuarios(client);
  } finally {
    client.close(); // siempre cerrar el cliente
  }
}
```

## Ejemplo: autenticacion Bearer y headers personalizados

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

Future<Map<String, dynamic>?> obtenerPerfil(String token) async {
  final url = Uri.parse('https://api.ejemplo.com/perfil');
  final resp = await http.get(
    url,
    headers: {
      'Authorization': 'Bearer $token',
      'Accept': 'application/json',
      'X-App-Version': '2.0',
    },
  );

  if (resp.statusCode == 200) {
    return jsonDecode(resp.body) as Map<String, dynamic>;
  }
  return null;
}
```

## Ejemplo: PUT y DELETE

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() async {
  final client = http.Client();

  try {
    // PUT - actualizar un recurso
    final putResp = await client.put(
      Uri.parse('https://jsonplaceholder.typicode.com/posts/1'),
      headers: {'Content-Type': 'application/json; charset=UTF-8'},
      body: jsonEncode({'id': 1, 'title': 'Titulo actualizado', 'body': 'Nuevo cuerpo', 'userId': 1}),
    );
    print('PUT status: ${putResp.statusCode}');

    // DELETE - eliminar un recurso
    final deleteResp = await client.delete(
      Uri.parse('https://jsonplaceholder.typicode.com/posts/1'),
    );
    print('DELETE status: ${deleteResp.statusCode}');
  } finally {
    client.close();
  }
}
```

## Ejercicios propuestos

1. Realiza una peticion GET a `https://jsonplaceholder.typicode.com/todos` y muestra los primeros 5 items.
2. Envía datos en formato JSON usando POST con el header `Content-Type` correcto.
3. Implementa una funcion `delete` que elimine un post por ID y maneje los errores con pattern matching.

### Soluciones

```dart
// Ejercicio 1
import 'package:http/http.dart' as http;
import 'dart:convert';
void main() async {
  final resp = await http.get(Uri.parse('https://jsonplaceholder.typicode.com/todos'));
  final lista = jsonDecode(resp.body) as List<dynamic>;
  for (final item in lista.take(5)) {
    print('${item['id']}: ${item['title']}');
  }
}

// Ejercicio 2
import 'package:http/http.dart' as http;
import 'dart:convert';
void main() async {
  final url = Uri.parse('https://jsonplaceholder.typicode.com/posts');
  final resp = await http.post(
    url,
    headers: {'Content-Type': 'application/json; charset=UTF-8'},
    body: jsonEncode({'title': 'Nuevo', 'body': 'Texto', 'userId': 1}),
  );
  print('Status: ${resp.statusCode}');
  print(resp.body);
}

// Ejercicio 3
import 'package:http/http.dart' as http;
Future<void> eliminarPost(int id) async {
  final resp = await http.delete(
    Uri.parse('https://jsonplaceholder.typicode.com/posts/$id'),
  );
  switch (resp.statusCode) {
    case 200:
      print('Post $id eliminado');
    case 404:
      print('Post $id no encontrado');
    default:
      print('Error: ${resp.statusCode}');
  }
}
void main() async => eliminarPost(1);
```

## Buenas practicas

- Usa `http.Client()` para multiples peticiones y cierra el cliente en un bloque `finally`.
- Siempre especifica `Content-Type: application/json; charset=UTF-8` al enviar JSON.
- Usa pattern matching de Dart 3 sobre `statusCode` para manejar errores de forma clara y exhaustiva.
- Separa la logica de red en servicios o repositorios; no pongas llamadas HTTP directamente en la UI.
- Captura `http.ClientException` para errores de red (sin conexion, timeout, etc.).

## Errores comunes

- No validar la respuesta antes de intentar decodificar el body.
- No cerrar el `http.Client`, lo que puede causar fugas de recursos.
- Enviar datos de formulario cuando la API espera JSON (olvidar el header `Content-Type`).
- No manejar excepciones de red con `try/catch`.
