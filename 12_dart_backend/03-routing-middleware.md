# 3. Routing y middleware

## Introducción

`shelf_router` añade routing declarativo a Shelf: define rutas con patrones de URL, extrae parámetros y agrupa rutas en un objeto `Router`. El middleware de Shelf se escribe como una función que envuelve un handler y puede interceptar la petición antes y la respuesta después.

## shelf_router: routing declarativo

```yaml
dependencies:
  shelf: ^1.4.2
  shelf_router: ^1.1.4
```

```dart
import 'dart:convert';
import 'dart:io';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as io;
import 'package:shelf_router/shelf_router.dart';

void main() async {
  final router = Router()
    ..get('/', _inicio)
    ..get('/usuarios', _listarUsuarios)
    ..get('/usuarios/<id>', _obtenerUsuario)
    ..post('/usuarios', _crearUsuario)
    ..put('/usuarios/<id>', _actualizarUsuario)
    ..delete('/usuarios/<id>', _eliminarUsuario);

  final handler = Pipeline()
      .addMiddleware(logRequests())
      .addHandler(router.call);

  await io.serve(handler, InternetAddress.anyIPv4, 8080);
  print('API en http://localhost:8080');
}

Response _inicio(Request req) =>
    Response.ok(jsonEncode({'status': 'ok'}),
        headers: {'content-type': 'application/json'});

Response _listarUsuarios(Request req) =>
    Response.ok(jsonEncode([{'id': 1, 'nombre': 'Ana'}]),
        headers: {'content-type': 'application/json'});

Response _obtenerUsuario(Request req, String id) =>
    Response.ok(jsonEncode({'id': id, 'nombre': 'Ana'}),
        headers: {'content-type': 'application/json'});

Future<Response> _crearUsuario(Request req) async {
  final body = jsonDecode(await req.readAsString()) as Map<String, dynamic>;
  return Response(201,
      body: jsonEncode({'id': 2, ...body}),
      headers: {'content-type': 'application/json'});
}

Response _actualizarUsuario(Request req, String id) =>
    Response.ok(jsonEncode({'id': id, 'actualizado': true}),
        headers: {'content-type': 'application/json'});

Response _eliminarUsuario(Request req, String id) =>
    Response(204); // No Content
```

## Parámetros de ruta y query

```dart
// Parámetro de ruta: <nombre>
router.get('/productos/<id>', (Request req, String id) {
  return Response.ok('Producto $id');
});

// Query parameters: /buscar?q=dart&pagina=2
router.get('/buscar', (Request req) {
  final q = req.url.queryParameters['q'] ?? '';
  final pagina = int.tryParse(req.url.queryParameters['pagina'] ?? '1') ?? 1;
  return Response.ok('Busqueda: $q, pagina: $pagina');
});
```

## Subrouters: agrupar rutas

```dart
Router _usuariosRouter() {
  final router = Router();
  router
    ..get('/', _listarUsuarios)
    ..post('/', _crearUsuario)
    ..get('/<id>', _obtenerUsuario)
    ..delete('/<id>', _eliminarUsuario);
  return router;
}

Router _productosRouter() {
  final router = Router();
  router
    ..get('/', _listarProductos)
    ..get('/<id>', _obtenerProducto);
  return router;
}

void main() async {
  final api = Router()
    ..mount('/usuarios/', _usuariosRouter().call)
    ..mount('/productos/', _productosRouter().call);

  await io.serve(Pipeline().addMiddleware(logRequests()).addHandler(api.call),
      'localhost', 8080);
}
```

## Middleware: patrones comunes

### CORS

```dart
Middleware cors({List<String> origenes = const ['*']}) {
  return (Handler next) {
    return (Request req) async {
      // Peticiones preflight
      if (req.method == 'OPTIONS') {
        return Response.ok('', headers: _corsHeaders(origenes));
      }
      final response = await next(req);
      return response.change(headers: _corsHeaders(origenes));
    };
  };
}

Map<String, String> _corsHeaders(List<String> origenes) => {
      'access-control-allow-origin': origenes.join(', '),
      'access-control-allow-methods': 'GET, POST, PUT, DELETE, OPTIONS',
      'access-control-allow-headers': 'content-type, authorization',
    };
```

### Autenticación con Bearer token

```dart
Middleware autenticacion(String Function(String token) verificar) {
  return (Handler next) {
    return (Request req) async {
      final auth = req.headers['authorization'];
      if (auth == null || !auth.startsWith('Bearer ')) {
        return Response(401, body: 'Token requerido');
      }
      final token = auth.substring(7);
      try {
        final sujeto = verificar(token);
        // Propaga el sujeto en los headers internos
        final reqConSujeto = req.change(headers: {'x-user-id': sujeto});
        return next(reqConSujeto);
      } catch (_) {
        return Response(401, body: 'Token invalido');
      }
    };
  };
}
```

### Manejo global de errores

```dart
Middleware manejarErrores() {
  return (Handler next) {
    return (Request req) async {
      try {
        return await next(req);
      } on ArgumentError catch (e) {
        return Response(400,
            body: jsonEncode({'error': e.message}),
            headers: {'content-type': 'application/json'});
      } catch (e, stack) {
        print('Error no manejado: $e\n$stack');
        return Response(500,
            body: jsonEncode({'error': 'Error interno del servidor'}),
            headers: {'content-type': 'application/json'});
      }
    };
  };
}
```

### Pipeline completo con todos los middlewares

```dart
void main() async {
  final handler = Pipeline()
      .addMiddleware(manejarErrores())
      .addMiddleware(logRequests())
      .addMiddleware(cors())
      .addMiddleware(autenticacion(_verificarJwt))
      .addHandler(router.call);

  await io.serve(handler, InternetAddress.anyIPv4, 8080);
}
```

## Ejercicios propuestos

1. Crea un router con rutas `/ping` (GET, responde `pong`) y `/eco` (POST, responde el body recibido).
2. Escribe un middleware que limite las peticiones: si el path no empieza por `/api/`, responde `404`.

### Soluciones

```dart
// Ejercicio 1
final router = Router()
  ..get('/ping', (_) => Response.ok('pong'))
  ..post('/eco', (Request req) async {
      final cuerpo = await req.readAsString();
      return Response.ok(cuerpo);
    });

// Ejercicio 2
Middleware soloApi() {
  return (Handler next) => (Request req) async {
        if (!req.url.path.startsWith('api/')) {
          return Response.notFound('Ruta no encontrada');
        }
        return next(req);
      };
}
```

## Buenas prácticas

- Aplica el middleware de errores como el primero en la pipeline (más externo) para capturar cualquier excepción.
- Aplica CORS antes de autenticación para que las peticiones `OPTIONS` no requieran token.
- Agrupa rutas relacionadas en subrouters y móntalos con `.mount()`.
- Nunca lances excepciones desde un handler sin un middleware de errores que las atrape.

## Errores comunes

- Montar un subrouter con `mount('/usuarios', ...)` en lugar de `mount('/usuarios/', ...)` (la barra final importa).
- Olvidar `await` en el middleware cuando el handler es asíncrono.
- Registrar el middleware de autenticación antes del de errores: los errores de token quedan sin atrapar.
