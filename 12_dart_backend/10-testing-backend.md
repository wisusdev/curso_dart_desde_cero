# 11. Testing del backend

## Introducción

Las APIs de backend tienen tres niveles de prueba: **unitarias** (services y repositorios en aislamiento), **de integración** (handlers HTTP con base de datos real) y **de contrato** (la API respeta el contrato con el cliente). Este módulo cubre los tres niveles con herramientas de Dart y PostgreSQL.

## Pirámide de testing para backend

```
        [E2E / Contrato]    <- pocas, lentas
       [Integración HTTP]   <- medias
      [Unitarias (service)] <- muchas, rápidas
```

## Dependencias

```yaml
dev_dependencies:
  test: ^1.25.0
  mocktail: ^1.0.3     # mocking sin code generation
  http: ^1.2.0         # cliente para tests de integración
```

## Tests unitarios del service

Los tests unitarios prueban la lógica de negocio aislada. Mockeamos el repositorio para no tocar la BD.

```dart
// test/services/tarea_service_test.dart
import 'package:mocktail/mocktail.dart';
import 'package:test/test.dart';
import 'package:mi_api/models/tarea.dart';
import 'package:mi_api/repositories/tarea_repository.dart';
import 'package:mi_api/services/tarea_service.dart';

// Mock del repositorio
class MockTareaRepository extends Mock implements TareaRepository {}

void main() {
  late TareaService service;
  late MockTareaRepository repo;

  setUp(() {
    repo = MockTareaRepository();
    service = TareaService(repo);
  });

  group('TareaService.crear', () {
    test('crea una tarea con título válido', () {
      final tareaEsperada = const Tarea(id: 1, titulo: 'Aprender Dart');
      when(() => repo.crear('Aprender Dart')).thenReturn(tareaEsperada);

      final resultado = service.crear('Aprender Dart');

      expect(resultado.titulo, 'Aprender Dart');
      verify(() => repo.crear('Aprender Dart')).called(1);
    });

    test('lanza ArgumentError si el título está vacío', () {
      expect(() => service.crear(''), throwsArgumentError);
      expect(() => service.crear('   '), throwsArgumentError);
      verifyNever(() => repo.crear(any()));
    });

    test('recorta espacios del título antes de guardar', () {
      when(() => repo.crear('Título')).thenReturn(
          const Tarea(id: 1, titulo: 'Título'));

      service.crear('  Título  ');

      verify(() => repo.crear('Título')).called(1);
    });
  });

  group('TareaService.obtenerOLanzar', () {
    test('devuelve la tarea si existe', () {
      final tarea = const Tarea(id: 5, titulo: 'Test');
      when(() => repo.obtener(5)).thenReturn(tarea);

      expect(service.obtenerOLanzar(5), tarea);
    });

    test('lanza ArgumentError si no existe', () {
      when(() => repo.obtener(99)).thenReturn(null);

      expect(() => service.obtenerOLanzar(99), throwsArgumentError);
    });
  });

  group('TareaService.eliminar', () {
    test('elimina correctamente', () {
      when(() => repo.eliminar(1)).thenReturn(true);

      expect(() => service.eliminar(1), returnsNormally);
    });

    test('lanza si la tarea no existe', () {
      when(() => repo.eliminar(99)).thenReturn(false);

      expect(() => service.eliminar(99), throwsArgumentError);
    });
  });
}
```

## Tests de handlers HTTP (sin servidor)

Se prueba el handler directamente pasando un `Request` y comprobando la `Response`. No se levanta un servidor.

```dart
// test/handlers/tarea_handler_test.dart
import 'dart:convert';
import 'package:mocktail/mocktail.dart';
import 'package:shelf/shelf.dart';
import 'package:test/test.dart';
import 'package:mi_api/handlers/tarea_handler.dart';
import 'package:mi_api/models/tarea.dart';
import 'package:mi_api/services/tarea_service.dart';

class MockTareaService extends Mock implements TareaService {}

Request _get(String path) =>
    Request('GET', Uri.parse('http://localhost$path'));

Request _post(String path, Object body) => Request(
      'POST',
      Uri.parse('http://localhost$path'),
      body: jsonEncode(body),
      headers: {'content-type': 'application/json'},
    );

void main() {
  late TareaHandler handler;
  late MockTareaService service;

  setUp(() {
    service = MockTareaService();
    handler = TareaHandler(service);
  });

  group('GET /tareas/', () {
    test('devuelve 200 con lista', () async {
      when(() => service.listar()).thenReturn([
        const Tarea(id: 1, titulo: 'Primera'),
        const Tarea(id: 2, titulo: 'Segunda'),
      ]);

      final req = _get('/');
      final res = handler.router.call(req);
      if (res is Future) {
        final r = await res as Response;
        expect(r.statusCode, 200);
        final body = jsonDecode(await r.readAsString()) as List;
        expect(body, hasLength(2));
        expect(body.first['titulo'], 'Primera');
      }
    });
  });

  group('POST /tareas/', () {
    test('crea tarea y devuelve 201', () async {
      when(() => service.crear('Nueva tarea'))
          .thenReturn(const Tarea(id: 3, titulo: 'Nueva tarea'));

      final req = _post('/', {'titulo': 'Nueva tarea'});
      final res = await handler.router.call(req) as Response;

      expect(res.statusCode, 201);
      final body = jsonDecode(await res.readAsString()) as Map;
      expect(body['id'], 3);
    });

    test('devuelve 400 si falta el título', () async {
      final req = _post('/', {'descripcion': 'sin titulo'});
      final res = await handler.router.call(req) as Response;

      expect(res.statusCode, 400);
      verifyNever(() => service.crear(any()));
    });
  });
}
```

## Tests de integración con PostgreSQL real

Estos tests levantan una base de datos real (vía Docker) y prueban el stack completo: handler → service → repository → PostgreSQL.

```dart
// test/integration/tarea_integration_test.dart
import 'dart:convert';
import 'dart:io';
import 'package:http/http.dart' as http;
import 'package:test/test.dart';

// Asume que hay un servidor de test corriendo en el puerto 8081
// y una BD PostgreSQL de test limpiada en cada suite
const _base = 'http://localhost:8081';
String? _token;

void main() {
  setUpAll(() async {
    // Login para obtener token
    final res = await http.post(
      Uri.parse('$_base/auth/login'),
      headers: {'content-type': 'application/json'},
      body: jsonEncode({'email': 'test@test.com', 'password': 'Test1234!'}),
    );
    _token = jsonDecode(res.body)['access_token'] as String;
  });

  Map<String, String> get _auth => {
        'authorization': 'Bearer $_token',
        'content-type': 'application/json',
      };

  group('Tareas API', () {
    late int tareaId;

    test('POST /tareas/ crea una tarea', () async {
      final res = await http.post(
        Uri.parse('$_base/tareas/'),
        headers: _auth,
        body: jsonEncode({'titulo': 'Tarea de integración'}),
      );
      expect(res.statusCode, 201);
      final body = jsonDecode(res.body) as Map;
      tareaId = body['id'] as int;
      expect(body['titulo'], 'Tarea de integración');
    });

    test('GET /tareas/ incluye la tarea creada', () async {
      final res = await http.get(Uri.parse('$_base/tareas/'), headers: _auth);
      expect(res.statusCode, 200);
      final lista = jsonDecode(res.body) as List;
      expect(lista.any((t) => t['id'] == tareaId), isTrue);
    });

    test('PATCH /tareas/:id actualiza solo el campo enviado', () async {
      final res = await http.patch(
        Uri.parse('$_base/tareas/$tareaId'),
        headers: _auth,
        body: jsonEncode({'completada': true}),
      );
      expect(res.statusCode, 200);
      final body = jsonDecode(res.body) as Map;
      expect(body['completada'], isTrue);
      expect(body['titulo'], 'Tarea de integración'); // sin cambios
    });

    test('DELETE /tareas/:id elimina la tarea', () async {
      final res = await http.delete(
          Uri.parse('$_base/tareas/$tareaId'), headers: _auth);
      expect(res.statusCode, 204);
    });

    test('GET /tareas/:id después de eliminar devuelve 404', () async {
      final res = await http.get(
          Uri.parse('$_base/tareas/$tareaId'), headers: _auth);
      expect(res.statusCode, 404);
    });
  });
}
```

## Servidor de test con base de datos en memoria

Para tests que necesitan BD pero quieren ser rápidos, usa el repositorio en memoria:

```dart
// test/helpers/servidor_test.dart
import 'dart:io';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as io;
import 'package:shelf_router/shelf_router.dart';

Future<HttpServer> levantarServidorTest() async {
  // Usa repositorios en memoria, no PostgreSQL
  final repo = TareaRepository(); // en memoria
  final service = TareaService(repo);
  final handler = TareaHandler(service);

  final router = Router()..mount('/tareas/', handler.router.call);
  final app = Pipeline()
      .addMiddleware(manejarErrores())
      .addHandler(router.call);

  return io.serve(app, InternetAddress.loopbackIPv4, 0); // puerto 0 = aleatorio
}
```

```dart
// test/api_test.dart
import 'dart:io';
import 'package:http/http.dart' as http;
import 'package:test/test.dart';
import 'helpers/servidor_test.dart';

void main() {
  late HttpServer servidor;
  late String base;

  setUpAll(() async {
    servidor = await levantarServidorTest();
    base = 'http://localhost:${servidor.port}';
  });

  tearDownAll(() => servidor.close(force: true));

  test('GET /tareas/ devuelve 200', () async {
    final res = await http.get(Uri.parse('$base/tareas/'));
    expect(res.statusCode, 200);
  });
}
```

## Ejecutar tests

```bash
# Tests unitarios
dart test test/services/ test/handlers/

# Tests de integración (requieren servidor y BD corriendo)
dart test test/integration/ --timeout=30s

# Todos con cobertura
dart test --coverage=coverage
dart pub global activate coverage
dart pub global run coverage:format_coverage \
  --lcov --in=coverage --out=coverage/lcov.info --packages=.dart_tool/package_config.json
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html
```

## Fixtures y datos de prueba

```dart
// test/fixtures/tareas.dart
import 'package:mi_api/models/tarea.dart';

const tareasPrueba = [
  Tarea(id: 1, titulo: 'Aprender Dart', completada: true),
  Tarea(id: 2, titulo: 'Construir una API'),
  Tarea(id: 3, titulo: 'Escribir tests'),
];

// Fixture de JSON para tests de deserialización
const jsonTareaValida = '''
{
  "id": 1,
  "titulo": "Prueba",
  "completada": false
}
''';
```

## Matchers personalizados

```dart
// test/matchers/response_matchers.dart
import 'dart:convert';
import 'package:shelf/shelf.dart';
import 'package:test/test.dart';

Matcher isJsonResponse(int statusCode) => _JsonResponseMatcher(statusCode);

class _JsonResponseMatcher extends Matcher {
  _JsonResponseMatcher(this.statusCode);
  final int statusCode;

  @override
  bool matches(dynamic item, Map matchState) {
    if (item is! Response) return false;
    if (item.statusCode != statusCode) return false;
    return item.headers['content-type']?.contains('application/json') ?? false;
  }

  @override
  Description describe(Description description) =>
      description.add('Response JSON con status $statusCode');
}

// Uso
// expect(res, isJsonResponse(200));
```

## Buenas prácticas

- Mantén los tests unitarios aislados: no usen BD, red ni sistema de archivos.
- Usa nombres descriptivos: `test('POST /tareas/ con título vacío devuelve 400')` en lugar de `test('test1')`.
- Resetea el estado entre tests con `setUp`/`tearDown`; no compartas estado mutable entre casos de prueba.
- Prueba los casos de error con la misma profundidad que los casos felices: errores 400, 401, 403, 404, 422 deben tener su propio test.
- Para tests de integración que modifican datos, usa transacciones que se revierten al final (en lugar de borrar manualmente).

## Errores comunes

- Hacer assertions sobre el body sin hacer `await res.readAsString()`: el body es un stream, leerlo es asíncrono.
- Compartir el servidor o el repositorio entre tests sin resetearlo: un test que crea datos afecta los siguientes.
- No cerrar el servidor en `tearDownAll`: el proceso de test queda colgado al terminar.
- Mockear demasiado: si mockeas todo, el test prueba el mock, no el código. Mínimo un test de integración por endpoint.
