# 2. Envío y recepción de datos

## 📚 Introducción

El envío y recepción de datos es fundamental para la comunicación entre clientes y servidores. Dart facilita este proceso con el paquete `http` y soporte para diferentes formatos.

## 📝 Explicación

- Se pueden enviar datos como JSON, formularios o binarios.
- Las respuestas pueden ser procesadas como texto, JSON, streams, etc.
- Es importante definir correctamente los headers.

## 💻 Ejemplo práctico: envío de datos JSON

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() async {
  var url = Uri.parse('https://jsonplaceholder.typicode.com/posts');
  var respuesta = await http.post(url,
      body: jsonEncode({'title': 'foo', 'body': 'bar', 'userId': 1}),
      headers: {'Content-Type': 'application/json'});
  print(respuesta.body);
}
```

## Ejemplo avanzado: envío de archivos

```dart
import 'package:http/http.dart' as http;
import 'dart:io';

void main() async {
  var url = Uri.parse('https://api.ejemplo.com/upload');
  var request = http.MultipartRequest('POST', url);
  request.files.add(await http.MultipartFile.fromPath('archivo', 'ruta/archivo.txt'));
  var respuesta = await request.send();
  print('Status: ${respuesta.statusCode}');
}
```

## Ejemplo avanzado: recepción de streams

```dart
import 'package:http/http.dart' as http;

void main() async {
  var url = Uri.parse('https://jsonplaceholder.typicode.com/photos');
  var respuesta = await http.get(url);
  print(respuesta.bodyBytes.length);
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Envía datos de formulario usando POST.
2. Descarga un archivo y guarda su contenido localmente.

### Soluciones

```dart
// Ejercicio 1
import 'package:http/http.dart' as http;
void main() async {
  var url = Uri.parse('https://httpbin.org/post');
  var resp = await http.post(url, body: {'campo': 'valor'});
  print(resp.body);
}

// Ejercicio 2
import 'package:http/http.dart' as http;
import 'dart:io';
void main() async {
  var url = Uri.parse('https://www.w3.org/TR/PNG/iso_8859-1.txt');
  var resp = await http.get(url);
  var archivo = File('descarga.txt');
  await archivo.writeAsBytes(resp.bodyBytes);
}
```

## ✅ Buenas prácticas

- Define correctamente los headers según el tipo de datos.
- Valida la respuesta antes de procesar datos.

## ⚠️ Errores comunes

- No manejar errores de red.
- Enviar datos en formato incorrecto.
