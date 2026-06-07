# 6. Uso de ORM o librerías como drift

## Introducción

Un ORM (Object-Relational Mapping) permite trabajar con bases de datos usando objetos en vez de SQL puro. Drift es un ORM popular para Dart y Flutter.

## Explicación

- Drift permite definir tablas y consultas como clases y métodos.
- Facilita la migración y el acceso a datos de forma tipada.

## Ejemplo práctico: definición de tabla y consulta

```dart
import 'package:drift/drift.dart';
part 'mi_db.g.dart';

@DataClassName('Usuario')
class Usuarios extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get nombre => text()();
  IntColumn get edad => integer()();
}

@DriftDatabase(tables: [Usuarios])
class MiDb extends _$MiDb {
  MiDb(QueryExecutor e) : super(e);
  @override
  int get schemaVersion => 1;

  Future<List<Usuario>> obtenerUsuarios() => select(usuarios).get();
  Future insertarUsuario(UsuariosCompanion usuario) => into(usuarios).insert(usuario);
}
```

## Ejemplo avanzado: uso en Flutter

```dart
// Consulta reactiva en Flutter
Stream<List<Usuario>> usuariosStream() => select(usuarios).watch();
```

## ‍ Ejercicios propuestos

1. Define una tabla de productos con id, nombre y precio usando drift.
2. Inserta y consulta productos usando métodos del ORM.

### Soluciones

```dart
// Ejercicio 1
class Productos extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get nombre => text()();
  RealColumn get precio => real()();
}

// Ejercicio 2
Future insertarProducto(ProductosCompanion p) => into(productos).insert(p);
Future<List<Producto>> obtenerProductos() => select(productos).get();
```

## Migraciones de esquema

Cuando cambias la estructura de la base de datos, debes incrementar `schemaVersion` y definir la migración:

```dart
@DriftDatabase(tables: [Usuarios, Productos])
class MiDb extends _$MiDb {
  MiDb(QueryExecutor e) : super(e);

  @override
  int get schemaVersion => 2; // incrementar al cambiar tablas

  @override
  MigrationStrategy get migration => MigrationStrategy(
    onUpgrade: (migrator, from, to) async {
      if (from < 2) {
        await migrator.addColumn(usuarios, usuarios.email);
      }
    },
  );
}
```

## Consultas con filtros y orden

```dart
// Consulta con filtro y orden
Future<List<Usuario>> usuariosMayores(int edad) {
  return (select(usuarios)
        ..where((u) => u.edad.isBiggerThanValue(edad))
        ..orderBy([(u) => OrderingTerm.asc(u.nombre)]))
      .get();
}
```

## Configuración moderna de la base de datos (Drift 2.x)

```dart
import 'package:drift/drift.dart';
import 'package:drift/native.dart';
import 'dart:io';
import 'package:path_provider/path_provider.dart';
import 'package:path/path.dart' as p;

QueryExecutor _abrirConexion() {
  return LazyDatabase(() async {
    final dir = await getApplicationDocumentsDirectory();
    final archivo = File(p.join(dir.path, 'mi_app.sqlite'));
    return NativeDatabase(archivo);
  });
}
```

## Buenas prácticas

- Usa ORMs para proyectos con múltiples tablas o lógica compleja.
- Define siempre `MigrationStrategy` cuando cambies el esquema; nunca bajar `schemaVersion`.
- Usa `watch()` en lugar de `get()` cuando necesites reactividad en Flutter.
- Genera código (`build_runner build`) antes de compilar después de cambiar tablas.

## Errores comunes

- No actualizar `schemaVersion` tras cambios en las tablas (corrupción silenciosa de datos).
- Olvidar ejecutar `dart run build_runner build` después de cambiar las definiciones de tabla.
- No manejar correctamente el `Stream` de `watch()` (cancelar la suscripción al dispose).
