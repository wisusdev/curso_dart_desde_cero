# 5. Headers y autenticación HTTP

## 📚 Introducción

Los headers HTTP permiten enviar información adicional en las peticiones y respuestas. Son esenciales para autenticación, control de caché, tipo de contenido, etc.

## 📝 Explicación

- Los headers se definen como pares clave-valor.
- Para autenticación, se usan headers como `Authorization`.
- Es importante validar y proteger la información sensible.

## 💻 Ejemplo práctico: autenticación básica

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() async {
  var url = Uri.parse('https://api.ejemplo.com/privado');
  var credenciales = base64Encode(utf8.encode('usuario:clave'));
  var resp = await http.get(url, headers: {'Authorization': 'Basic $credenciales'});
  print(resp.body);
}
```

## Ejemplo avanzado: autenticación Bearer

```dart
void main() async {
  var url = Uri.parse('https://api.ejemplo.com/privado');
  var resp = await http.get(url, headers: {'Authorization': 'Bearer TOKEN'});
  print(resp.body);
}
```

## Ejemplo avanzado: headers personalizados y control de caché

```dart
void main() async {
  var url = Uri.parse('https://api.ejemplo.com/data');
  var resp = await http.get(url, headers: {
    'X-Cliente': 'CursoDart',
    'Cache-Control': 'no-cache',
  });
  print(resp.body);
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Realiza una petición GET con un header personalizado.
2. Implementa autenticación básica en una petición.

### Soluciones

```dart
// Ejercicio 1
import 'package:http/http.dart' as http;
void main() async {
  var url = Uri.parse('https://httpbin.org/headers');
  var resp = await http.get(url, headers: {'X-Test': 'Valor'});
  print(resp.body);
}

// Ejercicio 2
import 'package:http/http.dart' as http;
import 'dart:convert';
void main() async {
  var url = Uri.parse('https://httpbin.org/basic-auth/user/pass');
  var cred = base64Encode(utf8.encode('user:pass'));
  var resp = await http.get(url, headers: {'Authorization': 'Basic $cred'});
  print(resp.body);
}
```

## ✅ Buenas prácticas

- No expongas tokens o credenciales en el código fuente.
- Usa HTTPS para transmitir información sensible.

## ⚠️ Errores comunes

- Olvidar incluir headers requeridos.
- Exponer información sensible en headers.
