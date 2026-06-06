# 2. Conexión a bases de datos con Dart

## 📚 Introducción

Dart puede conectarse a bases de datos como PostgreSQL, MySQL y SQLite usando paquetes externos.

## 📝 Explicación

- Usa el paquete `postgres` para PostgreSQL, `mysql1` para MySQL y `sqlite3` para SQLite.
- La conexión requiere host, puerto, usuario, contraseña y base de datos.

## 💻 Ejemplo práctico: PostgreSQL

```dart
import 'package:postgres/postgres.dart';
void main() async {
  var conexion = PostgreSQLConnection('localhost', 5432, 'mi_db',
      username: 'usuario', password: 'clave');
  await conexion.open();
  print('Conectado a PostgreSQL');
  await conexion.close();
}
```

## Ejemplo avanzado: SQLite

```dart
import 'package:sqlite3/sqlite3.dart';
void main() {
  final db = sqlite3.open('mi_db.sqlite');
  db.dispose();
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Conéctate a una base de datos MySQL usando el paquete `mysql1`.
2. Abre una base de datos SQLite y crea una tabla.

### Soluciones

```dart
// Ejercicio 1
import 'package:mysql1/mysql1.dart';
void main() async {
  var settings = ConnectionSettings(
    host: 'localhost',
    port: 3306,
    user: 'usuario',
    password: 'clave',
    db: 'mi_db',
  );
  var conn = await MySqlConnection.connect(settings);
  await conn.close();
}

// Ejercicio 2
import 'package:sqlite3/sqlite3.dart';
void main() {
  final db = sqlite3.open('test.sqlite');
  db.execute('CREATE TABLE demo (id INTEGER PRIMARY KEY, valor TEXT);');
  db.dispose();
}
```

## ✅ Buenas prácticas

- Cierra siempre la conexión después de usarla.
- Usa variables de entorno para credenciales.

## ⚠️ Errores comunes

- Dejar conexiones abiertas.
- Exponer credenciales en el código fuente.
