# 4. Sentencias preparadas

## 📚 Introducción

Las sentencias preparadas permiten ejecutar consultas SQL de forma segura y eficiente, evitando inyecciones y mejorando el rendimiento.

## 📝 Explicación

- Usa parámetros en las consultas en vez de concatenar strings.
- Los paquetes de bases de datos en Dart soportan sentencias preparadas.

## 💻 Ejemplo práctico

```dart
import 'package:postgres/postgres.dart';
void main() async {
  var conn = PostgreSQLConnection('localhost', 5432, 'mi_db',
      username: 'usuario', password: 'clave');
  await conn.open();
  await conn.query('INSERT INTO usuarios (nombre, edad) VALUES (@nombre, @edad)',
      substitutionValues: {'nombre': 'Luis', 'edad': 28});
  await conn.close();
}
```

## Ejemplo avanzado: actualización segura

```dart
await conn.query('UPDATE usuarios SET edad = @edad WHERE nombre = @nombre',
    substitutionValues: {'edad': 29, 'nombre': 'Luis'});
```

## 🏋️‍♂️ Ejercicios propuestos

1. Inserta un usuario usando una sentencia preparada.
2. Actualiza la ciudad de un usuario usando parámetros.

### Soluciones

```dart
// Ejercicio 1
await conn.query('INSERT INTO usuarios (nombre, ciudad) VALUES (@nombre, @ciudad)', substitutionValues: {'nombre': 'Ana', 'ciudad': 'Madrid'});

// Ejercicio 2
await conn.query('UPDATE usuarios SET ciudad = @ciudad WHERE nombre = @nombre', substitutionValues: {'ciudad': 'Barcelona', 'nombre': 'Ana'});
```

## ✅ Buenas prácticas

- Usa siempre sentencias preparadas para datos externos.
- Reutiliza sentencias para mejorar el rendimiento.

## ⚠️ Errores comunes

- Concatenar strings en consultas SQL.
- No cerrar la conexión tras ejecutar sentencias.
