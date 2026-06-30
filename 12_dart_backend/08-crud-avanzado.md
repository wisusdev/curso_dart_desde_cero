# 10. CRUD avanzado

## Introducción

Un CRUD básico (create/read/update/delete) cubre los casos simples, pero las APIs reales necesitan paginación, filtros, ordenación, relaciones entre entidades, actualizaciones parciales (PATCH), soft delete y operaciones en lote. Esta lección cubre todos esos patrones con implementaciones concretas.

## Paginación

### Offset-based (simple, adecuado para tablas pequeñas)

```dart
// GET /tareas?pagina=2&limite=20
Future<Map<String, dynamic>> listarPaginado(
    Pool pool, int usuarioId, int pagina, int limite) async {
  final offset = (pagina - 1) * limite;

  final rows = await pool.run((conn) => conn.execute('''
    SELECT id, titulo, completada, creado_en
    FROM tareas
    WHERE usuario_id = \$1
    ORDER BY creado_en DESC
    LIMIT \$2 OFFSET \$3
  ''', parameters: [usuarioId, limite, offset]));

  final total = await pool.run((conn) => conn.execute(
      'SELECT COUNT(*) FROM tareas WHERE usuario_id = \$1',
      parameters: [usuarioId]));
  final totalFilas = total.first[0] as int;

  return {
    'datos': rows.map((r) => {'id': r[0], 'titulo': r[1], 'completada': r[2]}).toList(),
    'paginacion': {
      'pagina': pagina,
      'limite': limite,
      'total': totalFilas,
      'paginas': (totalFilas / limite).ceil(),
      'siguiente': pagina * limite < totalFilas ? pagina + 1 : null,
      'anterior': pagina > 1 ? pagina - 1 : null,
    },
  };
}
```

### Cursor-based (eficiente para tablas grandes)

```dart
// GET /tareas?cursor=<id_ultimo>&limite=20
// El cursor es el ID del último elemento visto
Future<Map<String, dynamic>> listarConCursor(
    Pool pool, int usuarioId, int? cursor, int limite) async {
  final condicionCursor = cursor != null ? 'AND id < \$3' : '';
  final params = cursor != null
      ? [usuarioId, limite + 1, cursor]
      : [usuarioId, limite + 1];

  final rows = await pool.run((conn) => conn.execute('''
    SELECT id, titulo, completada
    FROM tareas
    WHERE usuario_id = \$1 $condicionCursor
    ORDER BY id DESC
    LIMIT \$2
  ''', parameters: params));

  final hayMas = rows.length > limite;
  final datos = rows.take(limite).toList();
  final siguienteCursor = hayMas ? datos.last[0] as int : null;

  return {
    'datos': datos.map((r) => {'id': r[0], 'titulo': r[1], 'completada': r[2]}).toList(),
    'cursor_siguiente': siguienteCursor,
    'hay_mas': hayMas,
  };
}
```

## Filtros dinámicos

```dart
// GET /tareas?completada=true&titulo=dart&orden=creado_en&dir=asc
Future<List<Map<String, dynamic>>> listarConFiltros(
    Pool pool,
    int usuarioId, {
    bool? completada,
    String? busqueda,
    String orden = 'creado_en',
    String direccion = 'DESC',
    int limite = 20,
    int offset = 0,
  }) async {
  // Whitelist de columnas ordenables para prevenir SQL injection
  const columnasValidas = {'creado_en', 'actualizado_en', 'titulo', 'id'};
  const direccionesValidas = {'ASC', 'DESC'};

  final columnaOrden = columnasValidas.contains(orden) ? orden : 'creado_en';
  final dir = direccionesValidas.contains(direccion.toUpperCase())
      ? direccion.toUpperCase()
      : 'DESC';

  final condiciones = <String>['usuario_id = \$1'];
  final params = <dynamic>[usuarioId];
  var n = 2;

  if (completada != null) {
    condiciones.add('completada = \$$n');
    params.add(completada);
    n++;
  }

  if (busqueda != null && busqueda.isNotEmpty) {
    condiciones.add('titulo ILIKE \$$n');
    params.add('%$busqueda%');
    n++;
  }

  params.addAll([limite, offset]);

  final rows = await pool.run((conn) => conn.execute('''
    SELECT id, titulo, completada, creado_en
    FROM tareas
    WHERE ${condiciones.join(' AND ')}
    ORDER BY $columnaOrden $dir
    LIMIT \$$n OFFSET \$${n + 1}
  ''', parameters: params));

  return rows
      .map((r) => {
            'id': r[0],
            'titulo': r[1],
            'completada': r[2],
            'creado_en': (r[3] as DateTime).toIso8601String(),
          })
      .toList();
}
```

## PATCH: actualización parcial

A diferencia de PUT (reemplaza el recurso completo), PATCH solo actualiza los campos enviados. El cliente envía solo lo que cambió.

```dart
// lib/models/tarea_patch.dart
class TareaPatch {
  final String? titulo;
  final String? descripcion;
  final bool? completada;

  const TareaPatch({this.titulo, this.descripcion, this.completada});

  factory TareaPatch.fromJson(Map<String, dynamic> json) {
    // Importante: distinguir entre "campo ausente" y "campo con valor null"
    // Un campo ausente no debe sobrescribir el valor existente
    return TareaPatch(
      titulo: json.containsKey('titulo') ? json['titulo'] as String? : null,
      descripcion: json.containsKey('descripcion') ? json['descripcion'] as String? : null,
      completada: json.containsKey('completada') ? json['completada'] as bool? : null,
    );
  }

  bool get tieneAlgunCambio => titulo != null || descripcion != null || completada != null;
}
```

```dart
// Handler PATCH
Future<Response> _patchTarea(Request req, String id) async {
  final body = jsonDecode(await req.readAsString()) as Map<String, dynamic>;
  final patch = TareaPatch.fromJson(body);

  if (!patch.tieneAlgunCambio) {
    return Response(400, body: '{"error":"Ningún campo para actualizar"}');
  }

  final tarea = await _repo.actualizarParcial(int.parse(id), patch);
  if (tarea == null) return Response.notFound('{"error":"No encontrado"}');
  return Response.ok(jsonEncode(tarea.toJson()), headers: _jsonHeaders);
}
```

## Soft delete

En lugar de eliminar físicamente los registros, los marcas como eliminados. Permite recuperación y auditoría.

```sql
-- Migración: agregar columna de borrado lógico
ALTER TABLE tareas ADD COLUMN eliminado_en TIMESTAMPTZ;
CREATE INDEX idx_tareas_no_eliminadas ON tareas(usuario_id) WHERE eliminado_en IS NULL;
```

```dart
// Soft delete
Future<bool> eliminar(int id, int usuarioId) async {
  final resultado = await _pool.run((conn) => conn.execute('''
    UPDATE tareas
    SET eliminado_en = NOW()
    WHERE id = \$1 AND usuario_id = \$2 AND eliminado_en IS NULL
  ''', parameters: [id, usuarioId]));
  return resultado.affectedRows > 0;
}

// Todas las consultas deben filtrar eliminados
Future<List<Tarea>> listar(int usuarioId) async {
  final rows = await _pool.run((conn) => conn.execute('''
    SELECT id, titulo, completada FROM tareas
    WHERE usuario_id = \$1 AND eliminado_en IS NULL
    ORDER BY creado_en DESC
  ''', parameters: [usuarioId]));
  return rows.map(_filaATarea).toList();
}

// Recuperar (undelete)
Future<bool> recuperar(int id, int usuarioId) async {
  final resultado = await _pool.run((conn) => conn.execute('''
    UPDATE tareas SET eliminado_en = NULL
    WHERE id = \$1 AND usuario_id = \$2 AND eliminado_en IS NOT NULL
  ''', parameters: [id, usuarioId]));
  return resultado.affectedRows > 0;
}
```

## Operaciones en lote (bulk)

```dart
// POST /tareas/bulk — crear varias tareas de una vez
Future<Response> _crearEnLote(Request req) async {
  final body = jsonDecode(await req.readAsString()) as Map<String, dynamic>;
  final items = body['tareas'] as List<dynamic>?;
  if (items == null || items.isEmpty) {
    return Response(400, body: '{"error":"Lista de tareas requerida"}');
  }
  if (items.length > 100) {
    return Response(400, body: '{"error":"Máximo 100 tareas por lote"}');
  }

  final usuarioId = usuarioIdDe(req);
  final creadas = await _pool.runTx((conn) async {
    final result = <Map<String, dynamic>>[];
    for (final item in items) {
      final m = item as Map<String, dynamic>;
      final rows = await conn.execute('''
        INSERT INTO tareas(usuario_id, titulo, descripcion)
        VALUES (\$1, \$2, \$3)
        RETURNING id, titulo, completada
      ''', parameters: [usuarioId, m['titulo'], m['descripcion']]);
      result.add({'id': rows.first[0], 'titulo': rows.first[1]});
    }
    return result;
  });

  return Response(201,
      body: jsonEncode({'creadas': creadas.length, 'tareas': creadas}),
      headers: {'content-type': 'application/json'});
}

// PATCH /tareas/bulk — marcar varias como completadas
Future<Response> _completarEnLote(Request req) async {
  final body = jsonDecode(await req.readAsString()) as Map<String, dynamic>;
  final ids = (body['ids'] as List<dynamic>).cast<int>();
  final usuarioId = usuarioIdDe(req);

  final resultado = await _pool.run((conn) => conn.execute('''
    UPDATE tareas SET completada = TRUE, actualizado_en = NOW()
    WHERE id = ANY(\$1) AND usuario_id = \$2 AND eliminado_en IS NULL
  ''', parameters: [ids, usuarioId]));

  return Response.ok(
      jsonEncode({'actualizadas': resultado.affectedRows}),
      headers: {'content-type': 'application/json'});
}

// DELETE /tareas/bulk
Future<Response> _eliminarEnLote(Request req) async {
  final body = jsonDecode(await req.readAsString()) as Map<String, dynamic>;
  final ids = (body['ids'] as List<dynamic>).cast<int>();
  final usuarioId = usuarioIdDe(req);

  await _pool.run((conn) => conn.execute('''
    UPDATE tareas SET eliminado_en = NOW()
    WHERE id = ANY(\$1) AND usuario_id = \$2 AND eliminado_en IS NULL
  ''', parameters: [ids, usuarioId]));

  return Response(204);
}
```

## Relaciones: recursos anidados

```dart
// GET /usuarios/:id/tareas — tareas de un usuario específico (solo admin)
// GET /usuarios/yo/tareas — tareas del usuario autenticado

final router = Router()
  ..get('/yo/tareas', _misTareas)
  ..get('/<usuarioId|[0-9]+>/tareas', _tareasDeUsuario);

Response _misTareas(Request req) {
  final id = usuarioIdDe(req);
  // ...
}

Future<Response> _tareasDeUsuario(Request req, String usuarioId) async {
  // Solo admin puede ver tareas de otro usuario
  if (rolDe(req) != 'admin') {
    return Response(403, body: '{"error":"Acceso denegado"}');
  }
  // ...
}
```

## Resumen de métodos HTTP y su semántica

| Método | Uso correcto | Idempotente | Body |
| --- | --- | --- | --- |
| GET | Leer un recurso o colección | Sí | No |
| POST | Crear un recurso nuevo | No | Sí |
| PUT | Reemplazar un recurso completo | Sí | Sí |
| PATCH | Actualización parcial | No (depende) | Sí |
| DELETE | Eliminar un recurso | Sí | Opcional |

## Buenas prácticas

- Usa cursor-based pagination para colecciones que crecen indefinidamente (feeds, logs); offset-based para tablas pequeñas con paginación UI tradicional.
- En filtros dinámicos, usa siempre una whitelist de columnas para ORDER BY; nunca interpoles el nombre de columna directamente.
- Implementa soft delete en entidades con relaciones o donde el negocio requiere auditoría; usa hard delete solo cuando sea seguro.
- Limita el tamaño de las operaciones en lote (máximo 50–100 elementos) y envuélvelas en una transacción.
- Devuelve el recurso creado/modificado en la respuesta (no solo el ID): ahorra un round-trip al cliente.

## Errores comunes

- Usar DELETE para soft delete sin que el cliente lo sepa: el cliente espera que el recurso desaparezca y puede quedar en estado inconsistente.
- No poner límite en la paginación: `LIMIT` sin `LIMIT` máximo permite al cliente descargar toda la tabla.
- Implementar PATCH usando PUT: si el cliente envía solo `{"completada": true}`, PUT borraría el resto de campos.
- Usar `ORDER BY` con un campo no indexado en tablas grandes: degrada a full table scan en cada petición.
