# 1. Uso de HTTP en Dart

## 📚 Introducción

El protocolo HTTP es la base de la comunicación en la web. Dart ofrece el paquete `http` para realizar peticiones y consumir servicios web.

## 📝 Explicación

- El paquete `http` permite realizar peticiones GET, POST, PUT, DELETE, etc.
- Las respuestas pueden ser texto, JSON, binarios, etc.
- Es compatible tanto en consola como en Flutter.

## 💻 Ejemplo práctico básico

```dart
import 'package:http/http.dart' as http;

void main() async {
  var url = Uri.parse('https://jsonplaceholder.typicode.com/posts/1');
  var respuesta = await http.get(url);
  print(respuesta.body);
}
```

## Ejemplo avanzado: manejo de errores y estados

```dart
void main() async {
  var url = Uri.parse('https://jsonplaceholder.typicode.com/posts/1');
  try {
    var resp = await http.get(url);
    if (resp.statusCode == 200) {
      print(resp.body);
    } else {
      print('Error: ${resp.statusCode}');
    }
  } catch (e) {
    print('Excepción: $e');
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Realiza una petición GET a una API pública y muestra el resultado.
2. Haz una petición POST enviando datos en formato JSON.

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
