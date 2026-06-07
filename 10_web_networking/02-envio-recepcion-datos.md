# 2. Envio y recepcion de datos

## Introduccion

El envio y la recepcion de datos cubren los diferentes formatos que una aplicacion puede intercambiar con un servidor: JSON estructurado, datos de formulario, archivos multipart y respuestas binarias o en streaming. Dart y `package:http` 1.x manejan todos estos casos.

## Explicacion

- Para enviar JSON: usa `jsonEncode` y el header `Content-Type: application/json; charset=UTF-8`.
- Para datos de formulario (`application/x-www-form-urlencoded`): pasa un `Map<String, String>` directamente al parametro `body`.
- Para subir archivos: usa `http.MultipartRequest`.
- Las respuestas se leen como `response.body` (String UTF-8), `response.bodyBytes` (Uint8List) o como `Stream<List<int>>` desde `StreamedResponse`.
- Para descargas grandes, usa `client.send(request)` y procesa el stream sin cargar todo en memoria.

## Ejemplo: envio de JSON (POST)

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() async {
  final url = Uri.parse('https://jsonplaceholder.typicode.com/posts');
  final cuerpo = jsonEncode({
    'title': 'Nuevo post',
    'body': 'Contenido del post',
    'userId': 1,
  });

  final respuesta = await http.post(
    url,
    headers: {'Content-Type': 'application/json; charset=UTF-8'},
    body: cuerpo,
  );

  print('Status: ${respuesta.statusCode}');
  final creado = jsonDecode(respuesta.body) as Map<String, dynamic>;
  print('ID creado: ${creado['id']}');
}
```

## Ejemplo: datos de formulario (form-urlencoded)

```dart
import 'package:http/http.dart' as http;

void main() async {
  final url = Uri.parse('https://httpbin.org/post');
  final respuesta = await http.post(
    url,
    body: {'campo1': 'valor1', 'campo2': 'valor2'},
    // Content-Type se establece automaticamente como application/x-www-form-urlencoded
  );
  print(respuesta.body);
}
```

## Ejemplo: subida de archivos con MultipartRequest

```dart
import 'package:http/http.dart' as http;
import 'dart:io';

void main() async {
  final url = Uri.parse('https://httpbin.org/post');
  final request = http.MultipartRequest('POST', url);

  // Agregar campo de texto
  request.fields['descripcion'] = 'Imagen de perfil';

  // Agregar archivo desde disco
  request.files.add(
    await http.MultipartFile.fromPath(
      'archivo',           // nombre del campo en el formulario
      'ruta/imagen.png',   // ruta local del archivo
      // filename se detecta automaticamente desde la ruta
    ),
  );

  // Agregar archivo desde bytes en memoria
  request.files.add(
    http.MultipartFile.fromBytes(
      'datos',
      [72, 111, 108, 97], // bytes de "Hola"
      filename: 'datos.bin',
    ),
  );

  final respuesta = await request.send();
  print('Status: ${respuesta.statusCode}');
  print(await respuesta.stream.bytesToString());
}
```

## Ejemplo: descarga en streaming (sin cargar todo en memoria)

```dart
import 'package:http/http.dart' as http;
import 'dart:io';

void main() async {
  final client = http.Client();
  try {
    final request = http.Request(
      'GET',
      Uri.parse('https://www.w3.org/TR/PNG/iso_8859-1.txt'),
    );
    final streamed = await client.send(request);

    final archivo = File('descarga.txt');
    final sink = archivo.openWrite();

    await streamed.stream.pipe(sink);
    await sink.close();

    print('Descarga completa: ${archivo.lengthSync()} bytes');
  } finally {
    client.close();
  }
}
```

## Ejemplo: recepcion y procesamiento de respuestas

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() async {
  final resp = await http.get(Uri.parse('https://jsonplaceholder.typicode.com/photos'));

  // Como String
  print('Longitud del body: ${resp.body.length}');

  // Como bytes
  print('Bytes recibidos: ${resp.bodyBytes.length}');

  // Leer headers de respuesta
  print('Content-Type: ${resp.headers['content-type']}');

  // Procesar JSON
  final fotos = jsonDecode(resp.body) as List<dynamic>;
  print('Total de fotos: ${fotos.length}');
}
```

## Ejercicios propuestos

1. Envia un objeto JSON con `PUT` para actualizar el post con ID 1.
2. Descarga el contenido de una URL de texto y guardalo en un archivo local usando streaming.
3. Construye un `MultipartRequest` que envie un campo de texto y simule un archivo desde bytes en memoria.

### Soluciones

```dart
// Ejercicio 1
import 'package:http/http.dart' as http;
import 'dart:convert';
void main() async {
  final resp = await http.put(
    Uri.parse('https://jsonplaceholder.typicode.com/posts/1'),
    headers: {'Content-Type': 'application/json; charset=UTF-8'},
    body: jsonEncode({'id': 1, 'title': 'Titulo actualizado', 'body': 'Nuevo contenido', 'userId': 1}),
  );
  print('Status: ${resp.statusCode}');
  print(resp.body);
}

// Ejercicio 2
import 'package:http/http.dart' as http;
import 'dart:io';
void main() async {
  final client = http.Client();
  try {
    final req = http.Request('GET', Uri.parse('https://www.w3.org/TR/PNG/iso_8859-1.txt'));
    final streamed = await client.send(req);
    final sink = File('resultado.txt').openWrite();
    await streamed.stream.pipe(sink);
    await sink.close();
    print('Guardado');
  } finally {
    client.close();
  }
}

// Ejercicio 3
import 'package:http/http.dart' as http;
import 'dart:convert';
void main() async {
  final url = Uri.parse('https://httpbin.org/post');
  final request = http.MultipartRequest('POST', url)
    ..fields['nombre'] = 'Dart'
    ..files.add(http.MultipartFile.fromBytes(
      'archivo',
      utf8.encode('contenido simulado'),
      filename: 'test.txt',
    ));
  final resp = await request.send();
  print(await resp.stream.bytesToString());
}
```

## Buenas practicas

- Para transferencias grandes usa `client.send` con streaming en lugar de `http.get` que carga todo en memoria.
- Siempre especifica el header `Content-Type` correcto para que el servidor procese correctamente el cuerpo.
- Valida `response.statusCode` antes de intentar decodificar el body.
- Al subir archivos, limita el tamano en el cliente antes de enviar para evitar errores del servidor.
- Usa `response.headers['content-type']` para decidir como procesar la respuesta (JSON, binario, texto).

## Errores comunes

- Enviar un `Map<String, String>` como `body` cuando el servidor espera JSON (olvidar `jsonEncode` y el header).
- Cargar archivos grandes completos en memoria con `fromPath` sin verificar el tamano.
- No cerrar el `StreamSink` despues de piping, dejando el archivo abierto.
- No manejar errores de red al hacer streaming.
