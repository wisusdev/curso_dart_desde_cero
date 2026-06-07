# 4. Manejo de sesiones y cookies

## Introduccion

Las sesiones y cookies permiten mantener el estado entre peticiones HTTP, que por diseno es un protocolo sin estado. En Dart, `dart:io` expone acceso completo a cookies tanto en el servidor (`HttpServer`) como en el cliente (`HttpClient`). Para aplicaciones de produccion se suele complementar con frameworks como `shelf`.

## Explicacion

- Las cookies se transmiten en los headers HTTP: el servidor las envia con `Set-Cookie` y el cliente las devuelve con `Cookie`.
- `dart:io HttpServer` expone `request.cookies` (lista de `Cookie`) para leer cookies entrantes.
- `request.response.headers.add('Set-Cookie', ...)` envia una cookie al cliente.
- Los atributos `HttpOnly`, `Secure`, `SameSite` y `Max-Age` son esenciales para seguridad.
- Para sesiones del lado del servidor, el patron mas comun es almacenar un identificador de sesion aleatorio en una cookie `HttpOnly` y guardar los datos reales en memoria o base de datos.
- Al usar `package:http` como cliente, las cookies de respuesta se leen de `response.headers['set-cookie']`.

## Ejemplo: servidor que establece cookies

```dart
import 'dart:io';

void main() async {
  final server = await HttpServer.bind('localhost', 8080);
  print('Servidor en http://localhost:8080');

  await for (final req in server) {
    // Crear la cookie con atributos de seguridad
    final cookie = Cookie('usuario', 'Ana')
      ..httpOnly = true
      ..path = '/'
      ..maxAge = 3600; // expira en 1 hora

    req.response.cookies.add(cookie);
    req.response.write('Cookie enviada');
    await req.response.close();
  }
}
```

## Ejemplo: servidor que lee cookies del request

```dart
import 'dart:io';

void main() async {
  final server = await HttpServer.bind('localhost', 8081);

  await for (final req in server) {
    final cookies = req.cookies;

    if (cookies.isEmpty) {
      req.response.write('No se recibieron cookies');
    } else {
      final buffer = StringBuffer('Cookies recibidas:\n');
      for (final c in cookies) {
        buffer.writeln('  ${c.name} = ${c.value}');
      }
      req.response.write(buffer.toString());
    }
    await req.response.close();
  }
}
```

## Ejemplo: manejo de sesiones con mapa en memoria

```dart
import 'dart:io';
import 'dart:math';

// En produccion usa una base de datos o almacenamiento persistente
final _sesiones = <String, Map<String, dynamic>>{};

String _generarSid() =>
    List.generate(32, (_) => Random.secure().nextInt(16).toRadixString(16)).join();

void main() async {
  final server = await HttpServer.bind('localhost', 8082);
  print('Servidor de sesiones en http://localhost:8082');

  await for (final req in server) {
    final cookieSid = req.cookies
        .where((c) => c.name == 'sid')
        .firstOrNull;

    if (cookieSid == null || !_sesiones.containsKey(cookieSid.value)) {
      // Nueva sesion
      final sid = _generarSid();
      _sesiones[sid] = {'visitas': 1, 'creada': DateTime.now().toIso8601String()};

      req.response.cookies.add(
        Cookie('sid', sid)
          ..httpOnly = true
          ..path = '/'
          ..maxAge = 1800,
      );
      req.response.write('Nueva sesion creada. Visitas: 1');
    } else {
      // Sesion existente
      final datos = _sesiones[cookieSid.value]!;
      datos['visitas'] = (datos['visitas'] as int) + 1;
      req.response.write('Sesion existente. Visitas: ${datos['visitas']}');
    }

    await req.response.close();
  }
}
```

## Ejemplo: leer cookies en el cliente con dart:io HttpClient

```dart
import 'dart:io';

void main() async {
  final client = HttpClient();

  try {
    final request = await client.getUrl(Uri.parse('http://localhost:8080'));
    final response = await request.close();

    // Leer cookies de la respuesta
    final setCookie = response.headers['set-cookie'];
    print('Set-Cookie headers: $setCookie');

    await response.drain<void>();
  } finally {
    client.close();
  }
}
```

## Ejemplo: cookies con package:http

```dart
import 'package:http/http.dart' as http;

void main() async {
  final resp = await http.get(Uri.parse('http://localhost:8080'));

  // Las cookies de respuesta se leen del header set-cookie
  final setCookieHeader = resp.headers['set-cookie'];
  print('Cookie recibida: $setCookieHeader');

  // Para enviar cookies en la siguiente peticion
  final respConCookie = await http.get(
    Uri.parse('http://localhost:8081'),
    headers: {'Cookie': 'usuario=Ana; sid=abc123'},
  );
  print(respConCookie.body);
}
```

## Ejercicios propuestos

1. Escribe un servidor que almacene el nombre de usuario en una cookie `HttpOnly` y lo muestre en peticiones siguientes.
2. Implementa un sistema de sesiones que cuente el numero de visitas por sesion.
3. Consume el servidor del ejercicio 1 con `package:http` y extrae la cookie de la respuesta.

### Soluciones

```dart
// Ejercicio 1
import 'dart:io';
void main() async {
  final server = await HttpServer.bind('localhost', 8083);
  await for (final req in server) {
    final existente = req.cookies.where((c) => c.name == 'usuario').firstOrNull;
    if (existente == null) {
      req.response.cookies.add(Cookie('usuario', 'Luis')..httpOnly = true..path = '/');
      req.response.write('Cookie de usuario establecida');
    } else {
      req.response.write('Hola, ${existente.value}');
    }
    await req.response.close();
  }
}

// Ejercicio 2 - ver el ejemplo completo de sesiones arriba

// Ejercicio 3
import 'package:http/http.dart' as http;
void main() async {
  final resp = await http.get(Uri.parse('http://localhost:8083'));
  print('Body: ${resp.body}');
  print('Cookie: ${resp.headers['set-cookie']}');
}
```

## Buenas practicas

- Marca siempre las cookies sensibles con `HttpOnly` para evitar acceso desde JavaScript.
- Usa `Secure` en produccion para que las cookies solo se transmitan sobre HTTPS.
- Usa `SameSite=Strict` o `SameSite=Lax` para mitigar ataques CSRF.
- Genera los identificadores de sesion con `Random.secure()`, nunca con `Random()`.
- Establece un `maxAge` o `expires` razonable; no dejes sesiones activas indefinidamente.
- En produccion, almacena las sesiones en Redis u otra base de datos, no en un mapa en memoria.

## Errores comunes

- No validar el contenido de las cookies antes de usarlo en logica de negocio.
- Usar `Random()` en lugar de `Random.secure()` para generar identificadores de sesion.
- No configurar `HttpOnly` en cookies que contienen tokens o identificadores.
- No manejar la expiracion de sesiones, acumulando datos obsoletos.
