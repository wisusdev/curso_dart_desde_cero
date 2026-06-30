# 4. API REST completa con Shelf

## Introducción

En esta lección construimos una API REST de tareas (to-do) con las prácticas reales de producción: capas separadas (handler → service → repository), serialización JSON, manejo de errores tipado, validación de entrada y pruebas unitarias de los handlers.

## Estructura del proyecto

```text
mi_api/
  bin/
    server.dart
  lib/
    models/
      tarea.dart
    repositories/
      tarea_repository.dart
    services/
      tarea_service.dart
    handlers/
      tarea_handler.dart
    middleware/
      errores.dart
      json_response.dart
  test/
    tarea_handler_test.dart
  pubspec.yaml
```

## Modelo

```dart
// lib/models/tarea.dart
class Tarea {
  final int id;
  final String titulo;
  final bool completada;

  const Tarea({required this.id, required this.titulo, this.completada = false});

  factory Tarea.fromJson(Map<String, dynamic> json) => Tarea(
        id: json['id'] as int? ?? 0,
        titulo: json['titulo'] as String,
        completada: json['completada'] as bool? ?? false,
      );

  Map<String, dynamic> toJson() => {
        'id': id,
        'titulo': titulo,
        'completada': completada,
      };

  Tarea copyWith({int? id, String? titulo, bool? completada}) => Tarea(
        id: id ?? this.id,
        titulo: titulo ?? this.titulo,
        completada: completada ?? this.completada,
      );
}
```

## Repository (capa de datos)

```dart
// lib/repositories/tarea_repository.dart
import '../models/tarea.dart';

class TareaRepository {
  final _tareas = <int, Tarea>{};
  int _contador = 0;

  List<Tarea> listar() => _tareas.values.toList();

  Tarea? obtener(int id) => _tareas[id];

  Tarea crear(String titulo) {
    final tarea = Tarea(id: ++_contador, titulo: titulo);
    _tareas[tarea.id] = tarea;
    return tarea;
  }

  Tarea? actualizar(int id, {String? titulo, bool? completada}) {
    final existente = _tareas[id];
    if (existente == null) return null;
    final actualizada = existente.copyWith(titulo: titulo, completada: completada);
    _tareas[id] = actualizada;
    return actualizada;
  }

  bool eliminar(int id) => _tareas.remove(id) != null;
}
```

## Service (lógica de negocio)

```dart
// lib/services/tarea_service.dart
import '../models/tarea.dart';
import '../repositories/tarea_repository.dart';

class TareaService {
  TareaService(this._repo);

  final TareaRepository _repo;

  List<Tarea> listar() => _repo.listar();

  Tarea obtenerOLanzar(int id) {
    final tarea = _repo.obtener(id);
    if (tarea == null) throw ArgumentError.value(id, 'id', 'Tarea no encontrada');
    return tarea;
  }

  Tarea crear(String titulo) {
    if (titulo.trim().isEmpty) throw ArgumentError('El titulo no puede estar vacio');
    return _repo.crear(titulo.trim());
  }

  Tarea actualizar(int id, {String? titulo, bool? completada}) {
    if (titulo != null && titulo.trim().isEmpty) {
      throw ArgumentError('El titulo no puede estar vacio');
    }
    final resultado = _repo.actualizar(id, titulo: titulo?.trim(), completada: completada);
    if (resultado == null) throw ArgumentError.value(id, 'id', 'Tarea no encontrada');
    return resultado;
  }

  void eliminar(int id) {
    if (!_repo.eliminar(id)) throw ArgumentError.value(id, 'id', 'Tarea no encontrada');
  }
}
```

## Handlers HTTP

```dart
// lib/handlers/tarea_handler.dart
import 'dart:convert';
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import '../services/tarea_service.dart';

class TareaHandler {
  TareaHandler(this._service);

  final TareaService _service;

  Router get router {
    final r = Router();
    r
      ..get('/', _listar)
      ..post('/', _crear)
      ..get('/<id|[0-9]+>', _obtener)
      ..put('/<id|[0-9]+>', _actualizar)
      ..delete('/<id|[0-9]+>', _eliminar);
    return r;
  }

  static const _jsonHeaders = {'content-type': 'application/json'};

  Response _listar(Request req) => Response.ok(
        jsonEncode(_service.listar().map((t) => t.toJson()).toList()),
        headers: _jsonHeaders,
      );

  Future<Response> _crear(Request req) async {
    final body = jsonDecode(await req.readAsString()) as Map<String, dynamic>;
    final titulo = body['titulo'] as String?;
    if (titulo == null) {
      return Response(400,
          body: jsonEncode({'error': 'Campo "titulo" requerido'}),
          headers: _jsonHeaders);
    }
    final tarea = _service.crear(titulo);
    return Response(201, body: jsonEncode(tarea.toJson()), headers: _jsonHeaders);
  }

  Response _obtener(Request req, String id) {
    final tarea = _service.obtenerOLanzar(int.parse(id));
    return Response.ok(jsonEncode(tarea.toJson()), headers: _jsonHeaders);
  }

  Future<Response> _actualizar(Request req, String id) async {
    final body = jsonDecode(await req.readAsString()) as Map<String, dynamic>;
    final tarea = _service.actualizar(
      int.parse(id),
      titulo: body['titulo'] as String?,
      completada: body['completada'] as bool?,
    );
    return Response.ok(jsonEncode(tarea.toJson()), headers: _jsonHeaders);
  }

  Response _eliminar(Request req, String id) {
    _service.eliminar(int.parse(id));
    return Response(204);
  }
}
```

## Middleware de errores tipado

```dart
// lib/middleware/errores.dart
import 'dart:convert';
import 'package:shelf/shelf.dart';

Middleware manejarErrores() {
  return (Handler next) {
    return (Request req) async {
      try {
        return await next(req);
      } on ArgumentError catch (e) {
        final codigo = e.message.toString().contains('no encontrada') ? 404 : 400;
        return Response(codigo,
            body: jsonEncode({'error': e.message}),
            headers: {'content-type': 'application/json'});
      } on FormatException catch (e) {
        return Response(400,
            body: jsonEncode({'error': 'JSON invalido: ${e.message}'}),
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

## Punto de entrada

```dart
// bin/server.dart
import 'dart:io';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as io;
import 'package:shelf_router/shelf_router.dart';
import 'package:mi_api/handlers/tarea_handler.dart';
import 'package:mi_api/middleware/errores.dart';
import 'package:mi_api/repositories/tarea_repository.dart';
import 'package:mi_api/services/tarea_service.dart';

void main() async {
  final repo = TareaRepository();
  final service = TareaService(repo);
  final tareaHandler = TareaHandler(service);

  final api = Router()..mount('/tareas/', tareaHandler.router.call);

  final handler = Pipeline()
      .addMiddleware(manejarErrores())
      .addMiddleware(logRequests())
      .addHandler(api.call);

  final puerto = int.parse(Platform.environment['PORT'] ?? '8080');
  final servidor = await io.serve(handler, InternetAddress.anyIPv4, puerto);
  print('API en http://localhost:${servidor.port}');
}
```

## Prueba manual con curl

```bash
# Crear tarea
curl -s -X POST http://localhost:8080/tareas/ \
  -H 'content-type: application/json' \
  -d '{"titulo":"Aprender Dart backend"}' | jq

# Listar tareas
curl -s http://localhost:8080/tareas/ | jq

# Obtener una tarea
curl -s http://localhost:8080/tareas/1 | jq

# Actualizar
curl -s -X PUT http://localhost:8080/tareas/1 \
  -H 'content-type: application/json' \
  -d '{"completada":true}' | jq

# Eliminar
curl -s -X DELETE http://localhost:8080/tareas/1 -o /dev/null -w '%{http_code}\n'
```

## Test unitario de un handler

```dart
// test/tarea_handler_test.dart
import 'dart:convert';
import 'package:shelf/shelf.dart';
import 'package:test/test.dart';
import 'package:mi_api/handlers/tarea_handler.dart';
import 'package:mi_api/repositories/tarea_repository.dart';
import 'package:mi_api/services/tarea_service.dart';

void main() {
  late TareaHandler handler;

  setUp(() {
    handler = TareaHandler(TareaService(TareaRepository()));
  });

  test('GET / devuelve lista vacia al inicio', () async {
    final req = Request('GET', Uri.parse('http://localhost/'));
    final res = await handler.router.call(req);
    expect(res.statusCode, 200);
    final body = jsonDecode(await res.readAsString());
    expect(body, isEmpty);
  });

  test('POST / crea una tarea y devuelve 201', () async {
    final req = Request(
      'POST',
      Uri.parse('http://localhost/'),
      body: jsonEncode({'titulo': 'Test'}),
      headers: {'content-type': 'application/json'},
    );
    final res = await handler.router.call(req);
    expect(res.statusCode, 201);
    final body = jsonDecode(await res.readAsString()) as Map;
    expect(body['titulo'], 'Test');
    expect(body['id'], isNotNull);
  });
}
```

## Buenas prácticas

- Mantén las capas separadas: handler solo traduce HTTP↔dominio; service contiene la lógica; repository toca datos.
- Valida la entrada en el service con excepciones tipadas; el middleware de errores las convierte a HTTP.
- Usa `int.parse` sobre parámetros de ruta solo si ya filtraste el patrón con `<id|[0-9]+>`.
- Prueba los handlers directamente sin levantar un servidor real: pasa `Request` y compara `Response`.

## Errores comunes

- Mezclar lógica de negocio en los handlers: dificulta las pruebas y el reuso.
- No capturar `FormatException` al parsear JSON: si el cliente envía JSON malformado, el servidor devuelve 500.
- Usar `jsonDecode` sin cast explícito: el tipo de retorno es `dynamic`, lo que oculta errores de tipo.
