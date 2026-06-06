# 6. Códigos de estado HTTP

## 📚 Introducción

Los códigos de estado HTTP indican el resultado de una petición. Es fundamental interpretarlos correctamente para manejar respuestas y errores.

## 📝 Explicación

- Los códigos 2xx indican éxito, 4xx errores del cliente, 5xx errores del servidor.
- Algunos códigos comunes: 200 (OK), 201 (Creado), 400 (Solicitud incorrecta), 401 (No autorizado), 404 (No encontrado), 500 (Error interno).

## 💻 Ejemplo práctico: manejo de códigos de estado

```dart
import 'package:http/http.dart' as http;

void main() async {
  var url = Uri.parse('https://jsonplaceholder.typicode.com/posts/1');
  var resp = await http.get(url);
  print('Código de estado: ${resp.statusCode}');
  if (resp.statusCode == 200) {
    print('Éxito!');
  } else if (resp.statusCode == 404) {
    print('No encontrado');
  } else {
    print('Error: ${resp.statusCode}');
  }
}
```

## Ejemplo avanzado: manejo de errores personalizados

```dart
void main() async {
  var url = Uri.parse('https://api.ejemplo.com/data');
  var resp = await http.get(url);
  switch (resp.statusCode) {
    case 200:
      print('OK');
      break;
    case 401:
      print('No autorizado');
      break;
    case 500:
      print('Error del servidor');
      break;
    default:
      print('Otro código: ${resp.statusCode}');
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Realiza una petición y muestra un mensaje personalizado según el código de estado.
2. Implementa un manejador de errores para códigos 4xx y 5xx.

### Soluciones

```dart
// Ejercicio 1
import 'package:http/http.dart' as http;
void main() async {
  var url = Uri.parse('https://jsonplaceholder.typicode.com/posts/9999');
  var resp = await http.get(url);
  if (resp.statusCode == 404) {
    print('No encontrado');
  } else {
    print('Código: ${resp.statusCode}');
  }
}

// Ejercicio 2
import 'package:http/http.dart' as http;
void main() async {
  var url = Uri.parse('https://jsonplaceholder.typicode.com/posts/1');
  var resp = await http.get(url);
  if (resp.statusCode >= 400) {
    print('Error: ${resp.statusCode}');
  } else {
    print('OK');
  }
}
```

## ✅ Buenas prácticas

- Siempre verifica el código de estado antes de procesar la respuesta.
- Implementa manejo de errores para todos los casos relevantes.

## ⚠️ Errores comunes

- Ignorar códigos de error.
- No diferenciar entre errores de cliente y servidor.
