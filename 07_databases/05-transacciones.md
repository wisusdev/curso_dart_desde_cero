# 5. Transacciones

## 📚 Introducción

Las transacciones permiten agrupar varias operaciones en una sola unidad de trabajo, garantizando la integridad de los datos.

## 📝 Explicación

- Una transacción puede ser confirmada (commit) o revertida (rollback).
- Se usan para operaciones críticas como transferencias o actualizaciones múltiples.

## 💻 Ejemplo práctico

```dart
import 'package:postgres/postgres.dart';
void main() async {
  var conn = PostgreSQLConnection('localhost', 5432, 'mi_db',
      username: 'usuario', password: 'clave');
  await conn.open();
  await conn.transaction((ctx) async {
    await ctx.query('UPDATE cuentas SET saldo = saldo - 100 WHERE id = 1');
    await ctx.query('UPDATE cuentas SET saldo = saldo + 100 WHERE id = 2');
  });
  await conn.close();
}
```

## Ejemplo avanzado: rollback en caso de error

```dart
await conn.transaction((ctx) async {
  try {
    await ctx.query('UPDATE cuentas SET saldo = saldo - 50 WHERE id = 1');
    throw Exception('Error simulado');
    await ctx.query('UPDATE cuentas SET saldo = saldo + 50 WHERE id = 2');
  } catch (e) {
    print('Rollback: $e');
    rethrow;
  }
});
```

## 🏋️‍♂️ Ejercicios propuestos

1. Realiza dos inserciones en una transacción.
2. Simula un error y haz rollback.

### Soluciones

```dart
// Ejercicio 1
await conn.transaction((ctx) async {
  await ctx.query('INSERT INTO demo (valor) VALUES (1)');
  await ctx.query('INSERT INTO demo (valor) VALUES (2)');
});

// Ejercicio 2
await conn.transaction((ctx) async {
  try {
    await ctx.query('INSERT INTO demo (valor) VALUES (3)');
    throw Exception('Error');
  } catch (e) {
    print('Rollback: $e');
    rethrow;
  }
});
```

## ✅ Buenas prácticas

- Usa transacciones para operaciones críticas.
- Maneja errores y realiza rollback cuando sea necesario.

## ⚠️ Errores comunes

- No confirmar o revertir la transacción.
- Realizar operaciones críticas fuera de transacciones.
