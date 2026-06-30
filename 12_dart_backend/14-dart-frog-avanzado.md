# 14. Dart Frog en profundidad

La lección 11 cubrió los cimientos: file-system routing, handlers, method dispatch, providers básicos, testing básico y CLI. Esta lección asume esa base y salta directamente a lo que necesitas para construir una API de producción real: arquitectura en capas, PostgreSQL, JWT, WebSockets y testing avanzado con mocks.

---

## 1. Arquitectura en capas

El error más común en proyectos Dart Frog medianos es meter lógica de negocio en los archivos de rutas. A medida que el proyecto crece, los handlers se vuelven imposibles de probar y de mantener. La solución es una separación estricta en capas.

### Estructura de proyecto objetivo

```text
mi_api/
  routes/
    _middleware.dart          # middleware global: Pool, logger
    auth/
      login.dart              # POST /auth/login  (público)
    tareas/
      _middleware.dart        # auth guard + inyecta TareaRepository y TareaService
      index.dart              # GET /tareas  POST /tareas
      [id].dart               # GET PUT DELETE /tareas/:id
    ws/
      index.dart              # WebSocket endpoint
  lib/
    models/
      tarea.dart
      usuario_autenticado.dart
    repositories/
      tarea_repository.dart   # acceso a datos (solo SQL)
    services/
      tarea_service.dart      # lógica de negocio (sin HTTP)
  test/
    routes/
      tareas/
        index_test.dart
    services/
      tarea_service_test.dart
  pubspec.yaml
```

La regla fundamental: **un archivo en `routes/` solo traduce HTTP a/desde dominio**. Nunca ejecuta una query directamente. Nunca calcula nada. Solo llama al servicio, transforma el resultado y devuelve una `Response`.

### El modelo

```dart
// lib/models/tarea.dart

class Tarea {
  const Tarea({
    required this.id,
    required this.titulo,
    required this.completada,
    required this.usuarioId,
  });

  final int id;
  final String titulo;
  final bool completada;
  final int usuarioId;

  factory Tarea.fromMap(Map<String, dynamic> map) => Tarea(
        id: map['id'] as int,
        titulo: map['titulo'] as String,
        completada: map['completada'] as bool,
        usuarioId: map['usuario_id'] as int,
      );

  Map<String, dynamic> toJson() => {
        'id': id,
        'titulo': titulo,
        'completada': completada,
        'usuarioId': usuarioId,
      };
}
```

### El repositorio (acceso a datos)

```dart
// lib/repositories/tarea_repository.dart

import 'package:postgres/postgres.dart';
import '../models/tarea.dart';

class TareaRepository {
  const TareaRepository(this._pool);

  final Pool _pool;

  Future<List<Tarea>> listar({required int usuarioId}) async {
    final result = await _pool.execute(
      Sql.named('SELECT id, titulo, completada, usuario_id '
          'FROM tareas WHERE usuario_id = @uid ORDER BY id'),
      parameters: {'uid': usuarioId},
    );
    return result.map((row) => Tarea.fromMap(row.toColumnMap())).toList();
  }

  Future<Tarea?> obtenerPorId(int id, {required int usuarioId}) async {
    final result = await _pool.execute(
      Sql.named('SELECT id, titulo, completada, usuario_id '
          'FROM tareas WHERE id = @id AND usuario_id = @uid'),
      parameters: {'id': id, 'uid': usuarioId},
    );
    if (result.isEmpty) return null;
    return Tarea.fromMap(result.first.toColumnMap());
  }

  Future<Tarea> crear({
    required String titulo,
    required int usuarioId,
  }) async {
    final result = await _pool.execute(
      Sql.named('INSERT INTO tareas (titulo, completada, usuario_id) '
          'VALUES (@titulo, false, @uid) RETURNING id, titulo, completada, usuario_id'),
      parameters: {'titulo': titulo, 'uid': usuarioId},
    );
    return Tarea.fromMap(result.first.toColumnMap());
  }

  Future<Tarea?> actualizar(
    int id, {
    required int usuarioId,
    String? titulo,
    bool? completada,
  }) async {
    // Construimos el SET dinámicamente solo con los campos provistos
    final sets = <String>[];
    final params = <String, dynamic>{'id': id, 'uid': usuarioId};

    if (titulo != null) {
      sets.add('titulo = @titulo');
      params['titulo'] = titulo;
    }
    if (completada != null) {
      sets.add('completada = @completada');
      params['completada'] = completada;
    }
    if (sets.isEmpty) return obtenerPorId(id, usuarioId: usuarioId);

    final result = await _pool.execute(
      Sql.named('UPDATE tareas SET ${sets.join(', ')} '
          'WHERE id = @id AND usuario_id = @uid '
          'RETURNING id, titulo, completada, usuario_id'),
      parameters: params,
    );
    if (result.isEmpty) return null;
    return Tarea.fromMap(result.first.toColumnMap());
  }

  Future<bool> eliminar(int id, {required int usuarioId}) async {
    final result = await _pool.execute(
      Sql.named('DELETE FROM tareas WHERE id = @id AND usuario_id = @uid'),
      parameters: {'id': id, 'uid': usuarioId},
    );
    return result.affectedRows == 1;
  }
}
```

### El servicio (lógica de negocio)

El servicio aplica reglas que van más allá de persistir datos. En este ejemplo: un usuario no puede tener más de 100 tareas activas.

```dart
// lib/services/tarea_service.dart

import '../models/tarea.dart';
import '../repositories/tarea_repository.dart';

sealed class TareaResult {}

final class TareaOk extends TareaResult {
  TareaOk(this.tarea);
  final Tarea tarea;
}

final class TareasOk extends TareaResult {
  TareasOk(this.tareas);
  final List<Tarea> tareas;
}

final class TareaNoEncontrada extends TareaResult {}

final class LimiteAlcanzado extends TareaResult {
  LimiteAlcanzado(this.maximo);
  final int maximo;
}

class TareaService {
  TareaService(this._repo);

  final TareaRepository _repo;
  static const int _limiteActivas = 100;

  Future<TareasOk> listar({required int usuarioId}) async {
    final tareas = await _repo.listar(usuarioId: usuarioId);
    return TareasOk(tareas);
  }

  Future<TareaResult> crear({
    required String titulo,
    required int usuarioId,
  }) async {
    final actuales = await _repo.listar(usuarioId: usuarioId);
    final activas = actuales.where((t) => !t.completada).length;
    if (activas >= _limiteActivas) return LimiteAlcanzado(_limiteActivas);

    final tarea = await _repo.crear(titulo: titulo, usuarioId: usuarioId);
    return TareaOk(tarea);
  }

  Future<TareaResult> actualizar(
    int id, {
    required int usuarioId,
    String? titulo,
    bool? completada,
  }) async {
    final tarea = await _repo.actualizar(
      id,
      usuarioId: usuarioId,
      titulo: titulo,
      completada: completada,
    );
    if (tarea == null) return TareaNoEncontrada();
    return TareaOk(tarea);
  }

  Future<TareaResult> eliminar(int id, {required int usuarioId}) async {
    final eliminada = await _repo.eliminar(id, usuarioId: usuarioId);
    if (!eliminada) return TareaNoEncontrada();
    return TareaOk(Tarea(
      id: id,
      titulo: '',
      completada: false,
      usuarioId: usuarioId,
    ));
  }
}
```

El handler no sabe si hay un límite de 100 tareas. El repositorio no sabe que el límite existe. Cada capa tiene una sola responsabilidad.

---

## 2. PostgreSQL + Dart Frog

### Dependencias

```yaml
# pubspec.yaml
dependencies:
  dart_frog: ^1.3.0
  postgres: ^3.5.4
```

### Creando el Pool en el middleware global

El `Pool` se crea una vez al arrancar y se cierra al apagar. El middleware global lo inyecta para que todos los middlewares internos puedan construir sus repositorios.

```dart
// routes/_middleware.dart

import 'dart:io';
import 'package:dart_frog/dart_frog.dart';
import 'package:postgres/postgres.dart';

// Se llama una vez cuando la app inicia (hot reload no lo reinicia en dev)
Pool _crearPool() {
  return Pool.withEndpoints(
    [
      Endpoint(
        host: Platform.environment['DB_HOST'] ?? 'localhost',
        port: int.parse(Platform.environment['DB_PORT'] ?? '5432'),
        database: Platform.environment['DB_NAME'] ?? 'mi_app',
        username: Platform.environment['DB_USER'] ?? 'postgres',
        password: Platform.environment['DB_PASSWORD'] ?? 'secret',
      ),
    ],
    settings: PoolSettings(
      maxConnectionCount: 10,
      // Tiempo máximo de espera para obtener una conexión del pool
      connectTimeout: const Duration(seconds: 5),
    ),
  );
}

final _pool = _crearPool();

Handler middleware(Handler handler) {
  return handler
      .use(requestLogger())
      .use(provider<Pool>((_) => _pool));
}
```

El `Pool` es una instancia singleton (la variable `_pool` es de nivel top-level del archivo). No la crees dentro del closure de `provider` o generarías un pool nuevo por cada request.

### Cadena completa de providers: Pool → Repository → Service

Las carpetas anidan middleware. El global inyecta `Pool`. El middleware de la carpeta `tareas/` lee ese `Pool` para construir el repositorio, y luego construye el servicio con el repositorio.

```dart
// routes/tareas/_middleware.dart

import 'package:dart_frog/dart_frog.dart';
import 'package:postgres/postgres.dart';
import '../../lib/repositories/tarea_repository.dart';
import '../../lib/services/tarea_service.dart';
import '../../lib/models/usuario_autenticado.dart';

Handler middleware(Handler handler) {
  return handler
      // TareaRepository lee el Pool inyectado por el middleware global
      .use(provider<TareaRepository>(
        (context) => TareaRepository(context.read<Pool>()),
      ))
      // TareaService lee el TareaRepository que acabamos de inyectar
      .use(provider<TareaService>(
        (context) => TareaService(context.read<TareaRepository>()),
      ));
  // El auth guard se agrega aquí también — ver sección 3
}
```

El orden de `.use()` importa: las dependencias se resuelven de adentro hacia afuera (el último `.use()` se ejecuta primero). En la práctica: pon primero los providers que no dependen de nada, y al final los que dependen de providers anteriores.

### Handler que solo traduce HTTP a dominio

```dart
// routes/tareas/index.dart

import 'package:dart_frog/dart_frog.dart';
import '../../lib/models/usuario_autenticado.dart';
import '../../lib/services/tarea_service.dart';

Future<Response> onRequest(RequestContext context) async {
  return switch (context.request.method) {
    HttpMethod.get  => _listar(context),
    HttpMethod.post => _crear(context),
    _               => Future.value(Response(statusCode: 405)),
  };
}

Future<Response> _listar(RequestContext context) async {
  final usuario = context.read<UsuarioAutenticado>();
  final service = context.read<TareaService>();

  final resultado = await service.listar(usuarioId: usuario.id);
  return Response.json(
    body: resultado.tareas.map((t) => t.toJson()).toList(),
  );
}

Future<Response> _crear(RequestContext context) async {
  final body = await context.request.json() as Map<String, dynamic>;
  final titulo = body['titulo'] as String?;
  if (titulo == null || titulo.trim().isEmpty) {
    return Response.json(
      statusCode: 422,
      body: {'error': 'El campo titulo es obligatorio'},
    );
  }

  final usuario = context.read<UsuarioAutenticado>();
  final service = context.read<TareaService>();
  final resultado = await service.crear(titulo: titulo.trim(), usuarioId: usuario.id);

  return switch (resultado) {
    TareaOk(:final tarea) => Response.json(statusCode: 201, body: tarea.toJson()),
    LimiteAlcanzado(:final maximo) => Response.json(
        statusCode: 422,
        body: {'error': 'Limite de $maximo tareas activas alcanzado'},
      ),
    _ => Response(statusCode: 500),
  };
}
```

Observa que el handler nunca toca el `Pool` ni el `TareaRepository`. Su único trabajo es parsear la request, llamar al servicio, y mapear el resultado a un código HTTP.

---

## 3. JWT y autenticación

### Dependencia

```yaml
dependencies:
  dart_jsonwebtoken: ^2.14.0
```

### Modelo del usuario autenticado

```dart
// lib/models/usuario_autenticado.dart

class UsuarioAutenticado {
  const UsuarioAutenticado({
    required this.id,
    required this.email,
    required this.rol,
  });

  final int id;
  final String email;
  final String rol;

  factory UsuarioAutenticado.fromJwtPayload(Map<String, dynamic> payload) =>
      UsuarioAutenticado(
        id: payload['sub'] as int,
        email: payload['email'] as String,
        rol: payload['rol'] as String? ?? 'usuario',
      );
}
```

### Endpoint de login (ruta pública)

```dart
// routes/auth/login.dart

import 'dart:io';
import 'package:dart_frog/dart_frog.dart';
import 'package:dart_jsonwebtoken/dart_jsonwebtoken.dart';
import 'package:postgres/postgres.dart';

Future<Response> onRequest(RequestContext context) async {
  if (context.request.method != HttpMethod.post) {
    return Response(statusCode: 405);
  }

  final body = await context.request.json() as Map<String, dynamic>;
  final email = body['email'] as String?;
  final password = body['password'] as String?;

  if (email == null || password == null) {
    return Response.json(
      statusCode: 400,
      body: {'error': 'email y password son obligatorios'},
    );
  }

  final pool = context.read<Pool>();
  final result = await pool.execute(
    Sql.named('SELECT id, email, rol FROM usuarios '
        'WHERE email = @email AND password_hash = crypt(@pwd, password_hash)'),
    parameters: {'email': email, 'pwd': password},
  );

  if (result.isEmpty) {
    return Response.json(
      statusCode: 401,
      body: {'error': 'Credenciales invalidas'},
    );
  }

  final row = result.first.toColumnMap();
  final secretKey = Platform.environment['JWT_SECRET'] ?? 'dev_secret_cambia_en_prod';

  final jwt = JWT(
    {
      'sub': row['id'],
      'email': row['email'],
      'rol': row['rol'],
    },
    issuer: 'mi_api',
  );

  final token = jwt.sign(
    SecretKey(secretKey),
    expiresIn: const Duration(hours: 8),
  );

  return Response.json(body: {'token': token});
}
```

### Middleware de autenticación

Este middleware va en `routes/tareas/_middleware.dart`. Lee el header `Authorization`, verifica el JWT y, si es válido, inyecta `UsuarioAutenticado`. Si no, corta la cadena y devuelve 401 sin llegar al handler.

```dart
// lib/middleware/auth_middleware.dart
// (función reutilizable, no un archivo de ruta)

import 'dart:io';
import 'package:dart_frog/dart_frog.dart';
import 'package:dart_jsonwebtoken/dart_jsonwebtoken.dart';
import '../models/usuario_autenticado.dart';

Middleware autenticacionMiddleware() {
  return (Handler handler) {
    return (RequestContext context) async {
      final authHeader = context.request.headers['authorization'] ?? '';

      if (!authHeader.startsWith('Bearer ')) {
        return Response.json(
          statusCode: 401,
          body: {'error': 'Token requerido'},
        );
      }

      final token = authHeader.substring(7);
      final secretKey = Platform.environment['JWT_SECRET'] ?? 'dev_secret_cambia_en_prod';

      try {
        final jwt = JWT.verify(token, SecretKey(secretKey));
        final payload = jwt.payload as Map<String, dynamic>;
        final usuario = UsuarioAutenticado.fromJwtPayload(payload);

        // Inyectamos el usuario autenticado para que los handlers lo lean
        return handler(context.provide<UsuarioAutenticado>(() => usuario));
      } on JWTExpiredException {
        return Response.json(
          statusCode: 401,
          body: {'error': 'Token expirado'},
        );
      } on JWTException catch (e) {
        return Response.json(
          statusCode: 401,
          body: {'error': 'Token invalido: ${e.message}'},
        );
      }
    };
  };
}
```

La clave es `context.provide<T>(() => value)`: devuelve un nuevo `RequestContext` con el provider añadido y luego pasa ese contexto enriquecido al siguiente handler en la cadena.

### Middleware de la carpeta tareas (auth + providers)

```dart
// routes/tareas/_middleware.dart

import 'package:dart_frog/dart_frog.dart';
import 'package:postgres/postgres.dart';
import '../../lib/middleware/auth_middleware.dart';
import '../../lib/repositories/tarea_repository.dart';
import '../../lib/services/tarea_service.dart';

Handler middleware(Handler handler) {
  return handler
      // 1. Primero verificamos que el usuario está autenticado
      .use(autenticacionMiddleware())
      // 2. Luego inyectamos repositorio y servicio (ya podemos leer Pool del global)
      .use(provider<TareaRepository>(
        (context) => TareaRepository(context.read<Pool>()),
      ))
      .use(provider<TareaService>(
        (context) => TareaService(context.read<TareaRepository>()),
      ));
}
```

Las rutas en `routes/auth/` no tienen este `_middleware.dart`, por lo que son públicas.

### Leyendo el usuario autenticado en el handler

```dart
// routes/tareas/[id].dart

import 'package:dart_frog/dart_frog.dart';
import '../../lib/models/usuario_autenticado.dart';
import '../../lib/services/tarea_service.dart';

Future<Response> onRequest(RequestContext context, String id) async {
  final tareaId = int.tryParse(id);
  if (tareaId == null) {
    return Response.json(statusCode: 400, body: {'error': 'id debe ser un entero'});
  }

  return switch (context.request.method) {
    HttpMethod.get    => _obtener(context, tareaId),
    HttpMethod.put    => _actualizar(context, tareaId),
    HttpMethod.delete => _eliminar(context, tareaId),
    _                 => Future.value(Response(statusCode: 405)),
  };
}

Future<Response> _obtener(RequestContext context, int id) async {
  final usuario = context.read<UsuarioAutenticado>();
  final service = context.read<TareaService>();

  // El servicio filtra por usuarioId: un usuario no puede leer tareas de otro
  final resultado = await service.listar(usuarioId: usuario.id);
  final tarea = resultado.tareas.where((t) => t.id == id).firstOrNull;

  if (tarea == null) return Response(statusCode: 404);
  return Response.json(body: tarea.toJson());
}

Future<Response> _actualizar(RequestContext context, int id) async {
  final body = await context.request.json() as Map<String, dynamic>;
  final usuario = context.read<UsuarioAutenticado>();
  final service = context.read<TareaService>();

  final resultado = await service.actualizar(
    id,
    usuarioId: usuario.id,
    titulo: body['titulo'] as String?,
    completada: body['completada'] as bool?,
  );

  return switch (resultado) {
    TareaOk(:final tarea)  => Response.json(body: tarea.toJson()),
    TareaNoEncontrada()    => Response(statusCode: 404),
    _                      => Response(statusCode: 500),
  };
}

Future<Response> _eliminar(RequestContext context, int id) async {
  final usuario = context.read<UsuarioAutenticado>();
  final service = context.read<TareaService>();

  final resultado = await service.eliminar(id, usuarioId: usuario.id);

  return switch (resultado) {
    TareaOk()          => Response(statusCode: 204),
    TareaNoEncontrada() => Response(statusCode: 404),
    _                  => Response(statusCode: 500),
  };
}
```

---

## 4. WebSockets en Dart Frog

Dart Frog está construido sobre Shelf. Eso significa que cualquier paquete `shelf_*` funciona dentro de un handler de Dart Frog, siempre que entiendas cómo convertir entre los tipos de ambos.

### Dependencia

```yaml
dependencies:
  shelf_web_socket: ^2.0.0
```

### Hub de difusión

El hub centraliza las conexiones activas y permite hacer broadcast a todos.

```dart
// lib/ws/tarea_hub.dart

import 'dart:async';
import 'package:web_socket_channel/web_socket_channel.dart';

class TareaHub {
  final Map<String, WebSocketChannel> _clientes = {};

  void registrar(String id, WebSocketChannel canal) {
    _clientes[id] = canal;
    canal.stream.listen(
      (_) {}, // los clientes solo reciben, no envían en este ejemplo
      onDone: () => _clientes.remove(id),
    );
  }

  void difundir(Object mensaje) {
    for (final canal in List.of(_clientes.values)) {
      canal.sink.add(mensaje);
    }
  }

  int get clientesConectados => _clientes.length;
}
```

### Inyectando el hub como singleton en el middleware global

```dart
// routes/_middleware.dart  (actualizado)

import 'dart:io';
import 'package:dart_frog/dart_frog.dart';
import 'package:postgres/postgres.dart';
import '../lib/ws/tarea_hub.dart';

final _pool = _crearPool();
final _hub = TareaHub(); // singleton de la vida del proceso

Pool _crearPool() => Pool.withEndpoints(/* ... igual que antes ... */);

Handler middleware(Handler handler) {
  return handler
      .use(requestLogger())
      .use(provider<Pool>((_) => _pool))
      .use(provider<TareaHub>((_) => _hub));
}
```

### Handler WebSocket

```dart
// routes/ws/index.dart

import 'package:dart_frog/dart_frog.dart';
import 'package:shelf_web_socket/shelf_web_socket.dart';
import 'package:uuid/uuid.dart';
import '../../lib/ws/tarea_hub.dart';

// Dart Frog llama a onRequest con un RequestContext.
// Convertimos al handler de shelf_web_socket manualmente.
Future<Response> onRequest(RequestContext context) async {
  final hub = context.read<TareaHub>();

  // webSocketHandler es un shelf Handler; lo invocamos con la request subyacente
  final shelfHandler = webSocketHandler((WebSocketChannel canal, String? protocolo) {
    final id = const Uuid().v4();
    hub.registrar(id, canal);
    // Notificamos al cliente su id de conexión
    canal.sink.add('{"tipo":"conectado","id":"$id","clientes":${hub.clientesConectados}}');
  });

  // Convertimos la Request de Dart Frog (que es una shelf Request) al shelf handler
  return shelfHandler(context.request) as Future<Response>;
}
```

### Usando el hub desde un endpoint REST para notificar en tiempo real

Cuando alguien crea una tarea, podemos notificar a todos los clientes WebSocket conectados:

```dart
// routes/tareas/index.dart  (fragmento actualizado)

import '../../lib/ws/tarea_hub.dart';
import 'dart:convert';

Future<Response> _crear(RequestContext context) async {
  // ... validación y lógica igual que antes ...

  final resultado = await service.crear(titulo: titulo.trim(), usuarioId: usuario.id);

  return switch (resultado) {
    TareaOk(:final tarea) => () {
        // Notificamos a todos los clientes WS conectados
        final hub = context.read<TareaHub>();
        hub.difundir(jsonEncode({
          'tipo': 'tarea_creada',
          'tarea': tarea.toJson(),
        }));
        return Response.json(statusCode: 201, body: tarea.toJson());
      }(),
    LimiteAlcanzado(:final maximo) => Response.json(
        statusCode: 422,
        body: {'error': 'Limite de $maximo tareas activas alcanzado'},
      ),
    _ => Response(statusCode: 500),
  };
}
```

---

## 5. Testing avanzado

### Dependencias

```yaml
dev_dependencies:
  test: ^1.25.0
  mocktail: ^1.0.3
  dart_frog_test: ^0.1.2
```

### Mock del repositorio

```dart
// test/mocks.dart

import 'package:mocktail/mocktail.dart';
import 'package:mi_api/repositories/tarea_repository.dart';
import 'package:mi_api/models/tarea.dart';

class MockTareaRepository extends Mock implements TareaRepository {}

// Valores de fallback necesarios para mocktail con tipos no primitivos
void registrarFallbacks() {
  registerFallbackValue(
    const Tarea(id: 0, titulo: '', completada: false, usuarioId: 0),
  );
}
```

### Testeando el servicio directamente (sin HTTP)

```dart
// test/services/tarea_service_test.dart

import 'package:test/test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:mi_api/services/tarea_service.dart';
import 'package:mi_api/models/tarea.dart';
import '../mocks.dart';

void main() {
  late MockTareaRepository mockRepo;
  late TareaService service;

  setUp(() {
    registrarFallbacks();
    mockRepo = MockTareaRepository();
    service = TareaService(mockRepo);
  });

  group('TareaService.crear', () {
    test('crea la tarea cuando el usuario esta por debajo del limite', () async {
      // Simular que el usuario tiene 5 tareas activas
      when(() => mockRepo.listar(usuarioId: 1)).thenAnswer(
        (_) async => List.generate(
          5,
          (i) => Tarea(id: i, titulo: 'T$i', completada: false, usuarioId: 1),
        ),
      );
      when(() => mockRepo.crear(titulo: any(named: 'titulo'), usuarioId: 1))
          .thenAnswer(
        (_) async => const Tarea(id: 6, titulo: 'Nueva', completada: false, usuarioId: 1),
      );

      final resultado = await service.crear(titulo: 'Nueva', usuarioId: 1);

      expect(resultado, isA<TareaOk>());
      expect((resultado as TareaOk).tarea.titulo, 'Nueva');
    });

    test('rechaza cuando se alcanza el limite de 100 tareas activas', () async {
      when(() => mockRepo.listar(usuarioId: 1)).thenAnswer(
        (_) async => List.generate(
          100,
          (i) => Tarea(id: i, titulo: 'T$i', completada: false, usuarioId: 1),
        ),
      );

      final resultado = await service.crear(titulo: 'Una mas', usuarioId: 1);

      expect(resultado, isA<LimiteAlcanzado>());
      verifyNever(() => mockRepo.crear(titulo: any(named: 'titulo'), usuarioId: any(named: 'usuarioId')));
    });
  });
}
```

### Testeando el handler con providers mock

`RequestContext.test` acepta una lista de providers que sobreescriben cualquier provider del middleware real. En tests de handlers, inyectas los mocks directamente.

```dart
// test/routes/tareas/index_test.dart

import 'package:dart_frog/dart_frog.dart';
import 'package:dart_frog_test/dart_frog_test.dart';
import 'package:test/test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:mi_api/models/usuario_autenticado.dart';
import 'package:mi_api/models/tarea.dart';
import 'package:mi_api/services/tarea_service.dart';
import '../../../routes/tareas/index.dart' as tareas_index;
import '../../mocks.dart';

class MockTareaService extends Mock implements TareaService {}

void main() {
  late MockTareaService mockService;
  late UsuarioAutenticado usuarioTest;

  setUp(() {
    registrarFallbacks();
    mockService = MockTareaService();
    usuarioTest = const UsuarioAutenticado(id: 1, email: 'test@test.com', rol: 'usuario');
  });

  group('GET /tareas', () {
    test('devuelve 200 con la lista de tareas del usuario', () async {
      when(() => mockService.listar(usuarioId: 1)).thenAnswer(
        (_) async => TareasOk([
          const Tarea(id: 1, titulo: 'Estudiar Dart', completada: false, usuarioId: 1),
          const Tarea(id: 2, titulo: 'Hacer ejercicio', completada: true, usuarioId: 1),
        ]),
      );

      final request = Request('GET', Uri.parse('http://localhost/tareas'));
      final context = RequestContext.test(
        request: request,
        provide: [
          provider<UsuarioAutenticado>((_) => usuarioTest),
          provider<TareaService>((_) => mockService),
        ],
      );

      final response = await tareas_index.onRequest(context);

      expect(response.statusCode, 200);
      final body = await response.json() as List<dynamic>;
      expect(body, hasLength(2));
      expect(body.first['titulo'], 'Estudiar Dart');
    });
  });

  group('POST /tareas', () {
    test('devuelve 201 con la tarea creada', () async {
      when(() => mockService.crear(titulo: 'Nueva tarea', usuarioId: 1)).thenAnswer(
        (_) async => TareaOk(
          const Tarea(id: 10, titulo: 'Nueva tarea', completada: false, usuarioId: 1),
        ),
      );

      final request = Request(
        'POST',
        Uri.parse('http://localhost/tareas'),
        body: '{"titulo":"Nueva tarea"}',
        headers: {'content-type': 'application/json'},
      );
      final context = RequestContext.test(
        request: request,
        provide: [
          provider<UsuarioAutenticado>((_) => usuarioTest),
          provider<TareaService>((_) => mockService),
        ],
      );

      final response = await tareas_index.onRequest(context);

      expect(response.statusCode, 201);
      final body = await response.json() as Map<String, dynamic>;
      expect(body['id'], 10);
    });

    test('devuelve 422 con titulo vacio', () async {
      final request = Request(
        'POST',
        Uri.parse('http://localhost/tareas'),
        body: '{"titulo":""}',
        headers: {'content-type': 'application/json'},
      );
      final context = RequestContext.test(
        request: request,
        provide: [
          provider<UsuarioAutenticado>((_) => usuarioTest),
          provider<TareaService>((_) => mockService),
        ],
      );

      final response = await tareas_index.onRequest(context);

      expect(response.statusCode, 422);
      verifyNever(() => mockService.crear(titulo: any(named: 'titulo'), usuarioId: any(named: 'usuarioId')));
    });

    test('devuelve 422 cuando se alcanza el limite', () async {
      when(() => mockService.crear(titulo: any(named: 'titulo'), usuarioId: 1)).thenAnswer(
        (_) async => LimiteAlcanzado(100),
      );

      final request = Request(
        'POST',
        Uri.parse('http://localhost/tareas'),
        body: '{"titulo":"Una mas"}',
        headers: {'content-type': 'application/json'},
      );
      final context = RequestContext.test(
        request: request,
        provide: [
          provider<UsuarioAutenticado>((_) => usuarioTest),
          provider<TareaService>((_) => mockService),
        ],
      );

      final response = await tareas_index.onRequest(context);
      expect(response.statusCode, 422);
    });
  });
}
```

### Testeando rutas autenticadas: inyectar UsuarioAutenticado

El middleware de auth no corre en unit tests de handlers. Simplemente incluyes el `UsuarioAutenticado` en la lista de providers del `RequestContext.test`. Si quieres probar el middleware de auth en sí mismo, lo pruebas como cualquier función de Dart:

```dart
// test/middleware/auth_middleware_test.dart

import 'dart:io';
import 'package:dart_frog/dart_frog.dart';
import 'package:dart_frog_test/dart_frog_test.dart';
import 'package:dart_jsonwebtoken/dart_jsonwebtoken.dart';
import 'package:test/test.dart';
import 'package:mi_api/middleware/auth_middleware.dart';
import 'package:mi_api/models/usuario_autenticado.dart';

void main() {
  const secret = 'test_secret';

  // Forzamos la variable de entorno para los tests
  setUp(() => Platform.environment['JWT_SECRET'] = secret);  // solo ilustrativo

  String _crearToken({int sub = 42, String email = 'u@e.com', String rol = 'usuario'}) {
    final jwt = JWT({'sub': sub, 'email': email, 'rol': rol});
    return jwt.sign(SecretKey(secret), expiresIn: const Duration(hours: 1));
  }

  group('autenticacionMiddleware', () {
    test('inyecta UsuarioAutenticado con token valido', () async {
      final token = _crearToken();
      final request = Request(
        'GET',
        Uri.parse('http://localhost/tareas'),
        headers: {'authorization': 'Bearer $token'},
      );

      UsuarioAutenticado? capturedUser;
      final handler = autenticacionMiddleware()(
        (context) {
          capturedUser = context.read<UsuarioAutenticado>();
          return Response(statusCode: 200);
        },
      );

      final context = RequestContext.test(request: request);
      final response = await handler(context);

      expect(response.statusCode, 200);
      expect(capturedUser?.id, 42);
      expect(capturedUser?.email, 'u@e.com');
    });

    test('devuelve 401 sin header Authorization', () async {
      final request = Request('GET', Uri.parse('http://localhost/tareas'));
      final handler = autenticacionMiddleware()((_) => Response(statusCode: 200));
      final context = RequestContext.test(request: request);

      final response = await handler(context);
      expect(response.statusCode, 401);
    });

    test('devuelve 401 con token invalido', () async {
      final request = Request(
        'GET',
        Uri.parse('http://localhost/tareas'),
        headers: {'authorization': 'Bearer token.falso.aqui'},
      );
      final handler = autenticacionMiddleware()((_) => Response(statusCode: 200));
      final context = RequestContext.test(request: request);

      final response = await handler(context);
      expect(response.statusCode, 401);
    });
  });
}
```

### Test de integración: servidor real

Para un test de integración completo, levanta el servidor con `dart_frog dev` en un proceso separado y usa `http` para hacer requests reales:

```dart
// test/integration/tareas_integration_test.dart

import 'dart:convert';
import 'dart:io';
import 'package:http/http.dart' as http;
import 'package:test/test.dart';

void main() {
  late Process proceso;
  const baseUrl = 'http://localhost:8080';

  setUpAll(() async {
    // Levanta el servidor en modo dev
    proceso = await Process.start(
      'dart_frog',
      ['dev', '--port', '8080'],
      workingDirectory: '/ruta/al/proyecto',
      environment: {
        'DB_HOST': 'localhost',
        'DB_NAME': 'mi_app_test',
        'JWT_SECRET': 'test_secret',
      },
    );

    // Espera a que el servidor esté listo
    await Future.doWhile(() async {
      await Future<void>.delayed(const Duration(milliseconds: 300));
      try {
        final response = await http.get(Uri.parse('$baseUrl/')).timeout(
          const Duration(milliseconds: 200),
        );
        return response.statusCode != 200;
      } catch (_) {
        return true; // seguir esperando
      }
    });
  });

  tearDownAll(() => proceso.kill());

  group('flujo completo de autenticación y tareas', () {
    late String token;

    test('login obtiene un token', () async {
      final response = await http.post(
        Uri.parse('$baseUrl/auth/login'),
        headers: {'content-type': 'application/json'},
        body: jsonEncode({'email': 'test@test.com', 'password': 'secret'}),
      );

      expect(response.statusCode, 200);
      final body = jsonDecode(response.body) as Map<String, dynamic>;
      token = body['token'] as String;
      expect(token, isNotEmpty);
    });

    test('GET /tareas requiere token', () async {
      final response = await http.get(Uri.parse('$baseUrl/tareas'));
      expect(response.statusCode, 401);
    });

    test('POST /tareas crea una tarea autenticado', () async {
      final response = await http.post(
        Uri.parse('$baseUrl/tareas'),
        headers: {
          'content-type': 'application/json',
          'authorization': 'Bearer $token',
        },
        body: jsonEncode({'titulo': 'Tarea de integration test'}),
      );

      expect(response.statusCode, 201);
      final body = jsonDecode(response.body) as Map<String, dynamic>;
      expect(body['titulo'], 'Tarea de integration test');
    });
  });
}
```

---

## 6. Dart Frog vs Shelf: cuándo usar cada uno

Dart Frog **usa Shelf internamente**. No son opciones excluyentes: puedes usar paquetes `shelf_*` dentro de un proyecto Dart Frog (como hicimos con `shelf_web_socket`). La pregunta real es qué framework te da la estructura base del proyecto.

| Criterio | Shelf puro | Dart Frog |
|---|---|---|
| Equipo pequeño, prototipo rápido | Bien: menos convenciones que aprender | Bien: CLI genera estructura base al instante |
| API grande con muchas rutas | Requiere disciplina manual de organización | File-system routing escala naturalmente |
| Convención vs configuración | Configuración total: defines todo tú | Convención fuerte: el sistema de archivos manda |
| Hot reload en desarrollo | No incluido (usas `dart run` o watchexec) | Incluido con `dart_frog dev` |
| Routing complejo (regex, prefijos) | `shelf_router` permite cualquier patrón | Solo file-system; los casos complejos se vuelven verbosos |
| Equipos que conocen Next.js/Nuxt | Curva de aprendizaje normal | Muy familiar: misma filosofía de file-system routing |
| Microservicio con 2-3 endpoints | Shelf puede ser más ligero (menos dependencias) | Dart Frog agrega convención útil incluso en proyectos chicos |
| Mezclar paquetes shelf_* | Nativo | Compatible: Dart Frog expone la `shelf.Request` subyacente |
| Control total del pipeline | Total | Parcial: el framework controla el ciclo de vida de las rutas |
| Deploy en Docker | Ambos compilan a un binario con `dart compile` | `dart_frog build` genera un binario listo para contenerizar |

**Regla práctica:** usa Shelf cuando necesitas un control muy fino del pipeline o cuando el equipo prefiere no tener convenciones de nombres de archivo. Usa Dart Frog cuando quieres estructura desde el día uno, hot reload, y un sistema de DI simple basado en providers.

---

## Buenas prácticas

**Separacion de capas**
- La regla de oro: si un archivo en `routes/` importa `package:postgres`, hay algo mal. El handler nunca toca la base de datos directamente.
- Los modelos en `lib/models/` no importan ni `dart_frog` ni `postgres`. Son PODO (Plain Old Dart Objects).

**Pool de conexiones**
- Crea el `Pool` como variable top-level del archivo `_middleware.dart`, no dentro del closure del `provider`. El closure se ejecuta por request; la variable top-level se inicializa una vez.
- Configura `maxConnectionCount` según tu carga esperada. El valor por defecto puede ser demasiado bajo en producción.

**JWT**
- Nunca pongas el `JWT_SECRET` en el código fuente. Usa variables de entorno o un gestor de secretos.
- Agrega `iss` (issuer) y valídalo en el `JWT.verify` para evitar que tokens de otros servicios sean aceptados.
- Usa tokens de corta duración (< 8 horas) y provee un endpoint de refresh.

**Providers**
- Los providers de Dart Frog son lazy por defecto: el closure se ejecuta la primera vez que alguien llama a `context.read<T>()` en esa request. Si el servicio hace trabajo pesado en el constructor, lo haces por cada request que lo use.
- Para dependencias verdaderamente singleton (como `Pool` o `TareaHub`), inicialízalas fuera del closure.

**WebSockets**
- El `TareaHub` debe manejar la desconexión limpiando el mapa de clientes. El listener en `canal.stream` con `onDone` garantiza esto.
- En producción con múltiples instancias del servidor (varios pods en Kubernetes), el hub en memoria no funciona para broadcast entre pods. Necesitas un pub/sub externo (Redis, por ejemplo).

**Testing**
- Prueba los servicios de forma aislada con mocks del repositorio. Son los tests más baratos y más rápidos.
- Prueba los handlers con `RequestContext.test` y mocks del servicio. No necesitas base de datos.
- Los tests de integración (servidor real + BD de test) son los más lentos: ejecútalos solo en CI, no en cada save.
- Usa `mocktail` en lugar de `mockito`: no requiere generación de código (`build_runner`).

---

## Errores comunes

**Crear el Pool dentro del closure del provider**
```dart
// MAL: crea un pool nuevo por cada request
.use(provider<Pool>((_) => Pool.withEndpoints([...])))

// BIEN: pool singleton, el closure solo lo devuelve
final _pool = Pool.withEndpoints([...]);
// ...
.use(provider<Pool>((_) => _pool))
```

**Orden incorrecto de .use()**
Los middlewares se ejecutan en orden inverso al `.use()`. Si el servicio depende del repositorio, el repositorio debe registrarse en un `.use()` posterior (más interno en la cadena). Si pones el servicio antes que el repositorio, `context.read<TareaRepository>()` fallará con excepción en runtime.

```dart
// MAL: el servicio intenta leer el repo que aún no está inyectado
handler
  .use(provider<TareaService>((ctx) => TareaService(ctx.read<TareaRepository>())))
  .use(provider<TareaRepository>((ctx) => TareaRepository(ctx.read<Pool>())));

// BIEN: repositorio se inyecta antes (más al final de la cadena .use())
handler
  .use(provider<TareaRepository>((ctx) => TareaRepository(ctx.read<Pool>())))
  .use(provider<TareaService>((ctx) => TareaService(ctx.read<TareaRepository>())));
```

**Poner lógica de negocio en el middleware**
El middleware es para infraestructura transversal: logging, auth, inyección de dependencias. Si te encuentras tomando decisiones de negocio en un middleware (validar reglas de negocio, calcular cosas del dominio), muévelo al servicio.

**Olvidar await en context.request.json()**
`context.request.json()` devuelve un `Future`. Sin `await`, obtienes el `Future<dynamic>` en lugar del mapa, y el cast a `Map<String, dynamic>` lanzará una excepción críptica en runtime.

**Asumir que `dart_frog dev` y el binario de producción se comportan igual**
El servidor de desarrollo regenera las rutas automáticamente y tiene hot reload. El binario de producción (`dart_frog build`) es estático. Siempre prueba el binario compilado antes de hacer deploy:

```bash
dart_frog build
docker build -t mi_api .
docker run --env-file .env mi_api
```

**Usar tipos no registrados con mocktail**
Si un método mock recibe un objeto de tipo personalizado como argumento y no llamas a `registerFallbackValue(...)` para ese tipo, mocktail lanzará un `StateError` al configurar `any(named: ...)`. Registra todos los fallbacks en `setUp` o en `setUpAll`.
