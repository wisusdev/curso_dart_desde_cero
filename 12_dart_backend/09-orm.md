# 12. ORM en Dart para el backend

## Introducción

Los ORMs (Object-Relational Mapping) eliminan el SQL manual para las operaciones CRUD habituales, aportando queries tipados en tiempo de compilación, migraciones versionadas y relaciones entre entidades. En Dart existen dos opciones maduras para servidor con PostgreSQL: **Drift** (con el adaptador `drift_postgres`) y **Stormberry**. Ambas usan generación de código con `build_runner`.

> El módulo 07 cubre Drift con SQLite para Flutter. Esta lección se centra en el uso de Drift y Stormberry con **PostgreSQL en el servidor**.

## Cuándo usar ORM vs SQL puro

| Criterio | ORM (Drift/Stormberry) | SQL puro (`package:postgres`) |
| --- | --- | --- |
| CRUD estándar | Más productivo | Más verboso |
| Queries complejos (JOINs, CTEs, window functions) | Limitado o verboso | Control total |
| Migraciones | Gestionadas automáticamente | Runner manual |
| Type safety | Verificado en compilación | Sólo en runtime |
| Curva de aprendizaje | Media (codegen) | Baja |
| Rendimiento | Similar (genera SQL equivalente) | Idéntico |

**Regla práctica:** usa ORM para el 80 % de operaciones CRUD; cae a SQL puro para consultas analíticas complejas.

---

## Drift con PostgreSQL

### Instalación

```yaml
dependencies:
  drift: ^2.20.0
  drift_postgres: ^2.0.0
  postgres: ^3.5.4

dev_dependencies:
  drift_dev: ^2.20.0
  build_runner: ^2.4.0
```

### Definición de tablas

```dart
// lib/db/tablas.dart
import 'package:drift/drift.dart';

class Usuarios extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get email => text().unique()();
  TextColumn get passwordHash => text().named('password_hash')();
  TextColumn get rol =>
      text().withDefault(const Constant('usuario'))();
  DateTimeColumn get creadoEn =>
      dateTime().withDefault(currentDateAndTime).named('creado_en')();

  @override
  Set<Column> get uniqueColumns => {email};
}

class Tareas extends Table {
  IntColumn get id => integer().autoIncrement()();
  IntColumn get usuarioId =>
      integer().named('usuario_id').references(Usuarios, #id)();
  TextColumn get titulo => text().withLength(min: 1, max: 500)();
  TextColumn get descripcion => text().nullable()();
  BoolColumn get completada =>
      boolean().withDefault(const Constant(false))();
  DateTimeColumn get creadoEn =>
      dateTime().withDefault(currentDateAndTime).named('creado_en')();
  DateTimeColumn get actualizadoEn =>
      dateTime().withDefault(currentDateAndTime).named('actualizado_en')();
}
```

### Clase de base de datos

```dart
// lib/db/base_de_datos.dart
import 'package:drift/drift.dart';
import 'package:drift_postgres/drift_postgres.dart';
import 'package:postgres/postgres.dart' as pg;
import 'dart:io';
import 'tablas.dart';

part 'base_de_datos.g.dart';

@DriftDatabase(tables: [Usuarios, Tareas])
class BaseDeDatos extends _$BaseDeDatos {
  BaseDeDatos(super.e);

  @override
  int get schemaVersion => 1;

  // Sin onUpgrade en v1; ver sección de migraciones
}

// Factory para producción
BaseDeDatos crearBD() {
  final pool = pg.Pool.withEndpoints(
    [
      pg.Endpoint(
        host: Platform.environment['DB_HOST'] ?? 'localhost',
        database: Platform.environment['DB_NAME'] ?? 'mi_api',
        username: Platform.environment['DB_USER'] ?? 'dart',
        password: Platform.environment['DB_PASSWORD'] ?? 'dart',
      ),
    ],
    settings: const pg.PoolSettings(maxConnectionCount: 10),
  );
  return BaseDeDatos(PgDatabase(pool));
}
```

### Generar el código

```bash
dart run build_runner build --delete-conflicting-outputs
# Genera: lib/db/base_de_datos.g.dart
```

### CRUD con Drift

```dart
// lib/repositories/usuario_drift_repository.dart
import 'package:drift/drift.dart';
import '../db/base_de_datos.dart';
import '../db/base_de_datos.dart' show Usuario; // clase generada

class UsuarioDriftRepository {
  UsuarioDriftRepository(this._db);
  final BaseDeDatos _db;

  // Crear
  Future<Usuario> crear(String email, String passwordHash) async {
    final id = await _db.into(_db.usuarios).insert(
          UsuariosCompanion.insert(
            email: email,
            passwordHash: passwordHash,
          ),
        );
    return await (_db.select(_db.usuarios)
          ..where((u) => u.id.equals(id)))
        .getSingle();
  }

  // Leer uno
  Future<Usuario?> porEmail(String email) =>
      (_db.select(_db.usuarios)..where((u) => u.email.equals(email)))
          .getSingleOrNull();

  Future<Usuario?> porId(int id) =>
      (_db.select(_db.usuarios)..where((u) => u.id.equals(id)))
          .getSingleOrNull();

  // Leer todos
  Future<List<Usuario>> listar() => _db.select(_db.usuarios).get();

  // Actualizar
  Future<bool> actualizar(int id, {String? email, String? rol}) async {
    final filas = await (_db.update(_db.usuarios)
          ..where((u) => u.id.equals(id)))
        .write(UsuariosCompanion(
          email: email != null ? Value(email) : const Value.absent(),
          rol: rol != null ? Value(rol) : const Value.absent(),
        ));
    return filas > 0;
  }

  // Eliminar
  Future<bool> eliminar(int id) async {
    final filas = await (_db.delete(_db.usuarios)
          ..where((u) => u.id.equals(id)))
        .go();
    return filas > 0;
  }
}
```

### Queries con filtros y orden

```dart
// lib/repositories/tarea_drift_repository.dart
import 'package:drift/drift.dart';
import '../db/base_de_datos.dart';

class TareaDriftRepository {
  TareaDriftRepository(this._db);
  final BaseDeDatos _db;

  // Filtros, orden y paginación
  Future<List<Tarea>> listar(
    int usuarioId, {
    bool? completada,
    String? busqueda,
    int limite = 20,
    int offset = 0,
  }) {
    final query = _db.select(_db.tareas)
      ..where((t) => t.usuarioId.equals(usuarioId));

    if (completada != null) {
      query.where((t) => t.completada.equals(completada));
    }
    if (busqueda != null && busqueda.isNotEmpty) {
      query.where((t) => t.titulo.contains(busqueda));
    }

    return (query
          ..orderBy([(t) => OrderingTerm.desc(t.creadoEn)])
          ..limit(limite, offset: offset))
        .get();
  }

  // Estadísticas con expresiones
  Future<int> contarPendientes(int usuarioId) async {
    final count = _db.tareas.id.count();
    final query = _db.selectOnly(_db.tareas)
      ..addColumns([count])
      ..where(_db.tareas.usuarioId.equals(usuarioId) &
          _db.tareas.completada.equals(false));
    final resultado = await query.getSingle();
    return resultado.read(count)!;
  }

  // JOIN manual con selectOnly
  Future<List<Map<String, dynamic>>> tareasConUsuario() async {
    final query = _db.select(_db.tareas).join([
      innerJoin(
        _db.usuarios,
        _db.usuarios.id.equalsExp(_db.tareas.usuarioId),
      ),
    ]);

    final filas = await query.get();
    return filas.map((fila) {
      final tarea = fila.readTable(_db.tareas);
      final usuario = fila.readTable(_db.usuarios);
      return {
        'tarea_id': tarea.id,
        'titulo': tarea.titulo,
        'email_usuario': usuario.email,
      };
    }).toList();
  }

  // Transacción
  Future<void> completarTodasDe(int usuarioId) async {
    await _db.transaction(() async {
      await (_db.update(_db.tareas)
            ..where((t) => t.usuarioId.equals(usuarioId)))
          .write(const TareasCompanion(completada: Value(true)));
    });
  }
}
```

### Migraciones con Drift

```dart
@DriftDatabase(tables: [Usuarios, Tareas])
class BaseDeDatos extends _$BaseDeDatos {
  BaseDeDatos(super.e);

  @override
  int get schemaVersion => 3; // incrementa con cada cambio de esquema

  @override
  MigrationStrategy get migration => MigrationStrategy(
        onCreate: (m) async {
          await m.createAll(); // crea todas las tablas en instalaciones nuevas
        },
        onUpgrade: (m, desde, hasta) async {
          // De v1 a v2: agregar columna descripcion a tareas
          if (desde < 2) {
            await m.addColumn(_db.tareas, _db.tareas.descripcion);
          }
          // De v2 a v3: agregar columna actualizado_en
          if (desde < 3) {
            await m.addColumn(_db.tareas, _db.tareas.actualizadoEn);
          }
        },
        beforeOpen: (details) async {
          // Activar integridad referencial en SQLite; no necesario en PG
          if (details.wasCreated) print('Base de datos creada');
        },
      );
}
```

### Integrar con Shelf

```dart
// bin/server.dart (fragmento)
void main() async {
  final db = crearBD();

  // Pasar la BD a los repositorios
  final usuarioRepo = UsuarioDriftRepository(db);
  final tareaRepo = TareaDriftRepository(db);

  // Cerrar conexiones al apagar el servidor
  ProcessSignal.sigterm.watch().listen((_) async {
    await db.close();
    exit(0);
  });

  // ... resto del servidor
}
```

---

## Stormberry: ORM orientado a anotaciones

Stormberry es más simple que Drift: define modelos con anotaciones y genera el repositorio completo. Diseñado exclusivamente para PostgreSQL.

### Instalación

```yaml
dependencies:
  stormberry: ^0.17.0
  postgres: ^3.5.4

dev_dependencies:
  stormberry_builder: ^0.17.0
  build_runner: ^2.4.0
```

### Definición de modelos

```dart
// lib/models/usuario_modelo.dart
import 'package:stormberry/stormberry.dart';

part 'usuario_modelo.schema.dart'; // generado

@Model(
  tableName: 'usuarios',
  views: [#completo, #resumen],
)
abstract class UsuarioModelo {
  @PrimaryKey()
  String get id;            // UUID generado por Stormberry

  @Column(name: 'email')
  String get email;

  @Column(name: 'password_hash', isHidden: true) // no aparece en vistas
  String get passwordHash;

  @Column(name: 'rol')
  String get rol;

  @HasMany(#usuarioId, view: #completo)
  List<TareaModelo> get tareas;
}

@Model(tableName: 'tareas')
abstract class TareaModelo {
  @PrimaryKey()
  int get id;

  String get titulo;
  bool get completada;

  @BelongsTo()
  UsuarioModelo get usuario;  // FK generada automáticamente como usuario_id
}
```

### Generación y conexión

```bash
dart run build_runner build --delete-conflicting-outputs
# Genera: lib/models/usuario_modelo.schema.dart
#         lib/models/tarea_modelo.schema.dart
```

```dart
// lib/db/stormberry_db.dart
import 'package:stormberry/stormberry.dart';
import 'package:postgres/postgres.dart';

Database crearStormberryDB() => Database(
      host: Platform.environment['DB_HOST'] ?? 'localhost',
      port: int.parse(Platform.environment['DB_PORT'] ?? '5432'),
      database: Platform.environment['DB_NAME'] ?? 'mi_api',
      username: Platform.environment['DB_USER'] ?? 'dart',
      password: Platform.environment['DB_PASSWORD'] ?? 'dart',
    );
```

### CRUD con Stormberry

```dart
// Stormberry genera repositorios automáticamente
Future<void> ejemploStormberry(Database db) async {
  // Crear
  final nuevoId = await db.usuarios.insertOne(
    UsuarioModeloInsertRequest(
      email: 'ana@ejemplo.com',
      passwordHash: '<hash>',
      rol: 'usuario',
    ),
  );

  // Leer por ID (vista completa con tareas)
  final usuario = await db.usuarios.queryOne(nuevoId, view: UsuarioModeloViews.completo);
  print(usuario?.tareas.length); // relaciones cargadas automáticamente

  // Leer con filtro
  final admins = await db.usuarios.queryMany(
    UsuarioModeloQueryParams(rol: 'admin'),
  );

  // Actualizar
  await db.usuarios.updateOne(
    UsuarioModeloUpdateRequest(id: nuevoId, rol: 'admin'),
  );

  // Eliminar
  await db.usuarios.deleteOne(nuevoId);
}
```

### Migraciones con Stormberry

```bash
# Genera un archivo SQL con los cambios de esquema
dart run stormberry:migrate --db-name=mi_api

# Aplica la migración
psql -d mi_api -f schema.sql
```

---

## Comparativa: Drift vs Stormberry vs SQL puro

| Característica | Drift + PG | Stormberry | SQL puro |
| --- | --- | --- | --- |
| Type safety de queries | Total (compilación) | Parcial | Runtime |
| Relaciones | JOIN manual con DSL | Automáticas con anotaciones | SQL manual |
| Migraciones | `MigrationStrategy` versionada | CLI + SQL generado | Runner manual |
| Queries complejos | DSL limitado (o `customSelect`) | `customQuery` | Total |
| Compatibilidad | SQLite + PostgreSQL | Solo PostgreSQL | Solo PostgreSQL |
| Popularidad | Alta (Flutter + server) | Media | N/A |
| Codegen necesario | Sí (`build_runner`) | Sí (`build_runner`) | No |

---

## Query SQL personalizado en Drift

Cuando el DSL no es suficiente, Drift permite SQL directo con tipos seguros:

```dart
// SQL personalizado pero con resultado tipado
Future<List<EstadisticaUsuario>> estadisticas() {
  return customSelect('''
    SELECT u.email,
           COUNT(t.id)                              AS total,
           COUNT(t.id) FILTER (WHERE t.completada) AS completadas
    FROM usuarios u
    LEFT JOIN tareas t ON t.usuario_id = u.id
    GROUP BY u.id, u.email
    ORDER BY total DESC
  ''', readsFrom: {usuarios, tareas}).map((fila) {
    return EstadisticaUsuario(
      email: fila.read<String>('email'),
      total: fila.read<int>('total'),
      completadas: fila.read<int>('completadas'),
    );
  }).get();
}

class EstadisticaUsuario {
  final String email;
  final int total;
  final int completadas;
  const EstadisticaUsuario(
      {required this.email, required this.total, required this.completadas});
}
```

---

## Ejercicios propuestos

1. Con Drift, define una tabla `Etiquetas` (id, nombre, color) y una tabla de unión `TareaEtiqueta` (tareaId, etiquetaId). Escribe una query que devuelva todas las tareas de un usuario junto con sus etiquetas.
2. Con Stormberry, define un modelo `Comentario` que pertenezca a una `Tarea` y tenga un autor (`UsuarioModelo`). Genera el código y escribe una query que cargue una tarea con todos sus comentarios y el autor de cada uno.

### Solución ejercicio 1 (Drift)

```dart
class Etiquetas extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get nombre => text().withLength(min: 1, max: 50)();
  TextColumn get color => text().withLength(min: 7, max: 7)(); // '#RRGGBB'
}

class TareaEtiquetas extends Table {
  IntColumn get tareaId => integer().named('tarea_id').references(Tareas, #id)();
  IntColumn get etiquetaId =>
      integer().named('etiqueta_id').references(Etiquetas, #id)();

  @override
  Set<Column> get primaryKey => {tareaId, etiquetaId};
}

// Query con doble JOIN
Future<Map<Tarea, List<Etiqueta>>> tareasConEtiquetas(int usuarioId) async {
  final query = _db.select(_db.tareas).join([
    leftOuterJoin(
      _db.tareaEtiquetas,
      _db.tareaEtiquetas.tareaId.equalsExp(_db.tareas.id),
    ),
    leftOuterJoin(
      _db.etiquetas,
      _db.etiquetas.id.equalsExp(_db.tareaEtiquetas.etiquetaId),
    ),
  ])
    ..where(_db.tareas.usuarioId.equals(usuarioId));

  final resultado = <Tarea, List<Etiqueta>>{};
  for (final fila in await query.get()) {
    final tarea = fila.readTable(_db.tareas);
    final etiqueta = fila.readTableOrNull(_db.etiquetas);
    resultado.putIfAbsent(tarea, () => []);
    if (etiqueta != null) resultado[tarea]!.add(etiqueta);
  }
  return resultado;
}
```

---

## Buenas prácticas

- Genera el código con `--delete-conflicting-outputs` en CI para evitar conflictos de archivos `.g.dart`.
- No commits de archivos `.g.dart` si los generas en CI; sí commitearlos si el equipo no todos tienen el SDK configurado.
- Usa `Value.absent()` en `Companion` para distinguir entre "no actualizar este campo" y "actualizar a null".
- Para queries que el DSL no soporta bien, usa `customSelect` en Drift o `customQuery` en Stormberry: obtienes SQL explícito con el tipo de retorno deseado.
- Incrementa `schemaVersion` en Drift **siempre** antes de cambiar tablas, nunca después; olvidarlo en producción requiere borrar la BD.

## Errores comunes

- Olvidar regenerar código tras cambiar la definición de una tabla: el servidor compila con la versión anterior y los cambios no se aplican.
- Usar Drift con `NativeDatabase` (SQLite) en el servidor en lugar de `PgDatabase`: SQLite no está diseñado para concurrencia con múltiples conexiones.
- Cargar relaciones N+1 con Stormberry en bucles (una query por cada elemento); usa la vista `completo` o un JOIN explícito para evitarlo.
- No cerrar `db.close()` al apagar el servidor: las conexiones quedan abiertas en el servidor de PostgreSQL.
