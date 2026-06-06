# 6. Uso de ORM o librerías como drift

## 📚 Introducción

Un ORM (Object-Relational Mapping) permite trabajar con bases de datos usando objetos en vez de SQL puro. Drift es un ORM popular para Dart y Flutter.

## 📝 Explicación

- Drift permite definir tablas y consultas como clases y métodos.
- Facilita la migración y el acceso a datos de forma tipada.

## 💻 Ejemplo práctico: definición de tabla y consulta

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

## 🏋️‍♂️ Ejercicios propuestos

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

## ✅ Buenas prácticas

- Usa ORMs para proyectos grandes o con lógica compleja.
- Define migraciones para cambios en la estructura.

## ⚠️ Errores comunes

- No actualizar el esquema tras cambios en las tablas.
- No manejar correctamente los streams en Flutter.
