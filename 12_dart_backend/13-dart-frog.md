# 13. Dart Frog: meta-framework de servidor

## Introducción

Dart Frog (de Very Good Ventures) es un meta-framework construido sobre Shelf que aporta convenciones claras: el sistema de archivos define las rutas, el middleware se declara por carpeta, y la inyección de dependencias funciona sin contenedores ni reflexión. Incluye hot reload para desarrollo y CLI para generar código.

## Instalación y proyecto nuevo

```bash
# Instalar la CLI globalmente
dart pub global activate dart_frog_cli

# Crear proyecto
dart_frog create mi_api
cd mi_api
dart_frog dev   # servidor con hot reload en localhost:8080
```

## Estructura del proyecto

```text
mi_api/
  routes/
    index.dart          # GET /
    usuarios/
      index.dart        # GET /usuarios  POST /usuarios
      [id].dart         # GET /usuarios/:id  PUT /usuarios/:id  DELETE /usuarios/:id
  middleware.dart        # middleware global
  pubspec.yaml
  main.dart
```

Los archivos en `routes/` definen las rutas directamente por su posición en el sistema de archivos. Un archivo `[id].dart` corresponde a un segmento dinámico de la ruta.

## Handler básico

```dart
// routes/index.dart
import 'package:dart_frog/dart_frog.dart';

Response onRequest(RequestContext context) {
  return Response.json(body: {'status': 'ok', 'version': '1.0'});
}
```

## Métodos HTTP en un handler

```dart
// routes/usuarios/index.dart
import 'package:dart_frog/dart_frog.dart';

Future<Response> onRequest(RequestContext context) async {
  return switch (context.request.method) {
    HttpMethod.get  => _listar(context),
    HttpMethod.post => _crear(context),
    _               => Future.value(Response(statusCode: 405)), // Method Not Allowed
  };
}

Response _listar(RequestContext context) {
  final repo = context.read<UsuarioRepository>();
  return Response.json(body: repo.listar().map((u) => u.toJson()).toList());
}

Future<Response> _crear(RequestContext context) async {
  final body = await context.request.json() as Map<String, dynamic>;
  final repo = context.read<UsuarioRepository>();
  final usuario = repo.crear(body['nombre'] as String);
  return Response.json(statusCode: 201, body: usuario.toJson());
}
```

## Parámetros de ruta

```dart
// routes/usuarios/[id].dart
import 'package:dart_frog/dart_frog.dart';

Future<Response> onRequest(RequestContext context, String id) async {
  final repo = context.read<UsuarioRepository>();
  return switch (context.request.method) {
    HttpMethod.get    => _obtener(repo, id),
    HttpMethod.put    => _actualizar(context, repo, id),
    HttpMethod.delete => _eliminar(repo, id),
    _                 => Future.value(Response(statusCode: 405)),
  };
}

Response _obtener(UsuarioRepository repo, String id) {
  final u = repo.obtener(int.parse(id));
  if (u == null) return Response(statusCode: 404);
  return Response.json(body: u.toJson());
}

Future<Response> _actualizar(RequestContext ctx, UsuarioRepository repo, String id) async {
  final body = await ctx.request.json() as Map<String, dynamic>;
  final u = repo.actualizar(int.parse(id), nombre: body['nombre'] as String?);
  if (u == null) return Response(statusCode: 404);
  return Response.json(body: u.toJson());
}

Response _eliminar(UsuarioRepository repo, String id) {
  final eliminado = repo.eliminar(int.parse(id));
  return eliminado ? Response(statusCode: 204) : Response(statusCode: 404);
}
```

## Middleware y providers

El middleware en Dart Frog provee dependencias al contexto usando `provider`. No hay un contenedor de DI externo: el árbol de middleware inyecta los valores y los handlers los leen con `context.read<T>()`.

```dart
// middleware.dart (global)
import 'package:dart_frog/dart_frog.dart';

Handler middleware(Handler handler) {
  return handler
      .use(requestLogger())                  // logging
      .use(provider<UsuarioRepository>(      // inyección de dependencia
            (_) => UsuarioRepository(),
          ));
}
```

Middleware por carpeta (solo afecta a esa rama de rutas):

```dart
// routes/usuarios/_middleware.dart
import 'package:dart_frog/dart_frog.dart';

Handler middleware(Handler handler) {
  return handler.use(provider<UsuarioService>(
    (context) => UsuarioService(context.read<UsuarioRepository>()),
  ));
}
```

## Generación de código con la CLI

```bash
# Generar un nuevo route handler
dart_frog new route /productos

# Generar un nuevo middleware para una carpeta
dart_frog new middleware /productos

# Construir para producción
dart_frog build          # genera build/bin/server.dart compilado
dart run build/bin/server.dart
```

## Testing de handlers

Dart Frog incluye `package:dart_frog_test` para probar handlers sin levantar un servidor:

```dart
// test/routes/index_test.dart
import 'package:dart_frog/dart_frog.dart';
import 'package:dart_frog_test/dart_frog_test.dart';
import 'package:test/test.dart';
import '../../routes/index.dart' as index;

void main() {
  group('GET /', () {
    test('responde 200 con status ok', () async {
      final request = Request('GET', Uri.parse('http://localhost/'));
      final context = RequestContext.test(request: request);
      final response = index.onRequest(context);
      expect(response.statusCode, 200);
    });
  });
}
```

## Comparación: Shelf vs Dart Frog

| Criterio | Shelf | Dart Frog |
| --- | --- | --- |
| Configuración inicial | Manual | CLI genera todo |
| Routing | `shelf_router` explícito | Sistema de archivos |
| Middleware | Pipeline manual | `.use()` declarativo con providers |
| Hot reload | No incluido | Incluido (`dart_frog dev`) |
| Testing | Prueba directamente el handler | `dart_frog_test` con `RequestContext.test` |
| Curva de aprendizaje | Baja | Media (convenciones de archivos) |
| Control total | Alto | Medio |

## Buenas prácticas

- Extrae la lógica de negocio a servicios inyectados vía provider, no directamente en los handlers.
- Usa `_middleware.dart` por carpeta para limitar el alcance de los providers.
- Prefiere `context.request.json()` sobre `readAsString()` + `jsonDecode` en Dart Frog.
- Ejecuta `dart_frog build` y prueba el binario resultante antes de hacer deploy.

## Errores comunes

- Llamar `context.read<T>()` sin haber registrado el provider correspondiente en el middleware (lanza excepción en runtime).
- Nombrar el archivo de ruta dinámica `[id].dart` pero leer el parámetro con un nombre diferente al del archivo.
- Olvidar que `dart_frog dev` regenera los archivos de rutas en caliente: editar `main.dart` directamente no tiene efecto.
