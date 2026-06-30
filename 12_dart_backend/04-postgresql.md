# 8. Base de datos con PostgreSQL

## Introducción

`package:postgres` (v3+) es el driver oficial de PostgreSQL para Dart. Soporta consultas parametrizadas, transacciones, pool de conexiones y tipos nativos de Postgres. A diferencia de SQLite (drift), PostgreSQL está diseñado para servidores con múltiples conexiones concurrentes.

## Instalación

```yaml
dependencies:
  postgres: ^3.5.4
```

## Conexión y pool

```dart
// lib/db/conexion.dart
import 'dart:io';
import 'package:postgres/postgres.dart';

// Pool de conexiones reutilizables (recomendado para servidores)
Pool<void> crearPool() {
  final endpoint = Endpoint(
    host: Platform.environment['DB_HOST'] ?? 'localhost',
    port: int.parse(Platform.environment['DB_PORT'] ?? '5432'),
    database: Platform.environment['DB_NAME'] ?? 'mi_api',
    username: Platform.environment['DB_USER'] ?? 'dart',
    password: Platform.environment['DB_PASSWORD'] ?? 'dart',
  );

  return Pool.withEndpoints(
    [endpoint],
    settings: PoolSettings(
      maxConnectionCount: 10,
      connectTimeout: const Duration(seconds: 5),
      queryTimeout: const Duration(seconds: 30),
      sslMode: Platform.environment['DB_SSL'] == 'true'
          ? SslMode.require
          : SslMode.disable,
    ),
  );
}
```

## Migraciones SQL

Dart no tiene un ORM con migraciones incorporado (salvo Drift). La práctica más simple es un runner de migraciones manual:

```dart
// lib/db/migraciones.dart
import 'package:postgres/postgres.dart';

final _migraciones = <String>[
  // 001
  '''
  CREATE TABLE IF NOT EXISTS usuarios (
    id        SERIAL PRIMARY KEY,
    email     TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    rol       TEXT NOT NULL DEFAULT 'usuario',
    creado_en TIMESTAMPTZ NOT NULL DEFAULT NOW()
  );
  ''',
  // 002
  '''
  CREATE TABLE IF NOT EXISTS tareas (
    id          SERIAL PRIMARY KEY,
    usuario_id  INTEGER NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,
    titulo      TEXT NOT NULL,
    descripcion TEXT,
    completada  BOOLEAN NOT NULL DEFAULT FALSE,
    creado_en   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    actualizado_en TIMESTAMPTZ NOT NULL DEFAULT NOW()
  );
  ''',
  // 003
  '''
  CREATE INDEX IF NOT EXISTS idx_tareas_usuario ON tareas(usuario_id);
  ''',
];

Future<void> ejecutarMigraciones(Pool pool) async {
  await pool.run((conn) async {
    // Tabla de control de migraciones
    await conn.execute('''
      CREATE TABLE IF NOT EXISTS _migraciones (
        version INTEGER PRIMARY KEY,
        ejecutada_en TIMESTAMPTZ NOT NULL DEFAULT NOW()
      );
    ''');

    final resultado = await conn.execute(
        'SELECT MAX(version) AS ultima FROM _migraciones');
    final ultima = resultado.firstOrNull?[0] as int? ?? -1;

    for (var i = ultima + 1; i < _migraciones.length; i++) {
      print('Ejecutando migracion $i...');
      await conn.execute(_migraciones[i]);
      await conn.execute(
          'INSERT INTO _migraciones(version) VALUES (\$1)', parameters: [i]);
    }
  });
}
```

```dart
// bin/server.dart
void main() async {
  final pool = crearPool();
  await ejecutarMigraciones(pool);
  // ...
}
```

## CRUD completo con PostgreSQL

```dart
// lib/repositories/tarea_pg_repository.dart
import 'package:postgres/postgres.dart';
import '../models/tarea.dart';

class TareaPgRepository {
  TareaPgRepository(this._pool);

  final Pool _pool;

  Future<List<Tarea>> listar(int usuarioId) async {
    final rows = await _pool.run((conn) => conn.execute(
          'SELECT id, titulo, descripcion, completada FROM tareas '
          'WHERE usuario_id = \$1 ORDER BY creado_en DESC',
          parameters: [usuarioId],
        ));
    return rows.map(_filaATarea).toList();
  }

  Future<Tarea?> obtener(int id, int usuarioId) async {
    final rows = await _pool.run((conn) => conn.execute(
          'SELECT id, titulo, descripcion, completada FROM tareas '
          'WHERE id = \$1 AND usuario_id = \$2',
          parameters: [id, usuarioId],
        ));
    return rows.isEmpty ? null : _filaATarea(rows.first);
  }

  Future<Tarea> crear(int usuarioId, String titulo, String? descripcion) async {
    final rows = await _pool.run((conn) => conn.execute(
          'INSERT INTO tareas(usuario_id, titulo, descripcion) '
          'VALUES (\$1, \$2, \$3) '
          'RETURNING id, titulo, descripcion, completada',
          parameters: [usuarioId, titulo, descripcion],
        ));
    return _filaATarea(rows.first);
  }

  Future<Tarea?> actualizar(
      int id, int usuarioId, String? titulo, String? descripcion, bool? completada) async {
    // Solo actualiza los campos enviados (PATCH semántico)
    final sets = <String>[];
    final params = <dynamic>[];
    var n = 1;

    if (titulo != null) {
      sets.add('titulo = \$$n');
      params.add(titulo);
      n++;
    }
    if (descripcion != null) {
      sets.add('descripcion = \$$n');
      params.add(descripcion);
      n++;
    }
    if (completada != null) {
      sets.add('completada = \$$n');
      params.add(completada);
      n++;
    }
    if (sets.isEmpty) return obtener(id, usuarioId);

    sets.add('actualizado_en = NOW()');
    params.addAll([id, usuarioId]);

    final rows = await _pool.run((conn) => conn.execute(
          'UPDATE tareas SET ${sets.join(', ')} '
          'WHERE id = \$$n AND usuario_id = \$${n + 1} '
          'RETURNING id, titulo, descripcion, completada',
          parameters: params,
        ));
    return rows.isEmpty ? null : _filaATarea(rows.first);
  }

  Future<bool> eliminar(int id, int usuarioId) async {
    final resultado = await _pool.run((conn) => conn.execute(
          'DELETE FROM tareas WHERE id = \$1 AND usuario_id = \$2',
          parameters: [id, usuarioId],
        ));
    return resultado.affectedRows > 0;
  }

  Tarea _filaATarea(ResultRow row) => Tarea(
        id: row[0] as int,
        titulo: row[1] as String,
        descripcion: row[2] as String?,
        completada: row[3] as bool,
      );
}
```

## Transacciones

```dart
// Transferir créditos entre usuarios: debe ser atómico
Future<void> transferirCreditos(
    Pool pool, int deUsuarioId, int aUsuarioId, int monto) async {
  await pool.runTx((conn) async {
    // Bloquea las filas para evitar race conditions
    final origen = await conn.execute(
        'SELECT creditos FROM usuarios WHERE id = \$1 FOR UPDATE',
        parameters: [deUsuarioId]);
    final creditos = origen.first[0] as int;

    if (creditos < monto) throw Exception('Creditos insuficientes');

    await conn.execute(
        'UPDATE usuarios SET creditos = creditos - \$1 WHERE id = \$2',
        parameters: [monto, deUsuarioId]);

    await conn.execute(
        'UPDATE usuarios SET creditos = creditos + \$1 WHERE id = \$2',
        parameters: [monto, aUsuarioId]);

    await conn.execute(
        'INSERT INTO transferencias(de_id, a_id, monto) VALUES (\$1, \$2, \$3)',
        parameters: [deUsuarioId, aUsuarioId, monto]);
  });
}
```

## Consultas avanzadas: JOIN y agregaciones

```dart
// Tareas con información del usuario (JOIN)
Future<List<Map<String, dynamic>>> tareaConUsuario(Pool pool, int tareaId) async {
  final rows = await pool.run((conn) => conn.execute('''
    SELECT t.id, t.titulo, t.completada,
           u.id AS usuario_id, u.email
    FROM tareas t
    JOIN usuarios u ON u.id = t.usuario_id
    WHERE t.id = \$1
  ''', parameters: [tareaId]));

  return rows
      .map((r) => {
            'id': r[0],
            'titulo': r[1],
            'completada': r[2],
            'usuario': {'id': r[3], 'email': r[4]},
          })
      .toList();
}

// Estadísticas por usuario (GROUP BY)
Future<List<Map<String, dynamic>>> estadisticasPorUsuario(Pool pool) async {
  final rows = await pool.run((conn) => conn.execute('''
    SELECT u.email,
           COUNT(t.id)                              AS total,
           COUNT(t.id) FILTER (WHERE t.completada) AS completadas
    FROM usuarios u
    LEFT JOIN tareas t ON t.usuario_id = u.id
    GROUP BY u.id, u.email
    ORDER BY total DESC
  '''));

  return rows
      .map((r) => {
            'email': r[0],
            'total': r[1],
            'completadas': r[2],
          })
      .toList();
}
```

## Búsqueda de texto completo

```dart
// Buscar tareas por texto (full-text search de PostgreSQL)
Future<List<Tarea>> buscar(Pool pool, int usuarioId, String termino) async {
  final rows = await pool.run((conn) => conn.execute('''
    SELECT id, titulo, descripcion, completada
    FROM tareas
    WHERE usuario_id = \$1
      AND to_tsvector('spanish', titulo || ' ' || COALESCE(descripcion, ''))
          @@ plainto_tsquery('spanish', \$2)
    ORDER BY ts_rank(
      to_tsvector('spanish', titulo || ' ' || COALESCE(descripcion, '')),
      plainto_tsquery('spanish', \$2)
    ) DESC
  ''', parameters: [usuarioId, termino]));

  return rows
      .map((r) => Tarea(
            id: r[0] as int,
            titulo: r[1] as String,
            descripcion: r[2] as String?,
            completada: r[3] as bool,
          ))
      .toList();
}
```

## Ejercicios propuestos

1. Implementa el repositorio de usuarios con PostgreSQL: `crear`, `porEmail`, `porId`, `actualizar`.
2. Escribe una consulta que devuelva las 5 tareas más antiguas sin completar de cada usuario.

### Soluciones

```dart
// Ejercicio 2
Future<List<Map<String, dynamic>>> tareasPendientesAntiguas(Pool pool) async {
  final rows = await pool.run((conn) => conn.execute('''
    SELECT DISTINCT ON (usuario_id)
           usuario_id, id, titulo, creado_en
    FROM (
      SELECT usuario_id, id, titulo, creado_en,
             ROW_NUMBER() OVER (PARTITION BY usuario_id ORDER BY creado_en ASC) AS rn
      FROM tareas
      WHERE completada = FALSE
    ) sub
    WHERE rn <= 5
    ORDER BY usuario_id, creado_en ASC
  '''));

  return rows
      .map((r) => {
            'usuario_id': r[0],
            'id': r[1],
            'titulo': r[2],
            'creado_en': r[3].toString(),
          })
      .toList();
}
```

## Buenas prácticas

- Usa **siempre** consultas parametrizadas (`\$1`, `\$2`…), nunca interpolación de strings: previene SQL injection.
- Cierra el pool al apagar el servidor: `await pool.close()` en el manejador de `ProcessSignal.sigterm`.
- Usa `runTx` para operaciones que deben ser atómicas; nunca hagas dos `UPDATE` sin transacción cuando deban ser consistentes.
- Añade índices en columnas usadas en `WHERE`, `JOIN` y `ORDER BY`; usa `EXPLAIN ANALYZE` para verificar el plan de ejecución.
- Lee `maxConnectionCount` de las variables de entorno; el valor óptimo suele ser `(núcleos_CPU * 2) + disco_activo`.

## Errores comunes

- Usar `\$1` dentro de un string con comillas dobles en PostgreSQL: las comillas dobles son para identificadores, no para valores. Los valores van siempre como parámetros.
- No cerrar el pool: las conexiones quedan abiertas en el servidor de BD y se agota el límite.
- Hacer N consultas en un bucle en lugar de un solo JOIN o `IN (...)`: el N+1 problem destruye el rendimiento.
- Olvidar `ON DELETE CASCADE` o `ON DELETE RESTRICT` en claves foráneas: borrar un usuario puede dejar tareas huérfanas.
