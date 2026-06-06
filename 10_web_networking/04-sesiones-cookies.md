# 4. Manejo de sesiones y cookies en entornos web con Dart

## 📚 Introducción

Las sesiones y cookies permiten mantener el estado entre cliente y servidor. En Dart, se pueden gestionar manualmente o usando frameworks web.

## 📝 Explicación

- Las cookies se envían en los headers HTTP.
- Se pueden leer y escribir cookies desde el servidor y el cliente.
- Para sesiones, se suele usar un identificador almacenado en una cookie.

## 💻 Ejemplo práctico: leer y escribir cookies (servidor)

```dart
import 'dart:io';

void main() async {
  var server = await HttpServer.bind('localhost', 8080);
  await for (var req in server) {
    req.response.headers.add('Set-Cookie', 'usuario=Ana; HttpOnly');
    req.response.write('Cookie enviada');
    await req.response.close();
  }
}
```

## Ejemplo avanzado: leer cookies del request

```dart
import 'dart:io';

void main() async {
  var server = await HttpServer.bind('localhost', 8081);
  await for (var req in server) {
    var cookies = req.cookies;
    for (var c in cookies) {
      print('${c.name}: ${c.value}');
    }
    req.response.write('Cookies recibidas');
    await req.response.close();
  }
}
```

## Ejemplo avanzado: manejo de sesiones

```dart
import 'dart:io';
import 'dart:math';

final sesiones = <String, String>{};

void main() async {
  var server = await HttpServer.bind('localhost', 8082);
  await for (var req in server) {
    var sid = req.cookies.firstWhere((c) => c.name == 'sid', orElse: () => Cookie('sid', ''));
    if (sid.value.isEmpty) {
      var nuevoSid = Random().nextInt(100000).toString();
      sesiones[nuevoSid] = 'usuarioX';
      req.response.headers.add('Set-Cookie', 'sid=$nuevoSid; HttpOnly');
      req.response.write('Sesión creada');
    } else {
      req.response.write('Sesión existente: ${sesiones[sid.value] ?? 'desconocido'}');
    }
    await req.response.close();
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Escribe un servidor que almacene el nombre de usuario en una cookie.
2. Lee y muestra todas las cookies recibidas en una petición.

### Soluciones

```dart
// Ejercicio 1
import 'dart:io';
void main() async {
  var server = await HttpServer.bind('localhost', 8083);
  await for (var req in server) {
    req.response.headers.add('Set-Cookie', 'usuario=Luis');
    req.response.write('Cookie enviada');
    await req.response.close();
  }
}

// Ejercicio 2
import 'dart:io';
void main() async {
  var server = await HttpServer.bind('localhost', 8084);
  await for (var req in server) {
    for (var c in req.cookies) {
      print('${c.name}: ${c.value}');
    }
    req.response.write('Cookies listadas');
    await req.response.close();
  }
}
```

## ✅ Buenas prácticas

- Usa la bandera HttpOnly para cookies sensibles.
- Expira las cookies de sesión correctamente.

## ⚠️ Errores comunes

- No validar el contenido de las cookies.
- No manejar expiración de sesiones.
