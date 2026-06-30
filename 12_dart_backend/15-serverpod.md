# 15. Serverpod: framework full-stack Dart

## ¿Qué es Serverpod y cuándo usarlo?

Serverpod es un framework full-stack para Dart que genera automáticamente el código del servidor, los modelos de datos, el cliente tipado y las migraciones de base de datos. El servidor expone **endpoints** que son funciones Dart normales; el generador de código crea una clase cliente que llama a esas funciones con tipado completo en cualquier aplicación Dart o Flutter. No escribes HTTP ni JSON a mano: Serverpod lo gestiona todo.

### Comparativa de frameworks backend en Dart

| Característica | Shelf | Dart Frog | Serverpod |
|---|---|---|---|
| Nivel de abstracción | Bajo (HTTP puro) | Medio (convencion por archivos) | Alto (RPC + ORM + generación) |
| Control manual | Máximo | Medio | Bajo (opinionated) |
| Routing | Manual con `shelf_router` | Sistema de archivos | Automático por endpoints |
| Base de datos | Manual (cualquier driver) | Manual (cualquier driver) | ORM integrado (PostgreSQL) |
| Autenticación | Manual (JWT, etc.) | Manual | Paquete oficial integrado |
| Tiempo real | Manual (WebSockets) | Manual | Stream endpoints integrados |
| Generación de código | No | No | Sí (modelos, cliente, migraciones) |
| Cliente tipado para Flutter | No | No | Sí (generado automáticamente) |
| Caché | Manual | Manual | Local + Redis integrado |
| Curva de aprendizaje | Baja | Baja-Media | Media-Alta |
| Complejidad del proyecto | Baja | Baja-Media | Alta (3 paquetes generados) |

### Cuándo elegir Serverpod

**Ideal para:**
- Equipos full-stack que usan Dart en servidor y Flutter en cliente
- Apps que necesitan autenticación, ORM, tiempo real y caché desde el primer día
- Proyectos donde el tipado compartido entre cliente y servidor elimina errores de integración
- Aplicaciones medianas-grandes con múltiples modelos de datos y relaciones

**No ideal para:**
- APIs simples sin cliente Flutter (Shelf o Dart Frog son más ligeros)
- Microservicios que exponen endpoints HTTP estándar a clientes de otros lenguajes
- Equipos que prefieren control manual sobre el stack
- Proyectos que no pueden tener dependencia de PostgreSQL + Redis

---

## Instalación y proyecto nuevo

### Requisitos previos

- Dart SDK 3.x
- Docker y Docker Compose (para PostgreSQL + Redis)
- `dart pub global activate serverpod_cli`

```bash
# Instalar la CLI de Serverpod globalmente
dart pub global activate serverpod_cli

# Verificar instalación
serverpod --version

# Crear un nuevo proyecto (genera los tres paquetes)
serverpod create mi_app

# El comando crea:
#   mi_app/
#     mi_app_server/    <- servidor (editas aquí)
#     mi_app_client/    <- cliente generado (no edites)
#     mi_app_flutter/   <- app Flutter de ejemplo (opcional)
```

### Arrancar el proyecto en desarrollo

```bash
cd mi_app/mi_app_server

# Levantar PostgreSQL y Redis con Docker
docker compose up --build --detach

# Aplicar migraciones iniciales y arrancar el servidor
dart bin/main.dart --apply-migrations

# En ejecuciones siguientes (sin migraciones nuevas)
dart bin/main.dart
# Servidor escuchando en http://localhost:8080
# Insights disponibles en http://localhost:8081
```

---

## Estructura del proyecto

Serverpod genera tres paquetes Dart independientes en la misma carpeta raíz:

```text
mi_app/
  mi_app_server/                  <- paquete servidor (editable)
    bin/
      main.dart                   <- punto de entrada
    lib/
      src/
        endpoints/                <- lógica de negocio (creas aquí)
          tarea_endpoint.dart
        models/                   <- definiciones YAML de modelos
          tarea.yaml
    generated/                    <- código auto-generado (NO edites)
      protocol/
        tarea.dart                <- clase Dart del modelo
        endpoints/
          tarea_endpoint.dart     <- registros del endpoint
      migration/
        YYYYMMDD123456/           <- migraciones SQL generadas
    docker-compose.yaml           <- PostgreSQL + Redis para desarrollo
    pubspec.yaml

  mi_app_client/                  <- paquete cliente (NO edites)
    lib/
      mi_app_client.dart          <- export principal
      src/
        protocol/
          tarea.dart              <- misma clase Tarea (compartida)
        client.dart               <- cliente RPC tipado
    pubspec.yaml

  mi_app_flutter/                 <- app Flutter de ejemplo
    lib/
      main.dart
    pubspec.yaml
```

La regla fundamental: **edita solo `mi_app_server/lib/src/`**. Todo lo que hay en `generated/` y en `mi_app_client/` se sobreescribe con `serverpod generate`.

---

## Modelos: YAML a código generado

### Definición de un modelo

Los modelos se definen en archivos YAML dentro de `mi_app_server/lib/src/models/`. Serverpod lee esos archivos y genera las clases Dart con ORM, serialización JSON y código de migración SQL.

```yaml
# mi_app_server/lib/src/models/tarea.yaml
class: Tarea
table: tareas
fields:
  titulo: String
  completada: bool, default=false
  descripcion: String?
  creadaEn: DateTime
  usuarioId: int
```

Campos disponibles:

| Tipo YAML | Tipo Dart generado |
|---|---|
| `String` | `String` |
| `String?` | `String?` (nullable) |
| `int` | `int` |
| `double` | `double` |
| `bool` | `bool` |
| `DateTime` | `DateTime` |
| `ByteData` | `ByteData` |
| `List<String>` | `List<String>` |
| `Map<String, dynamic>` | `Map<String, dynamic>` |

### Generar el código

```bash
# Desde mi_app_server/ o desde la raíz mi_app/
serverpod generate
```

Este comando:
1. Lee todos los archivos `.yaml` en `lib/src/models/`
2. Genera las clases Dart en `generated/protocol/`
3. Genera el cliente en `mi_app_client/lib/`
4. Genera la migración SQL en `generated/migration/`

### Clase generada (no edites este archivo)

```dart
// mi_app_server/generated/protocol/tarea.dart (generado)
class Tarea extends TableRow implements SerializableModel {
  Tarea({
    int? id,
    required this.titulo,
    required this.completada,
    this.descripcion,
    required this.creadaEn,
    required this.usuarioId,
  });

  @override
  int? id;
  String titulo;
  bool completada;
  String? descripcion;
  DateTime creadaEn;
  int usuarioId;

  // ORM integrado
  static final db = TareaRepository._();

  // copyWith generado
  Tarea copyWith({
    int? id,
    String? titulo,
    bool? completada,
    String? descripcion,
    DateTime? creadaEn,
    int? usuarioId,
  });

  // Serialización JSON generada
  @override
  Map<String, dynamic> toJson();
  factory Tarea.fromJson(Map<String, dynamic> json);
}
```

### Modelo con relación (pertenece a otro modelo)

```yaml
# mi_app_server/lib/src/models/tarea.yaml
class: Tarea
table: tareas
fields:
  titulo: String
  completada: bool, default=false
  creadaEn: DateTime
  usuarioId: int
  usuario: serverpod_auth:UserInfo?, relation(parent=usuarioId)
```

```yaml
# Modelo de comentario que pertenece a Tarea
# mi_app_server/lib/src/models/comentario.yaml
class: Comentario
table: comentarios
fields:
  contenido: String
  creadaEn: DateTime
  tareaId: int
  tarea: Tarea?, relation(parent=tareaId)
```

Después de `serverpod generate`, puedes cargar relaciones con `include`:

```dart
// Carga la tarea junto con su usuario relacionado
final tareas = await Tarea.db.find(
  session,
  include: TareaInclude(usuario: UserInfoInclude()),
);
```

### Tipos especiales en YAML

```yaml
# Enums
class: EstadoTarea
type: enum
values:
  - pendiente
  - enProceso
  - completada

# Clase sin tabla (solo serialización, sin ORM)
class: ResumenTareas
fields:
  total: int
  completadas: int
  pendientes: int
```

```yaml
# Modelo que usa el enum
class: Tarea
table: tareas
fields:
  titulo: String
  estado: EstadoTarea
  creadaEn: DateTime
  usuarioId: int
```

---

## Endpoints: RPC tipado

Un endpoint es una clase que extiende `Endpoint`. Cada método público que devuelve un `Future` se convierte en una llamada RPC tipada disponible en el cliente generado.

### Endpoint completo con CRUD

```dart
// mi_app_server/lib/src/endpoints/tarea_endpoint.dart
import 'package:serverpod/serverpod.dart';
import 'package:mi_app_server/src/generated/protocol.dart';

class TareaEndpoint extends Endpoint {
  // Endpoint público: cualquiera puede llamarlo
  Future<List<Tarea>> listarPublicas(Session session) async {
    return Tarea.db.find(
      session,
      where: (t) => t.completada.equals(false),
      orderBy: (t) => t.creadaEn,
      orderDescending: true,
    );
  }

  // Requiere usuario autenticado
  @override
  bool get requireLogin => true;

  Future<Tarea> crear(Session session, String titulo, {String? descripcion}) async {
    final userId = await session.auth.authenticatedUserId;

    final nuevaTarea = Tarea(
      titulo: titulo,
      completada: false,
      descripcion: descripcion,
      creadaEn: DateTime.now().toUtc(),
      usuarioId: userId!,
    );

    return Tarea.db.insertRow(session, nuevaTarea);
  }

  Future<List<Tarea>> misTareas(Session session) async {
    final userId = await session.auth.authenticatedUserId;

    return Tarea.db.find(
      session,
      where: (t) => t.usuarioId.equals(userId!),
      orderBy: (t) => t.creadaEn,
      orderDescending: true,
    );
  }

  Future<Tarea> obtener(Session session, int id) async {
    final userId = await session.auth.authenticatedUserId;
    final tarea = await Tarea.db.findById(session, id);

    if (tarea == null) {
      throw Exception('Tarea no encontrada');
    }
    if (tarea.usuarioId != userId) {
      throw Exception('Sin permiso para acceder a esta tarea');
    }

    return tarea;
  }

  Future<Tarea> completar(Session session, int id) async {
    final userId = await session.auth.authenticatedUserId;
    final tarea = await Tarea.db.findById(session, id);

    if (tarea == null) throw Exception('Tarea no encontrada');
    if (tarea.usuarioId != userId) throw Exception('Sin permiso');

    return Tarea.db.updateRow(session, tarea.copyWith(completada: true));
  }

  Future<Tarea> actualizar(
    Session session,
    int id,
    String titulo, {
    String? descripcion,
  }) async {
    final userId = await session.auth.authenticatedUserId;
    final tarea = await Tarea.db.findById(session, id);

    if (tarea == null) throw Exception('Tarea no encontrada');
    if (tarea.usuarioId != userId) throw Exception('Sin permiso');

    return Tarea.db.updateRow(
      session,
      tarea.copyWith(titulo: titulo, descripcion: descripcion),
    );
  }

  Future<void> eliminar(Session session, int id) async {
    final userId = await session.auth.authenticatedUserId;
    final tarea = await Tarea.db.findById(session, id);

    if (tarea == null) throw Exception('Tarea no encontrada');
    if (tarea.usuarioId != userId) throw Exception('Sin permiso');

    await Tarea.db.deleteRow(session, tarea);
  }

  // Eliminación en masa con condición
  Future<void> eliminarCompletadas(Session session) async {
    final userId = await session.auth.authenticatedUserId;

    await Tarea.db.deleteWhere(
      session,
      where: (t) => t.usuarioId.equals(userId!) & t.completada.equals(true),
    );
  }
}
```

### Registrar el endpoint

```dart
// mi_app_server/lib/server.dart (o bin/main.dart según la versión)
import 'package:mi_app_server/src/endpoints/tarea_endpoint.dart';

// En la configuración del Serverpod
final pod = Serverpod(
  args,
  Protocol(),
  Endpoints()..initializeEndpoints(server),
);
```

En Serverpod 2.x el registro se hace en el archivo `endpoints.dart` generado. Basta con que el archivo del endpoint exista en la carpeta correcta: `serverpod generate` lo detecta y registra automáticamente.

### Llamar al endpoint desde cualquier cliente Dart

```dart
// En mi_app_client o en mi_app_flutter

import 'package:mi_app_client/mi_app_client.dart';
import 'package:serverpod_client/serverpod_client.dart';

// Crear el cliente (una sola vez, p.ej. en main.dart)
final client = Client('http://localhost:8080/')
  ..connectivityMonitor = FlutterConnectivityMonitor(); // Flutter
  // ..connectivityMonitor = null; // Dart puro

// Sin autenticación
final tareasPublicas = await client.tarea.listarPublicas();

// Con autenticación (tras hacer login)
final misTareas = await client.tarea.misTareas();

// Crear
final nueva = await client.tarea.crear('Estudiar Serverpod');

// Completar
final completada = await client.tarea.completar(nueva.id!);

// Eliminar
await client.tarea.eliminar(nueva.id!);
```

El compilador de Dart garantiza que los tipos de los parámetros y del valor de retorno sean correctos: si cambias la firma del endpoint y regeneras, los errores de tipo aparecen en tiempo de compilación, no en tiempo de ejecución.

---

## ORM de Serverpod en detalle

El ORM de Serverpod se accede a través de `ModelClass.db`. Todos los métodos reciben la `Session` como primer argumento.

### Consultas básicas

```dart
// Todos los registros
final todas = await Tarea.db.find(session);

// Con condición
final pendientes = await Tarea.db.find(
  session,
  where: (t) => t.completada.equals(false),
);

// Por id
final tarea = await Tarea.db.findById(session, 42);
// tarea es Tarea? (nullable si no existe)

// Primer resultado que cumple la condición
final primera = await Tarea.db.findSingleRow(
  session,
  where: (t) => t.titulo.equals('Estudiar Serverpod'),
);

// Contar registros
final total = await Tarea.db.count(
  session,
  where: (t) => t.usuarioId.equals(userId),
);
```

### Filtros compuestos

```dart
// AND lógico con &
final resultados = await Tarea.db.find(
  session,
  where: (t) => t.titulo.like('%dart%') & t.completada.equals(false),
);

// OR lógico con |
final urgentes = await Tarea.db.find(
  session,
  where: (t) => t.titulo.like('%urgente%') | t.titulo.like('%ASAP%'),
);

// NOT lógico
final sinCompletar = await Tarea.db.find(
  session,
  where: (t) => t.completada.notEquals(true),
);

// Comparaciones numéricas
final recientes = await Tarea.db.find(
  session,
  where: (t) => t.creadaEn.greaterThan(
    DateTime.now().subtract(const Duration(days: 7)),
  ),
);

// Null checks
final sinDescripcion = await Tarea.db.find(
  session,
  where: (t) => t.descripcion.isNull,
);

// IN lista de valores
final seleccionadas = await Tarea.db.find(
  session,
  where: (t) => t.id.inSet({1, 5, 10}),
);
```

### Ordenación y paginación

```dart
// Ordenar por un campo ascendente
final porFecha = await Tarea.db.find(
  session,
  orderBy: (t) => t.creadaEn,
);

// Ordenar descendente
final masRecientes = await Tarea.db.find(
  session,
  orderBy: (t) => t.creadaEn,
  orderDescending: true,
);

// Ordenar por múltiples columnas
final ordenadas = await Tarea.db.find(
  session,
  orderByList: (t) => [
    Order(column: t.completada, orderDescending: false),
    Order(column: t.creadaEn, orderDescending: true),
  ],
);

// Paginación
final pagina2 = await Tarea.db.find(
  session,
  where: (t) => t.usuarioId.equals(userId),
  orderBy: (t) => t.creadaEn,
  orderDescending: true,
  limit: 20,
  offset: 20, // segunda página de 20 elementos
);
```

### Inserción, actualización y eliminación

```dart
// Insertar un registro y obtener el objeto con id asignado
final nueva = await Tarea.db.insertRow(session, Tarea(
  titulo: 'Aprender Serverpod',
  completada: false,
  creadaEn: DateTime.now().toUtc(),
  usuarioId: userId,
));
print(nueva.id); // id asignado por la base de datos

// Insertar múltiples registros en una sola operación
final lote = await Tarea.db.insert(session, [
  Tarea(titulo: 'Tarea A', completada: false, creadaEn: DateTime.now().toUtc(), usuarioId: userId),
  Tarea(titulo: 'Tarea B', completada: false, creadaEn: DateTime.now().toUtc(), usuarioId: userId),
]);

// Actualizar un registro (requiere el objeto completo)
final tarea = await Tarea.db.findById(session, id);
if (tarea != null) {
  await Tarea.db.updateRow(session, tarea.copyWith(completada: true));
}

// Actualizar columnas específicas sin cargar el objeto completo
await Tarea.db.update(
  session,
  where: (t) => t.usuarioId.equals(userId),
  set: (t) => t.completada.equals(true),
);

// Eliminar por objeto
await Tarea.db.deleteRow(session, tarea);

// Eliminar por condición
final eliminadas = await Tarea.db.deleteWhere(
  session,
  where: (t) => t.completada.equals(true) & t.usuarioId.equals(userId),
);
print('Eliminadas: $eliminadas');
```

### Transacciones

```dart
Future<void> transferirTareas(
  Session session,
  int desdeUserId,
  int hastaUserId,
) async {
  await session.db.transaction((tx) async {
    // Dentro del bloque, usar tx en lugar de session para todas las operaciones
    final tareas = await Tarea.db.find(
      tx,
      where: (t) => t.usuarioId.equals(desdeUserId),
    );

    for (final tarea in tareas) {
      await Tarea.db.updateRow(tx, tarea.copyWith(usuarioId: hastaUserId));
    }

    // Si se lanza una excepción aquí, toda la transacción hace rollback
  });
}
```

### Relaciones e include

```dart
// Cargar tareas con sus comentarios incluidos
final tareasConComentarios = await Tarea.db.find(
  session,
  include: TareaInclude(
    comentarios: CommentarioInclude(),
  ),
);

// Cargar con relación profunda (tarea -> usuario -> info)
final tareasConUsuario = await Tarea.db.find(
  session,
  include: TareaInclude(
    usuario: UserInfoInclude(),
  ),
);

// Acceder a los datos relacionados
for (final tarea in tareasConUsuario) {
  print('${tarea.titulo} — creada por ${tarea.usuario?.userIdentifier}');
}
```

---

## Autenticación integrada

Serverpod ofrece el paquete `serverpod_auth_server` para el servidor y `serverpod_auth_email_flutter` para el cliente Flutter. Soporta email/contraseña, Google Sign-In, Apple Sign-In y GitHub OAuth de forma nativa.

### Configuración en pubspec.yaml

```yaml
# mi_app_server/pubspec.yaml
dependencies:
  serverpod: ^2.0.0
  serverpod_auth_server: ^2.0.0
```

```yaml
# mi_app_flutter/pubspec.yaml
dependencies:
  serverpod_auth_client: ^2.0.0
  serverpod_auth_email_flutter: ^2.0.0
```

### Registro de módulos de autenticación

```dart
// mi_app_server/lib/server.dart
import 'package:serverpod_auth_server/module.dart' as auth;

void run(List<String> args) async {
  final pod = Serverpod(
    args,
    Protocol(),
    Endpoints(),
  );

  // Registrar el módulo de autenticación
  await pod.start();
}
```

El módulo de auth registra automáticamente sus propios endpoints (`/serverpod_auth/...`) para login, registro, recuperación de contraseña, etc.

### Proteger endpoints con autenticación

```dart
class TareaEndpoint extends Endpoint {
  // Todo el endpoint requiere login
  @override
  bool get requireLogin => true;

  // Obtener el id del usuario autenticado
  Future<List<Tarea>> misTareas(Session session) async {
    // authenticatedUserId devuelve int? (null si no está autenticado)
    final userId = await session.auth.authenticatedUserId;
    return Tarea.db.find(session, where: (t) => t.usuarioId.equals(userId!));
  }

  // Verificar permisos adicionales (scopes)
  Future<bool> accionAdmin(Session session) async {
    final isAuth = await session.auth.authenticated;
    if (!isAuth) return false;

    // Verificar scope personalizado
    return session.auth.hasScope('admin');
  }
}
```

### Mezclar endpoints públicos y privados

```dart
class ProductoEndpoint extends Endpoint {
  // requireLogin a nivel de endpoint afecta a TODOS los métodos
  // Para control granular, verificar manualmente:

  // Público: no requiere autenticación
  Future<List<Producto>> listar(Session session) async {
    return Producto.db.find(session);
  }

  // Privado: verifica manualmente
  Future<Producto> crear(Session session, String nombre) async {
    final userId = await session.auth.authenticatedUserId;
    if (userId == null) throw Exception('Autenticación requerida');

    return Producto.db.insertRow(session, Producto(
      nombre: nombre,
      creadoPor: userId,
    ));
  }
}
```

### Login desde Flutter (email/contraseña)

```dart
// mi_app_flutter/lib/main.dart
import 'package:serverpod_auth_email_flutter/serverpod_auth_email_flutter.dart';

// Registrar usuario
final response = await EmailAuth.createAccount(
  client.modules.auth,
  'usuario@ejemplo.com',
  'contraseña123',
  'Nombre Usuario',
);

// Iniciar sesión
final session = await EmailAuth.signIn(
  client.modules.auth,
  'usuario@ejemplo.com',
  'contraseña123',
);

// Tras el login, el cliente guarda el token automáticamente
// Las siguientes llamadas a endpoints con requireLogin = true funcionan sin configuración adicional
final misTareas = await client.tarea.misTareas();
```

### Claves de API personalizadas

```dart
// Crear una clave de API para acceso externo
Future<String> generarApiKey(Session session) async {
  final userId = await session.auth.authenticatedUserId;
  if (userId == null) throw Exception('No autenticado');

  // AuthKey es el modelo de auth de Serverpod
  final key = await session.auth.createAuthKey(userId, []);
  return key.key;
}
```

---

## Streaming en tiempo real

Serverpod soporta endpoints de streaming bidireccional mediante WebSockets internos. El servidor puede enviar mensajes al cliente y el cliente puede enviar mensajes al servidor a través de la misma conexión.

### Endpoint de streaming

```dart
// mi_app_server/lib/src/endpoints/tarea_stream_endpoint.dart
import 'package:serverpod/serverpod.dart';
import 'package:mi_app_server/src/generated/protocol.dart';

class TareaStreamEndpoint extends Endpoint {
  @override
  bool get requireLogin => true;

  // El cliente abre esta conexión y recibe actualizaciones en tiempo real
  Future<void> suscribir(Session session) async {
    final userId = await session.auth.authenticatedUserId;

    // Canal específico por usuario
    final canal = 'tareas-$userId';

    // Registrar al cliente en el canal de mensajes
    await session.messages.addListener(canal, (message) async {
      // Reenviar el mensaje al cliente conectado
      await sendStreamMessage(session, message);
    });

    // Mantener la conexión abierta hasta que el cliente desconecte
    while (session.isOpen) {
      await Future.delayed(const Duration(seconds: 1));
    }

    // Limpiar la suscripción al cerrar
    session.messages.removeListener(canal);
  }

  // Actualizar una tarea y notificar a todos los suscritos
  Future<void> actualizarYNotificar(Session session, Tarea tarea) async {
    final userId = await session.auth.authenticatedUserId;

    // Actualizar en base de datos
    final actualizada = await Tarea.db.updateRow(session, tarea);

    // Publicar en el canal del usuario (notifica a todos sus clientes conectados)
    await session.messages.postMessage('tareas-$userId', actualizada);
  }

  // Notificar desde cualquier endpoint (no solo streaming)
  static Future<void> notificarNuevaTarea(Session session, Tarea tarea) async {
    await session.messages.postMessage('tareas-${tarea.usuarioId}', tarea);
  }
}
```

### Abrir el stream desde el cliente Dart/Flutter

```dart
// Flutter o Dart cliente
import 'package:mi_app_client/mi_app_client.dart';

// Suscribirse al stream de tareas
final stream = client.tareaStream.suscribir();

// Escuchar actualizaciones
stream.listen((tarea) {
  print('Tarea actualizada: ${tarea.titulo}');
  // Actualizar la UI en Flutter: setState, Provider, Riverpod, etc.
});

// StreamBuilder en Flutter
StreamBuilder<Tarea>(
  stream: client.tareaStream.suscribir(),
  builder: (context, snapshot) {
    if (snapshot.hasData) {
      return Text(snapshot.data!.titulo);
    }
    return const CircularProgressIndicator();
  },
)
```

### Mensajes globales entre sesiones (pub/sub)

```dart
// Publicar desde cualquier endpoint (no solo el streaming)
// Útil para notificar eventos del sistema a todos los suscriptores
await session.messages.postMessage('canal-global', miObjeto);

// Los canales son strings arbitrarios — convención sugerida:
// 'entidad-userId'    para mensajes privados por usuario
// 'entidad-roomId'    para salas de chat o colecciones compartidas
// 'sistema-evento'    para broadcasts globales
```

---

## Caché

Serverpod incluye dos niveles de caché: local (en memoria, solo el nodo actual) y distribuido (Redis, compartido entre todos los nodos). Ambos se acceden a través de `session.caches`.

### Caché local (en memoria)

```dart
Future<ResumenTareas> resumenCacheado(Session session) async {
  final userId = await session.auth.authenticatedUserId;
  final cacheKey = 'resumen-$userId';

  // Intentar obtener del caché
  final cached = await session.caches.local.get<ResumenTareas>(cacheKey);
  if (cached != null) {
    return cached; // Respuesta en microsegundos
  }

  // Calcular (operación costosa)
  final total = await Tarea.db.count(
    session,
    where: (t) => t.usuarioId.equals(userId!),
  );
  final completadas = await Tarea.db.count(
    session,
    where: (t) => t.usuarioId.equals(userId!) & t.completada.equals(true),
  );

  final resumen = ResumenTareas(
    total: total,
    completadas: completadas,
    pendientes: total - completadas,
  );

  // Guardar en caché con tiempo de vida de 5 minutos
  await session.caches.local.put(
    cacheKey,
    resumen,
    lifetime: const Duration(minutes: 5),
  );

  return resumen;
}

// Invalidar el caché cuando cambian los datos
Future<Tarea> completar(Session session, int id) async {
  final userId = await session.auth.authenticatedUserId;
  final tarea = await Tarea.db.findById(session, id);
  if (tarea == null) throw Exception('No encontrada');

  final actualizada = await Tarea.db.updateRow(session, tarea.copyWith(completada: true));

  // Invalidar el resumen cacheado
  await session.caches.local.invalidate('resumen-$userId');

  return actualizada;
}
```

### Caché distribuido (Redis)

```dart
// El caché distribuido es idéntico en API pero persiste entre reinicios
// del servidor y se comparte entre múltiples instancias del servidor

await session.caches.distributed.put(
  'configuracion-global',
  miConfiguracion,
  lifetime: const Duration(hours: 1),
);

final config = await session.caches.distributed.get<Configuracion>('configuracion-global');

// Invalidar
await session.caches.distributed.invalidate('configuracion-global');
```

### Cuándo usar cada nivel

| | Caché local | Caché distribuido |
|---|---|---|
| Velocidad | Muy rápido (RAM) | Rápido (Redis en red local) |
| Compartido entre nodos | No | Sí |
| Persiste ante reinicio | No | Sí |
| Uso recomendado | Datos calculados frecuentemente en este nodo | Datos compartidos entre todas las instancias |

---

## Testing de endpoints

Serverpod 2.x incluye el paquete `serverpod_test` que permite testear endpoints sin levantar un servidor real. Usa una base de datos en memoria por defecto, o puede conectarse a PostgreSQL si se configura así.

### Configuración

```yaml
# mi_app_server/pubspec.yaml (dev_dependencies)
dev_dependencies:
  serverpod_test: ^2.0.0
  test: ^1.24.0
```

### Test básico de endpoint

```dart
// mi_app_server/test/endpoints/tarea_endpoint_test.dart
import 'package:serverpod_test/serverpod_test.dart';
import 'package:mi_app_server/src/endpoints/tarea_endpoint.dart';
import 'package:mi_app_server/src/generated/protocol.dart';
import 'package:test/test.dart';

// withServerpod configura el entorno de test automáticamente
void main() {
  withServerpod('TareaEndpoint', (sessionBuilder, endpoints) {
    late TareaEndpoint endpoint;

    setUp(() {
      endpoint = TareaEndpoint();
    });

    group('listarPublicas', () {
      test('devuelve lista vacía cuando no hay tareas', () async {
        final session = sessionBuilder.build();
        final tareas = await endpoint.listarPublicas(session);
        expect(tareas, isEmpty);
      });

      test('devuelve solo tareas no completadas', () async {
        final session = sessionBuilder.build();

        // Insertar datos de prueba directamente con el ORM
        await Tarea.db.insertRow(session, Tarea(
          titulo: 'Pendiente',
          completada: false,
          creadaEn: DateTime.now().toUtc(),
          usuarioId: 1,
        ));
        await Tarea.db.insertRow(session, Tarea(
          titulo: 'Hecha',
          completada: true,
          creadaEn: DateTime.now().toUtc(),
          usuarioId: 1,
        ));

        final tareas = await endpoint.listarPublicas(session);

        expect(tareas.length, 1);
        expect(tareas.first.titulo, 'Pendiente');
      });
    });

    group('crear (requiere autenticación)', () {
      test('crea una tarea para el usuario autenticado', () async {
        // Simular usuario autenticado con id 42
        final session = sessionBuilder.build(
          authentication: AuthenticationOverride.authenticationInfo(
            42, // userId
            {},  // scopes
          ),
        );

        final tarea = await endpoint.crear(session, 'Mi tarea de prueba');

        expect(tarea.id, isNotNull);
        expect(tarea.titulo, 'Mi tarea de prueba');
        expect(tarea.completada, false);
        expect(tarea.usuarioId, 42);
      });
    });

    group('completar', () {
      test('marca la tarea como completada', () async {
        final session = sessionBuilder.build(
          authentication: AuthenticationOverride.authenticationInfo(1, {}),
        );

        final tarea = await Tarea.db.insertRow(session, Tarea(
          titulo: 'Por completar',
          completada: false,
          creadaEn: DateTime.now().toUtc(),
          usuarioId: 1,
        ));

        final completada = await endpoint.completar(session, tarea.id!);

        expect(completada.completada, true);
      });

      test('lanza excepción si la tarea no existe', () async {
        final session = sessionBuilder.build(
          authentication: AuthenticationOverride.authenticationInfo(1, {}),
        );

        expect(
          () => endpoint.completar(session, 99999),
          throwsException,
        );
      });
    });

    group('eliminarCompletadas', () {
      test('elimina solo las tareas completadas del usuario', () async {
        final session = sessionBuilder.build(
          authentication: AuthenticationOverride.authenticationInfo(1, {}),
        );

        await Tarea.db.insert(session, [
          Tarea(titulo: 'A', completada: true, creadaEn: DateTime.now().toUtc(), usuarioId: 1),
          Tarea(titulo: 'B', completada: false, creadaEn: DateTime.now().toUtc(), usuarioId: 1),
          Tarea(titulo: 'C', completada: true, creadaEn: DateTime.now().toUtc(), usuarioId: 1),
        ]);

        await endpoint.eliminarCompletadas(session);

        final restantes = await Tarea.db.find(session, where: (t) => t.usuarioId.equals(1));
        expect(restantes.length, 1);
        expect(restantes.first.titulo, 'B');
      });
    });
  });
}
```

### Ejecutar los tests

```bash
cd mi_app_server
dart test test/endpoints/tarea_endpoint_test.dart

# Todos los tests
dart test

# Con coverage
dart test --coverage=coverage
```

---

## Despliegue

### Docker Compose incluido en la plantilla

Serverpod genera un `docker-compose.yaml` completo para producción:

```yaml
# mi_app_server/docker-compose.yaml (generado por serverpod create)
version: '3'

services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    ports:
      - '5432:5432'

  redis:
    image: redis:7
    ports:
      - '6379:6379'

  serverpod:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - '8080:8080'
      - '8081:8081'
    environment:
      SERVERPOD_DATABASE_HOST: postgres
      SERVERPOD_DATABASE_PORT: 5432
      SERVERPOD_DATABASE_NAME: ${POSTGRES_DB}
      SERVERPOD_DATABASE_USER: ${POSTGRES_USER}
      SERVERPOD_DATABASE_PASSWORD: ${POSTGRES_PASSWORD}
      SERVERPOD_REDIS_HOST: redis
      SERVERPOD_REDIS_PORT: 6379
    depends_on:
      - postgres
      - redis

volumes:
  postgres-data:
```

### Dockerfile incluido en la plantilla

```dockerfile
# mi_app_server/Dockerfile (generado por serverpod create)
FROM dart:stable AS build

WORKDIR /app

# Copiar los tres paquetes (cliente y compartido son dependencias del servidor)
COPY mi_app_server/pubspec.yaml mi_app_server/pubspec.lock ./mi_app_server/
COPY mi_app_client/pubspec.yaml mi_app_client/pubspec.lock ./mi_app_client/

RUN cd mi_app_server && dart pub get

COPY mi_app_server ./mi_app_server
COPY mi_app_client ./mi_app_client

RUN cd mi_app_server && dart compile exe bin/main.dart -o /app/server

FROM debian:bookworm-slim

COPY --from=build /app/server /app/server
COPY --from=build /runtime/ /

CMD ["/app/server"]
```

### Proceso de despliegue

```bash
# 1. Generar código y verificar que no hay cambios pendientes
serverpod generate

# 2. Crear las variables de entorno
cp config/password.yaml.example config/passwords.yaml
# Editar config/passwords.yaml con las credenciales de producción

# 3. Levantar todos los servicios
docker compose up --build --detach

# 4. Aplicar migraciones (primera vez o tras añadir modelos)
docker compose exec serverpod /app/server --apply-migrations

# 5. Verificar estado
docker compose ps
docker compose logs serverpod
```

### Variables de entorno principales

```bash
# .env o sistema de secretos del proveedor cloud
SERVERPOD_DATABASE_HOST=db.example.com
SERVERPOD_DATABASE_PORT=5432
SERVERPOD_DATABASE_NAME=mi_app_prod
SERVERPOD_DATABASE_USER=mi_app_user
SERVERPOD_DATABASE_PASSWORD=secreto_seguro

SERVERPOD_REDIS_HOST=redis.example.com
SERVERPOD_REDIS_PORT=6379

# Secreto para firmar tokens de autenticación
SERVERPOD_AUTH_PUBLIC_KEY=...
SERVERPOD_AUTH_PRIVATE_KEY=...
```

### Migraciones en producción

Cada vez que corres `serverpod generate` y hay cambios en los modelos YAML, se genera una nueva carpeta de migración. En producción aplícalas con:

```bash
# Aplicar solo las migraciones nuevas
dart bin/main.dart --apply-migrations

# Verificar qué migraciones se han aplicado
dart bin/main.dart --list-migrations
```

---

## Comparativa final: Shelf vs Dart Frog vs Serverpod

| Aspecto | Shelf | Dart Frog | Serverpod |
|---|---|---|---|
| **Routing** | Manual (`shelf_router`) | Sistema de archivos automático | Automático por clases Endpoint |
| **Base de datos** | Driver manual (postgres, etc.) | Driver manual | ORM integrado (PostgreSQL) |
| **Migraciones** | Manual o herramienta externa | Manual | Generadas automáticamente |
| **Autenticación** | Manual (JWT + bcrypt) | Manual | Paquete oficial con email, OAuth |
| **Tiempo real** | Manual (WebSockets de shelf) | Manual | Stream endpoints integrados |
| **Generación de código** | No | No | Modelos, cliente, migraciones |
| **Cliente tipado** | No (JSON manual) | No (JSON manual) | Sí (Dart + Flutter) |
| **Caché** | Manual | Manual | Local (RAM) + Redis integrado |
| **Testing** | `shelf_test`, mocks manuales | `dart_frog_test` | `serverpod_test` con BD en memoria |
| **Despliegue** | Docker simple | Docker simple | Docker Compose con PostgreSQL + Redis |
| **Infraestructura mínima** | Solo Dart | Solo Dart | PostgreSQL + Redis obligatorios |
| **Complejidad proyecto** | Un paquete | Un paquete | Tres paquetes coordinados |
| **Curva de aprendizaje** | Baja | Baja-Media | Media-Alta |
| **Clientes no-Dart** | Sí (HTTP estándar) | Sí (HTTP estándar) | Limitado (protocolo propietario) |
| **Mejor caso de uso** | APIs ligeras, microservicios, máximo control | APIs REST con estructura clara y hot reload | Apps full-stack Dart+Flutter con auth, ORM y tiempo real |

### Regla práctica de elección

```
¿Necesitas solo una API HTTP estándar?
  └── ¿Sin convenciones impuestas?  →  Shelf
  └── ¿Con hot reload y estructura?  →  Dart Frog

¿Tienes una app Flutter y quieres código compartido cliente-servidor?
  └── ¿Con auth, ORM y tiempo real ya resueltos?  →  Serverpod
  └── ¿Prefieres controlar cada pieza?  →  Dart Frog + paquetes propios
```

---

## Buenas prácticas

### Organización de endpoints

```dart
// Mal: un endpoint gigante con toda la lógica
class AppEndpoint extends Endpoint {
  Future<Tarea> crearTarea(...) async { /* 50 líneas */ }
  Future<Usuario> crearUsuario(...) async { /* 50 líneas */ }
  Future<Proyecto> crearProyecto(...) async { /* 50 líneas */ }
}

// Bien: un endpoint por entidad
class TareaEndpoint extends Endpoint { ... }
class UsuarioEndpoint extends Endpoint { ... }
class ProyectoEndpoint extends Endpoint { ... }
```

### Extraer lógica de negocio a servicios

```dart
// En el endpoint: solo orquestación
class TareaEndpoint extends Endpoint {
  @override
  bool get requireLogin => true;

  Future<Tarea> crear(Session session, String titulo) async {
    final userId = await session.auth.authenticatedUserId;
    return TareaService.crear(session, titulo, userId!);
  }
}

// En el servicio: lógica reutilizable y testeable
class TareaService {
  static Future<Tarea> crear(Session session, String titulo, int userId) async {
    if (titulo.trim().isEmpty) throw Exception('El título no puede estar vacío');

    final tarea = Tarea(
      titulo: titulo.trim(),
      completada: false,
      creadaEn: DateTime.now().toUtc(),
      usuarioId: userId,
    );

    final creada = await Tarea.db.insertRow(session, tarea);

    // Notificar en tiempo real
    await session.messages.postMessage('tareas-$userId', creada);

    return creada;
  }
}
```

### Logging

```dart
// Usar el logger integrado de la sesión
Future<Tarea> crear(Session session, String titulo) async {
  session.log('Creando tarea: $titulo', level: LogLevel.debug);

  try {
    final tarea = await TareaService.crear(session, titulo, userId!);
    session.log('Tarea creada con id ${tarea.id}', level: LogLevel.info);
    return tarea;
  } catch (e) {
    session.log('Error creando tarea: $e', level: LogLevel.error);
    rethrow;
  }
}
```

### Invalidar caché consistentemente

```dart
// Patrón: invalidar caché siempre que los datos cambien
// Centralizar la invalidación en el servicio, no en el endpoint

class TareaService {
  static const _cachePrefix = 'resumen-tareas';

  static Future<void> _invalidarCache(Session session, int userId) async {
    await session.caches.local.invalidate('$_cachePrefix-$userId');
    await session.caches.distributed.invalidate('$_cachePrefix-$userId');
  }

  static Future<Tarea> crear(Session session, String titulo, int userId) async {
    final tarea = await Tarea.db.insertRow(session, /* ... */);
    await _invalidarCache(session, userId);
    return tarea;
  }

  static Future<void> completar(Session session, int id, int userId) async {
    // ...
    await _invalidarCache(session, userId);
  }
}
```

### Nunca editar archivos en `generated/`

```bash
# Agregar a .gitignore si el equipo regenera en CI:
# mi_app_server/generated/
# mi_app_client/lib/src/

# O bien commitear el código generado (recomendado por Serverpod)
# y ejecutar serverpod generate en CI para verificar que el código generado
# está sincronizado con los modelos YAML
```

---

## Errores comunes

### Error: método del endpoint no aparece en el cliente

```yaml
# Causa: el modelo YAML tiene un error de sintaxis o el campo usa un tipo no soportado
# Solución: verificar la salida de serverpod generate

# Incorrecto (tipo no soportado directamente)
fields:
  metadata: Map  # sin parametrizar

# Correcto
fields:
  metadata: Map<String, dynamic>
```

### Error: `Session` no tiene acceso a la base de datos en tests

```dart
// Causa: usar session.db directamente en lugar del método del ORM en tests
// Incorrecto en tests
await session.db.query('SELECT * FROM tareas');

// Correcto: usar siempre el ORM tipado, que funciona en tests y en producción
final tareas = await Tarea.db.find(session);
```

### Error: migraciones no aplicadas tras añadir un modelo

```bash
# Síntoma: "relation 'tareas' does not exist"
# Causa: olvidaste aplicar las migraciones después de serverpod generate

# Solución
serverpod generate  # genera la migración
dart bin/main.dart --apply-migrations  # aplica la migración
```

### Error: el cliente no se conecta al servidor local

```dart
// Causa: usar 'localhost' en Android emulator (apunta al propio dispositivo)
// Incorrecto en emulador Android
final client = Client('http://localhost:8080/');

// Correcto para Android emulator
final client = Client('http://10.0.2.2:8080/');

// Correcto para iOS simulator y escritorio
final client = Client('http://localhost:8080/');
```

### Error: `serverpod generate` no detecta cambios en el modelo

```bash
# Causa: el archivo YAML no está en la ruta correcta
# Debe estar en: mi_app_server/lib/src/models/*.yaml

# Verificar estructura
find . -name "*.yaml" -path "*/models/*"

# Si está en otro lugar, moverlo a la ruta correcta
mv lib/models/tarea.yaml lib/src/models/tarea.yaml
serverpod generate
```

### Error: la autenticación falla silenciosamente

```dart
// Causa: requireLogin = true pero el cliente no envía el token
// El endpoint lanza SerializableException automáticamente, pero el cliente
// debe manejar la excepción

try {
  final tareas = await client.tarea.misTareas();
} on ServerpodClientException catch (e) {
  if (e.statusCode == 401) {
    // Redirigir al login
    Navigator.pushNamed(context, '/login');
  }
}
```

### Error: tipos DateTime con zona horaria incorrecta

```dart
// Serverpod almacena DateTime en UTC en PostgreSQL
// Siempre usar .toUtc() al crear objetos con DateTime

// Incorrecto (puede causar inconsistencias)
final tarea = Tarea(
  creadaEn: DateTime.now(),  // hora local
  ...
);

// Correcto
final tarea = Tarea(
  creadaEn: DateTime.now().toUtc(),  // siempre UTC
  ...
);
```

---

## Recursos

- Documentación oficial: https://docs.serverpod.dev
- GitHub: https://github.com/serverpod/serverpod
- Paquetes en pub.dev: `serverpod`, `serverpod_cli`, `serverpod_auth_server`, `serverpod_test`
- Ejemplos oficiales: https://github.com/serverpod/serverpod/tree/main/examples
