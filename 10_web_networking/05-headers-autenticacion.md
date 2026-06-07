# 5. Headers y autenticacion HTTP

## Introduccion

Los headers HTTP son pares clave-valor que viajan junto a cada peticion y respuesta. Son fundamentales para autenticacion, control de cache, tipo de contenido, versionado de API y seguridad. Dart maneja headers tanto en `package:http` como en `dart:io`.

## Explicacion

- Los headers se definen como `Map<String, String>` en `package:http`.
- `Authorization` es el header estandar para autenticacion:
  - `Basic <base64(usuario:clave)>` para autenticacion basica.
  - `Bearer <token>` para tokens JWT u OAuth 2.0.
  - `ApiKey <clave>` o headers personalizados como `X-API-Key` para claves de API.
- `Content-Type` indica el formato del cuerpo enviado.
- `Accept` indica los formatos que el cliente acepta en la respuesta.
- Para logica transversal (agregar el token a todas las peticiones), implementa `http.BaseClient`.

## Ejemplo: autenticacion basica (Basic Auth)

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

Future<void> llamadaConBasicAuth(String usuario, String clave) async {
  final credenciales = base64Encode(utf8.encode('$usuario:$clave'));
  final resp = await http.get(
    Uri.parse('https://httpbin.org/basic-auth/$usuario/$clave'),
    headers: {'Authorization': 'Basic $credenciales'},
  );
  print('Status: ${resp.statusCode}');
  print(resp.body);
}

void main() async {
  await llamadaConBasicAuth('user', 'pass');
}
```

## Ejemplo: autenticacion Bearer (JWT / OAuth 2.0)

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

Future<Map<String, dynamic>?> obtenerPerfil(String token) async {
  final resp = await http.get(
    Uri.parse('https://api.ejemplo.com/perfil'),
    headers: {
      'Authorization': 'Bearer $token',
      'Accept': 'application/json',
    },
  );

  return switch (resp.statusCode) {
    200 => jsonDecode(resp.body) as Map<String, dynamic>,
    401 => throw Exception('Token invalido o expirado'),
    403 => throw Exception('Sin permisos para este recurso'),
    _ => null,
  };
}
```

## Ejemplo: API Key en header personalizado

```dart
import 'package:http/http.dart' as http;

Future<http.Response> consultarApi(String apiKey) async {
  return http.get(
    Uri.parse('https://api.ejemplo.com/datos'),
    headers: {
      'X-API-Key': apiKey,
      'Accept': 'application/json',
      'X-App-Version': '2.0',
    },
  );
}
```

## Ejemplo: cliente con autenticacion incorporada (BaseClient)

Para evitar repetir el token en cada llamada:

```dart
import 'package:http/http.dart' as http;

class BearerClient extends http.BaseClient {
  BearerClient(this._inner, this._token);

  final http.Client _inner;
  String _token;

  // Permite actualizar el token (p. ej. tras un refresh)
  void actualizarToken(String nuevoToken) => _token = nuevoToken;

  @override
  Future<http.StreamedResponse> send(http.BaseRequest request) {
    request.headers.addAll({
      'Authorization': 'Bearer $_token',
      'Accept': 'application/json',
      'Content-Type': 'application/json; charset=UTF-8',
    });
    return _inner.send(request);
  }
}

void main() async {
  final client = BearerClient(http.Client(), 'mi-jwt-token');
  try {
    final resp = await client.get(Uri.parse('https://api.ejemplo.com/usuarios'));
    print(resp.body);

    // Actualizar token sin recrear el cliente
    client.actualizarToken('nuevo-jwt-token');
    final resp2 = await client.get(Uri.parse('https://api.ejemplo.com/perfil'));
    print(resp2.body);
  } finally {
    client.close();
  }
}
```

## Ejemplo: headers de control de cache y contenido

```dart
import 'package:http/http.dart' as http;

void main() async {
  final resp = await http.get(
    Uri.parse('https://api.ejemplo.com/datos'),
    headers: {
      'Accept': 'application/json',
      'Accept-Language': 'es-MX,es;q=0.9',
      'Cache-Control': 'no-cache',
      'If-None-Match': '"abc123"', // ETag de la ultima version conocida
    },
  );

  if (resp.statusCode == 304) {
    print('Sin cambios, usar cache local');
  } else {
    print(resp.body);
  }

  // Leer headers de la respuesta
  print('ETag: ${resp.headers['etag']}');
  print('Cache-Control: ${resp.headers['cache-control']}');
}
```

## Ejemplo: leer headers de respuesta

```dart
import 'package:http/http.dart' as http;

void main() async {
  final resp = await http.get(Uri.parse('https://httpbin.org/headers'));

  print('Todos los headers de respuesta:');
  resp.headers.forEach((clave, valor) {
    print('  $clave: $valor');
  });

  // Headers utiles
  print('\nContent-Type: ${resp.headers['content-type']}');
  print('Server: ${resp.headers['server']}');
}
```

## Ejercicios propuestos

1. Realiza una peticion GET con un header `X-Custom-Header: MiValor` y verifica en `https://httpbin.org/headers` que fue enviado.
2. Implementa autenticacion basica para `https://httpbin.org/basic-auth/admin/1234`.
3. Crea un `BearerClient` y usalo para hacer dos peticiones distintas sin repetir el token.

### Soluciones

```dart
// Ejercicio 1
import 'package:http/http.dart' as http;
import 'dart:convert';
void main() async {
  final resp = await http.get(
    Uri.parse('https://httpbin.org/headers'),
    headers: {'X-Custom-Header': 'MiValor'},
  );
  final datos = jsonDecode(resp.body) as Map<String, dynamic>;
  print(datos['headers']);
}

// Ejercicio 2
import 'package:http/http.dart' as http;
import 'dart:convert';
void main() async {
  final cred = base64Encode(utf8.encode('admin:1234'));
  final resp = await http.get(
    Uri.parse('https://httpbin.org/basic-auth/admin/1234'),
    headers: {'Authorization': 'Basic $cred'},
  );
  print('Status: ${resp.statusCode}');
  print(resp.body);
}

// Ejercicio 3 - ver el ejemplo BearerClient completo arriba
```

## Buenas practicas

- Nunca incrustes tokens o credenciales directamente en el codigo fuente; usa variables de entorno o almacenamiento seguro.
- Siempre usa HTTPS (`https://`, `wss://`) para transmitir headers de autenticacion.
- Implementa `http.BaseClient` para centralizar la autenticacion en lugar de copiar headers en cada llamada.
- Usa `Accept: application/json` para indicar al servidor el formato esperado.
- Lee y respeta los headers `Retry-After` y `X-RateLimit-*` para evitar exceder limites de peticiones.

## Errores comunes

- Exponer tokens en logs o mensajes de error.
- Omitir el header `Content-Type` al enviar JSON en POST/PUT.
- No manejar la expiracion del token (error 401) e implementar un flujo de refresh.
- Comparar headers con mayusculas/minusculas fijas; HTTP headers son case-insensitive.
