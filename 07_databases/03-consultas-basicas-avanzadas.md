# 3. Consultas básicas y avanzadas

## 📚 Introducción

Realizar consultas es la operación más común en bases de datos. Dart permite ejecutar consultas SQL y procesar los resultados.

## 📝 Explicación

- Usa el método `query` para ejecutar sentencias SQL.
- Los resultados se obtienen como listas o mapas.

## 💻 Ejemplo práctico: consulta básica

```dart
import 'package:postgres/postgres.dart';
void main() async {
  var conn = PostgreSQLConnection('localhost', 5432, 'mi_db',
      username: 'usuario', password: 'clave');
  await conn.open();
  List<List<dynamic>> resultados =
      await conn.query('SELECT * FROM usuarios');
  for (var fila in resultados) {
    print(fila);
  }
  await conn.close();
}
```

## Ejemplo avanzado: consulta con parámetros y procesamiento

```dart
import 'package:postgres/postgres.dart';
void main() async {
  var conn = PostgreSQLConnection('localhost', 5432, 'mi_db',
      username: 'usuario', password: 'clave');
  await conn.open();
  var resultados = await conn.mappedResultsQuery(
    'SELECT * FROM usuarios WHERE edad > @edad',
    substitutionValues: {'edad': 25},
  );
  for (var fila in resultados) {
    print(fila);
  }
  await conn.close();
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Realiza una consulta que devuelva solo los nombres de los usuarios.
2. Realiza una consulta con filtro por ciudad.

### Soluciones

```dart
// Ejercicio 1
await conn.query('SELECT nombre FROM usuarios');

// Ejercicio 2
await conn.query('SELECT * FROM usuarios WHERE ciudad = @ciudad', substitutionValues: {'ciudad': 'Madrid'});
```

## ✅ Buenas prácticas

- Usa parámetros en las consultas para evitar inyecciones SQL.
- Procesa los resultados de forma segura.

## ⚠️ Errores comunes

- No manejar excepciones al consultar.
- Procesar resultados sin validar su estructura.
