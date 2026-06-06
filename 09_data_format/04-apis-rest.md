# 4. Comunicación con APIs REST

## 📚 Introducción

Dart permite consumir APIs REST usando el paquete `http`. Es fundamental para aplicaciones modernas que interactúan con servicios externos.

## 📝 Explicación

- Usa el paquete `http` para hacer peticiones GET, POST, PUT, DELETE.
- Las respuestas suelen estar en formato JSON.
- Se recomienda manejar errores y estados HTTP.

## 💻 Ejemplo práctico básico

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() async {
  var url = Uri.parse('https://jsonplaceholder.typicode.com/posts/1');
  var respuesta = await http.get(url);
  if (respuesta.statusCode == 200) {
    var datos = jsonDecode(respuesta.body);
    print(datos['title']);
  } else {
    print('Error: ${respuesta.statusCode}');
  }
}
```

## Ejemplo avanzado: POST y manejo de errores

```dart
void main() async {
  var url = Uri.parse('https://jsonplaceholder.typicode.com/posts');
  var respuesta = await http.post(url, body: {'title': 'foo', 'body': 'bar', 'userId': '1'});
  if (respuesta.statusCode == 201) {
    print('Creado: ${respuesta.body}');
  } else {
    print('Error: ${respuesta.statusCode}');
  }
}
```

## Ejemplo avanzado: autenticación y cabeceras

```dart
void main() async {
  var url = Uri.parse('https://api.ejemplo.com/data');
  var respuesta = await http.get(url, headers: {'Authorization': 'Bearer TOKEN'});
  print(respuesta.body);
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Realiza una petición GET a una API pública y muestra el resultado.
2. Envía datos en formato JSON usando POST.

### Soluciones

```dart
// Ejercicio 1
import 'package:http/http.dart' as http;
void main() async {
  var url = Uri.parse('https://jsonplaceholder.typicode.com/users');
  var resp = await http.get(url);
  print(resp.body);
}

// Ejercicio 2
import 'package:http/http.dart' as http;
import 'dart:convert';
void main() async {
  var url = Uri.parse('https://jsonplaceholder.typicode.com/posts');
  var resp = await http.post(url, body: jsonEncode({'title': 'Nuevo', 'body': 'Texto'}), headers: {'Content-Type': 'application/json'});
  print(resp.body);
}
```

## ✅ Buenas prácticas

- Maneja los códigos de estado HTTP.
- Usa try/catch para errores de red.

## ⚠️ Errores comunes

- No validar la respuesta de la API.
- Olvidar cerrar recursos o manejar excepciones.
