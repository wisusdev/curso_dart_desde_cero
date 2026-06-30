# 11. Shelf avanzado: WebSockets, SSE y uploads

## Introducción

Las lecciones 02, 03 y 05 cubren los fundamentos de Shelf: `Handler`, `Request`, `Response`, `Pipeline` y routing con `shelf_router`. Esta lección va más allá del ciclo petición-respuesta clásico y aborda los tres pilares de la comunicación en tiempo real y la transferencia de datos binarios desde un servidor Dart.

| Tema | Caso de uso típico |
| --- | --- |
| WebSockets | Chat, juegos, dashboards con actualizaciones bidireccionales |
| Server-Sent Events | Notificaciones push, feeds de actividad, progreso de tareas |
| File uploads | Carga de imágenes, documentos, vídeos desde el cliente |
| Streaming de respuestas | Descarga de archivos grandes sin cargar todo en memoria |

---

## 1. WebSockets con `shelf_web_socket`

### Dependencias

```yaml
# pubspec.yaml
dependencies:
  shelf: ^1.4.2
  shelf_router: ^1.1.4
  shelf_web_socket: ^2.0.0
  web_socket_channel: ^3.0.0
```

`shelf_web_socket` expone un handler de Shelf que negocia el upgrade HTTP → WebSocket y entrega un `WebSocketChannel` para cada conexión.

### Echo server básico

```dart
// bin/echo_server.dart
import 'dart:io';
import 'package:shelf/shelf_io.dart' as io;
import 'package:shelf_web_socket/shelf_web_socket.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

void main() async {
  final handler = webSocketHandler((WebSocketChannel canal, String? protocolo) {
    print('Cliente conectado');

    canal.stream.listen(
      (mensaje) {
        // Devuelve el mismo mensaje (eco)
        canal.sink.add('eco: $mensaje');
      },
      onDone: () => print('Cliente desconectado'),
      onError: (e) => print('Error: $e'),
    );
  });

  final servidor = await io.serve(handler, InternetAddress.anyIPv4, 8080);
  print('Echo server en ws://localhost:${servidor.port}');
}
```

```bash
dart run bin/echo_server.dart

# Probar con wscat (npm i -g wscat)
wscat -c ws://localhost:8080
> hola
< eco: hola
```

### Patrón Hub: broadcasting a múltiples clientes

El hub centraliza el registro de conexiones y expone un método `broadcast()` para enviar un mensaje a todos los clientes activos simultáneamente.

```dart
// lib/websocket/connection_hub.dart
import 'package:web_socket_channel/web_socket_channel.dart';

class ConnectionHub {
  final Set<WebSocketChannel> _clientes = {};

  void registrar(WebSocketChannel canal) {
    _clientes.add(canal);
  }

  void desregistrar(WebSocketChannel canal) {
    _clientes.remove(canal);
  }

  void broadcast(String mensaje) {
    final cerrados = <WebSocketChannel>[];

    for (final cliente in _clientes) {
      try {
        cliente.sink.add(mensaje);
      } catch (_) {
        // El cliente ya cerró la conexión; lo marcamos para limpieza
        cerrados.add(cliente);
      }
    }

    for (final c in cerrados) {
      _clientes.remove(c);
    }
  }

  int get totalConectados => _clientes.length;
}
```

### Ejemplo completo: servidor de chat

El servidor expone dos rutas:

- `GET /ws` — upgrade a WebSocket; el cliente se une al chat.
- `POST /mensajes` — envía un mensaje JSON a todos los clientes conectados.

```dart
// lib/websocket/chat_handler.dart
import 'dart:convert';
import 'package:shelf/shelf.dart';
import 'package:shelf_web_socket/shelf_web_socket.dart';
import 'package:web_socket_channel/web_socket_channel.dart';
import 'connection_hub.dart';

class ChatHandler {
  final ConnectionHub _hub;

  ChatHandler(this._hub);

  // GET /ws
  Handler get wsHandler {
    return webSocketHandler((WebSocketChannel canal, String? protocolo) {
      _hub.registrar(canal);
      _hub.broadcast(
        jsonEncode({'tipo': 'sistema', 'texto': 'Un usuario se conectó. Total: ${_hub.totalConectados}'}),
      );

      canal.stream.listen(
        (mensaje) {
          // Re-emite el mensaje de este cliente a todos los demás
          _hub.broadcast(
            jsonEncode({'tipo': 'mensaje', 'texto': mensaje}),
          );
        },
        onDone: () {
          _hub.desregistrar(canal);
          _hub.broadcast(
            jsonEncode({'tipo': 'sistema', 'texto': 'Un usuario se desconectó. Total: ${_hub.totalConectados}'}),
          );
        },
        onError: (e) {
          _hub.desregistrar(canal);
        },
        cancelOnError: true,
      );
    });
  }

  // POST /mensajes  { "texto": "Hola" }
  Future<Response> enviarMensaje(Request request) async {
    final body = jsonDecode(await request.readAsString()) as Map<String, dynamic>;
    final texto = body['texto'] as String?;

    if (texto == null || texto.isEmpty) {
      return Response(400, body: jsonEncode({'error': 'Campo "texto" requerido'}),
          headers: {'content-type': 'application/json'});
    }

    _hub.broadcast(jsonEncode({'tipo': 'broadcast', 'texto': texto}));

    return Response.ok(
      jsonEncode({'enviado': true, 'receptores': _hub.totalConectados}),
      headers: {'content-type': 'application/json'},
    );
  }
}
```

```dart
// bin/server.dart  — integración completa con shelf_router
import 'dart:io';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as io;
import 'package:shelf_router/shelf_router.dart';
import '../lib/websocket/chat_handler.dart';
import '../lib/websocket/connection_hub.dart';

void main() async {
  final hub = ConnectionHub();
  final chat = ChatHandler(hub);

  final router = Router()
    ..get('/ws', chat.wsHandler)
    ..post('/mensajes', chat.enviarMensaje);

  final handler = Pipeline()
      .addMiddleware(logRequests())
      .addHandler(router.call);

  final servidor = await io.serve(handler, InternetAddress.anyIPv4, 8080);
  print('Chat en ws://localhost:${servidor.port}/ws');
  print('Broadcast en POST http://localhost:${servidor.port}/mensajes');
}
```

```bash
# Terminal 1
dart run bin/server.dart

# Terminal 2: cliente 1
wscat -c ws://localhost:8080/ws

# Terminal 3: cliente 2
wscat -c ws://localhost:8080/ws

# Terminal 4: mensaje desde HTTP
curl -X POST http://localhost:8080/mensajes \
  -H 'Content-Type: application/json' \
  -d '{"texto":"Hola a todos"}'
```

Ambos clientes en las terminales 2 y 3 reciben el mensaje de broadcast de forma inmediata.

---

## 2. Server-Sent Events (SSE)

### SSE vs WebSocket

| Característica | SSE | WebSocket |
| --- | --- | --- |
| Dirección | Solo servidor → cliente | Bidireccional |
| Protocolo | HTTP/1.1 o HTTP/2 | Propio (ws://) |
| Reconexión automática | Si (nativa en el navegador) | No (hay que implementarla) |
| Paso por proxies | Si (HTTP estándar) | A veces requiere configuración especial |
| Caso ideal | Notificaciones, feeds, progreso | Chat, juegos, colaboración |

Un stream SSE es una respuesta HTTP con `Content-Type: text/event-stream` que nunca cierra. El servidor escribe bloques de texto separados por `\n\n`. El navegador reenvía automáticamente la conexión si se corta.

### Formato del protocolo SSE

```
# Mensaje simple
data: texto plano\n\n

# Mensaje con JSON
data: {"id":1,"texto":"Hola"}\n\n

# Mensaje con tipo de evento personalizado
event: notificacion\n
data: {"nivel":"info","texto":"Nuevo comentario"}\n\n

# Mensaje con ID (permite reanudar desde ese punto)
id: 42\n
event: actualizacion\n
data: {"campo":"precio","valor":99.9}\n\n

# Comentario (keep-alive, no lo procesa el cliente)
: ping\n\n
```

Reglas clave:

- Cada campo ocupa una línea: `campo: valor\n`.
- Un mensaje se termina con una línea vacía extra (`\n\n`).
- Si `data` es multilínea, repite el campo: `data: linea1\ndata: linea2\n\n`.

### Implementación del handler SSE en Shelf

Shelf permite devolver un `Stream<List<int>>` como cuerpo de respuesta. El truco es mantener ese stream abierto y empujar nuevos eventos a través de un `StreamController`.

```dart
// lib/sse/notificaciones_handler.dart
import 'dart:async';
import 'dart:convert';
import 'package:shelf/shelf.dart';

class NotificacionesHandler {
  // Cada cliente SSE conectado tiene su propio StreamController
  final List<StreamController<List<int>>> _clientes = [];

  // GET /notificaciones — el cliente se suscribe al stream SSE
  Response suscribir(Request request) {
    final controlador = StreamController<List<int>>();

    _clientes.add(controlador);

    // Limpieza cuando el cliente desconecta
    controlador.onCancel = () {
      _clientes.remove(controlador);
      print('Cliente SSE desconectado. Total: ${_clientes.length}');
    };

    // Mensaje de bienvenida
    _enviarEvento(
      controlador,
      evento: 'conectado',
      datos: {'mensaje': 'Suscripción activa', 'total': _clientes.length},
    );

    return Response.ok(
      controlador.stream,
      headers: {
        'Content-Type': 'text/event-stream',
        'Cache-Control': 'no-cache',
        'Connection': 'keep-alive',
        // Necesario si el servidor está detrás de un proxy nginx
        'X-Accel-Buffering': 'no',
      },
    );
  }

  // POST /notificaciones — envía una notificación a todos los clientes SSE
  Future<Response> publicar(Request request) async {
    final body = jsonDecode(await request.readAsString()) as Map<String, dynamic>;

    final nivel = body['nivel'] as String? ?? 'info';
    final texto = body['texto'] as String?;

    if (texto == null || texto.isEmpty) {
      return Response(400,
          body: jsonEncode({'error': 'Campo "texto" requerido'}),
          headers: {'content-type': 'application/json'});
    }

    final datos = {'nivel': nivel, 'texto': texto, 'ts': DateTime.now().toIso8601String()};

    var enviados = 0;
    for (final cliente in List.of(_clientes)) {
      _enviarEvento(cliente, evento: 'notificacion', datos: datos);
      enviados++;
    }

    return Response.ok(
      jsonEncode({'enviado': true, 'receptores': enviados}),
      headers: {'content-type': 'application/json'},
    );
  }

  void _enviarEvento(
    StreamController<List<int>> controlador, {
    required String evento,
    required Map<String, dynamic> datos,
    String? id,
  }) {
    if (controlador.isClosed) return;

    final buffer = StringBuffer();
    if (id != null) buffer.writeln('id: $id');
    buffer.writeln('event: $evento');
    buffer.writeln('data: ${jsonEncode(datos)}');
    buffer.writeln(); // línea vacía = fin de mensaje

    controlador.add(utf8.encode(buffer.toString()));
  }

  // Keep-alive periódico para mantener conexiones a través de proxies
  void iniciarKeepAlive({Duration intervalo = const Duration(seconds: 25)}) {
    Timer.periodic(intervalo, (_) {
      for (final cliente in List.of(_clientes)) {
        if (!cliente.isClosed) {
          // Un comentario SSE no genera evento en el cliente
          cliente.add(utf8.encode(': ping\n\n'));
        }
      }
    });
  }
}
```

```dart
// bin/server.dart — integración SSE con shelf_router
import 'dart:io';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as io;
import 'package:shelf_router/shelf_router.dart';
import '../lib/sse/notificaciones_handler.dart';

void main() async {
  final notificaciones = NotificacionesHandler();
  notificaciones.iniciarKeepAlive();

  final router = Router()
    ..get('/notificaciones', notificaciones.suscribir)
    ..post('/notificaciones', notificaciones.publicar);

  final handler = Pipeline()
      .addMiddleware(logRequests())
      .addHandler(router.call);

  final servidor = await io.serve(handler, InternetAddress.anyIPv4, 8080);
  print('SSE en http://localhost:${servidor.port}/notificaciones');
}
```

```bash
# Suscribirse al stream SSE (queda escuchando)
curl -N http://localhost:8080/notificaciones

# En otra terminal: publicar una notificación
curl -X POST http://localhost:8080/notificaciones \
  -H 'Content-Type: application/json' \
  -d '{"nivel":"warning","texto":"Límite de cuota al 80%"}'
```

El cliente verá algo como:

```
event: conectado
data: {"mensaje":"Suscripción activa","total":1}

event: notificacion
data: {"nivel":"warning","texto":"Límite de cuota al 80%","ts":"2026-01-15T10:30:00.000Z"}
```

### Reconexión en el navegador

```javascript
// cliente.js — el navegador reconecta automáticamente
const source = new EventSource('/notificaciones');

source.addEventListener('notificacion', (e) => {
  const datos = JSON.parse(e.data);
  console.log(`[${datos.nivel}] ${datos.texto}`);
});

source.addEventListener('conectado', (e) => {
  console.log('Conectado al stream SSE');
});

source.onerror = () => {
  console.warn('SSE desconectado, reconectando...');
  // El navegador reintenta automáticamente
};
```

---

## 3. File uploads (multipart/form-data)

### Dependencias

```yaml
dependencies:
  shelf: ^1.4.2
  shelf_router: ^1.1.4
  shelf_static: ^1.1.3
  mime: ^2.0.0
```

`shelf_static` sirve archivos estáticos desde una carpeta local. `mime` parsea el cuerpo `multipart/form-data` para extraer los archivos enviados por el cliente.

### Estructura del proyecto

```text
mi_api/
  bin/server.dart
  lib/
    handlers/upload_handler.dart
  uploads/         <- carpeta donde se guardan los archivos
  pubspec.yaml
```

### Handler de upload

```dart
// lib/handlers/upload_handler.dart
import 'dart:convert';
import 'dart:io';
import 'package:mime/mime.dart';
import 'package:shelf/shelf.dart';

class UploadHandler {
  final String directorio;
  final List<String> extensionesPermitidas;
  final int maxBytes;

  UploadHandler({
    required this.directorio,
    this.extensionesPermitidas = const ['jpg', 'jpeg', 'png', 'gif', 'pdf'],
    this.maxBytes = 10 * 1024 * 1024, // 10 MB por defecto
  });

  // POST /archivos
  Future<Response> subir(Request request) async {
    // 1. Validar que el Content-Type sea multipart/form-data
    final contentType = request.headers['content-type'] ?? '';
    if (!contentType.startsWith('multipart/form-data')) {
      return _error(415, 'Se requiere Content-Type: multipart/form-data');
    }

    // 2. Validar tamaño antes de leer el cuerpo
    final contentLength = int.tryParse(request.headers['content-length'] ?? '');
    if (contentLength != null && contentLength > maxBytes) {
      return _error(413, 'Archivo demasiado grande. Máximo: ${maxBytes ~/ 1024 ~/ 1024} MB');
    }

    // 3. Extraer el boundary del header Content-Type
    //    Ejemplo: multipart/form-data; boundary=----WebKitFormBoundary...
    final boundary = _extraerBoundary(contentType);
    if (boundary == null) {
      return _error(400, 'No se encontró el boundary en Content-Type');
    }

    // 4. Parsear las partes del cuerpo multipart
    final transformer = MimeMultipartTransformer(boundary);
    final partes = transformer.bind(request.read());

    final resultados = <Map<String, dynamic>>[];

    await for (final parte in partes) {
      // 5. Leer los headers de cada parte
      final disposicion = parte.headers['content-disposition'] ?? '';
      final nombreArchivo = _extraerNombreArchivo(disposicion);

      if (nombreArchivo == null) {
        // Es un campo de formulario, no un archivo; lo ignoramos aquí
        await parte.drain<void>();
        continue;
      }

      // 6. Validar extensión
      final extension = _extension(nombreArchivo);
      if (!extensionesPermitidas.contains(extension)) {
        await parte.drain<void>();
        return _error(
          422,
          'Extensión no permitida: .$extension. '
          'Permitidas: ${extensionesPermitidas.map((e) => '.$e').join(', ')}',
        );
      }

      // 7. Generar nombre único para evitar colisiones
      final nombreFinal = '${DateTime.now().millisecondsSinceEpoch}_$nombreArchivo';
      final rutaFinal = '$directorio/$nombreFinal';

      // 8. Escribir el archivo en disco en streaming (no se carga todo en RAM)
      final sink = File(rutaFinal).openWrite();
      var bytesEscritos = 0;
      var demasiadoGrande = false;

      await for (final chunk in parte) {
        bytesEscritos += chunk.length;
        if (bytesEscritos > maxBytes) {
          demasiadoGrande = true;
          break;
        }
        sink.add(chunk);
      }

      await sink.close();

      if (demasiadoGrande) {
        // Borrar el archivo parcial
        await File(rutaFinal).delete();
        return _error(413, 'Archivo demasiado grande durante la transferencia. Máximo: ${maxBytes ~/ 1024 ~/ 1024} MB');
      }

      // 9. Detectar tipo MIME real del archivo
      final tipoMime = lookupMimeType(rutaFinal) ?? 'application/octet-stream';

      resultados.add({
        'nombre': nombreFinal,
        'tamano': bytesEscritos,
        'tipo': tipoMime,
        'url': '/uploads/$nombreFinal',
      });
    }

    if (resultados.isEmpty) {
      return _error(400, 'No se encontraron archivos en la petición');
    }

    return Response.ok(
      jsonEncode(resultados.length == 1 ? resultados.first : resultados),
      headers: {'content-type': 'application/json'},
    );
  }

  // --- Utilidades privadas ---

  String? _extraerBoundary(String contentType) {
    for (final parte in contentType.split(';')) {
      final trimmed = parte.trim();
      if (trimmed.startsWith('boundary=')) {
        return trimmed.substring('boundary='.length).replaceAll('"', '');
      }
    }
    return null;
  }

  String? _extraerNombreArchivo(String contentDisposition) {
    // Content-Disposition: form-data; name="archivo"; filename="foto.jpg"
    final regex = RegExp(r'filename="([^"]+)"');
    final match = regex.firstMatch(contentDisposition);
    return match?.group(1);
  }

  String _extension(String nombreArchivo) {
    final partes = nombreArchivo.split('.');
    return partes.length > 1 ? partes.last.toLowerCase() : '';
  }

  Response _error(int status, String mensaje) {
    return Response(
      status,
      body: jsonEncode({'error': mensaje}),
      headers: {'content-type': 'application/json'},
    );
  }
}
```

### Servidor completo con uploads y serving estático

```dart
// bin/server.dart
import 'dart:io';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as io;
import 'package:shelf_router/shelf_router.dart';
import 'package:shelf_static/shelf_static.dart';
import '../lib/handlers/upload_handler.dart';

void main() async {
  // Crear la carpeta de uploads si no existe
  final dirUploads = Directory('uploads');
  if (!dirUploads.existsSync()) dirUploads.createSync();

  final upload = UploadHandler(
    directorio: dirUploads.path,
    extensionesPermitidas: ['jpg', 'jpeg', 'png', 'pdf'],
    maxBytes: 5 * 1024 * 1024, // 5 MB
  );

  // Handler que sirve archivos estáticos desde ./uploads/
  final staticHandler = createStaticHandler(
    dirUploads.path,
    defaultDocument: null,
    serveFilesOutsidePath: false,
  );

  final router = Router()
    ..post('/archivos', upload.subir)
    // GET /uploads/nombre.jpg → sirve el archivo
    ..get('/uploads/<archivo>', (Request req, String archivo) => staticHandler(req));

  final handler = Pipeline()
      .addMiddleware(logRequests())
      .addHandler(router.call);

  final servidor = await io.serve(handler, InternetAddress.anyIPv4, 8080);
  print('Servidor en http://localhost:${servidor.port}');
}
```

```bash
# Subir un archivo
curl -X POST http://localhost:8080/archivos \
  -F "archivo=@/ruta/local/foto.jpg"

# Respuesta
# { "nombre": "1705312800000_foto.jpg", "tamano": 45820,
#   "tipo": "image/jpeg", "url": "/uploads/1705312800000_foto.jpg" }

# Descargar el archivo subido
curl http://localhost:8080/uploads/1705312800000_foto.jpg -o descargado.jpg
```

---

## 4. Streaming de respuestas grandes

### El problema de cargar todo en memoria

```dart
// MAL: carga todo el archivo en RAM antes de enviar
Future<Response> descargarMal(Request request) async {
  final archivo = File('/datos/pelicula.mp4');
  final bytes = await archivo.readAsBytes(); // 2 GB en RAM!
  return Response.ok(bytes, headers: {'content-type': 'video/mp4'});
}

// BIEN: abre un stream y Shelf lo envía en chunks
Response descargarBien(Request request) {
  final archivo = File('/datos/pelicula.mp4');
  if (!archivo.existsSync()) {
    return Response.notFound('Archivo no encontrado');
  }

  return Response.ok(
    archivo.openRead(), // Stream<List<int>>, no Future<Uint8List>
    headers: {
      'content-type': 'video/mp4',
      'content-length': archivo.lengthSync().toString(),
    },
  );
}
```

`archivo.openRead()` devuelve un `Stream<List<int>>`. Shelf lo transmite al cliente en chunks sin materializar el archivo completo en memoria. El cliente recibe los datos a medida que el sistema operativo los lee del disco.

### Chunked Transfer Encoding automático

Cuando el cuerpo de `Response.ok()` es un `Stream` y no se especifica `content-length`, Shelf añade automáticamente `Transfer-Encoding: chunked`. Esto permite enviar respuestas de tamaño desconocido:

```dart
Response generarCSV(Request request) {
  // Stream que genera 1 millón de filas sin cargarlas en RAM
  final filas = Stream.fromIterable(
    Iterable.generate(1000000, (i) => 'fila_$i,dato_$i,${i * 2}\n'),
  ).map((linea) => linea.codeUnits); // convierte String a List<int>

  return Response.ok(
    filas,
    headers: {
      'Content-Type': 'text/csv; charset=utf-8',
      'Content-Disposition': 'attachment; filename="datos.csv"',
    },
  );
}
```

### Descarga con rango (Range Requests)

Para vídeo y audio es habitual que el cliente pida solo un fragmento del archivo (seek en el reproductor). Shelf no gestiona rangos automáticamente; hay que implementarlo:

```dart
Response descargarConRango(Request request) {
  final archivo = File('/datos/pelicula.mp4');
  if (!archivo.existsSync()) return Response.notFound('No encontrado');

  final totalBytes = archivo.lengthSync();
  final rangeHeader = request.headers['range'];

  if (rangeHeader == null) {
    // Sin rango: enviar el archivo completo
    return Response.ok(
      archivo.openRead(),
      headers: {
        'content-type': 'video/mp4',
        'content-length': '$totalBytes',
        'accept-ranges': 'bytes',
      },
    );
  }

  // Parsear "bytes=inicio-fin"
  final match = RegExp(r'bytes=(\d+)-(\d*)').firstMatch(rangeHeader);
  if (match == null) return Response(416, body: 'Range inválido');

  final inicio = int.parse(match.group(1)!);
  final fin = match.group(2)!.isEmpty ? totalBytes - 1 : int.parse(match.group(2)!);
  final longitud = fin - inicio + 1;

  return Response(
    206, // Partial Content
    body: archivo.openRead(inicio, fin + 1),
    headers: {
      'content-type': 'video/mp4',
      'content-range': 'bytes $inicio-$fin/$totalBytes',
      'content-length': '$longitud',
      'accept-ranges': 'bytes',
    },
  );
}
```

### `shelf_static` para servir una carpeta completa

Para servir archivos estáticos (frontend, uploads, assets), `shelf_static` gestiona automáticamente las cabeceras de caché, los tipos MIME y el rango:

```dart
import 'package:shelf_static/shelf_static.dart';

// Sirve todo lo que esté en ./public/ bajo /static/
final staticHandler = createStaticHandler(
  'public',
  defaultDocument: 'index.html', // sirve index.html en /
  listDirectories: false,         // no mostrar el listado de carpetas
);

final router = Router()
  ..get('/static/<archivo|.*>', staticHandler);
```

```yaml
# pubspec.yaml
dependencies:
  shelf_static: ^1.1.3
```

### Comparativa de métodos de respuesta

| Método | Carga RAM | Uso |
| --- | --- | --- |
| `Response.ok(string)` | Todo en RAM | Respuestas JSON pequeñas |
| `Response.ok(bytes)` | Todo en RAM | Archivos pequeños ya leídos |
| `Response.ok(file.openRead())` | Solo el buffer | Archivos grandes del disco |
| `Response.ok(stream)` | Solo el buffer | Datos generados en tiempo real |

---

## Buenas prácticas

**WebSockets**

- Guarda la referencia al `WebSocketChannel` en una estructura que permita iterar de forma eficiente (`Set`, `Map` por ID). Nunca en una lista global sin control de acceso concurrente.
- Implementa un ping/pong propio si el entorno de despliegue (proxies, load balancers) cierra conexiones inactivas. El paquete `web_socket_channel` no envía pings automáticos.
- Al hacer broadcast, captura excepciones por canal para que un cliente problemático no interrumpa el envío a los demás.

**SSE**

- Envía keep-alives (comentarios `\n\n`) cada 20-25 segundos para que los proxies no corten la conexión.
- Si el cliente se reconecta y envía el header `Last-Event-ID`, úsalo para reenviar los eventos perdidos (requiere almacenar un historial).
- Cierra el `StreamController` en `onCancel` para evitar memory leaks cuando el cliente desconecta sin avisar.

**File uploads**

- Valida el tamaño por `Content-Length` antes de leer el cuerpo, pero también valida durante la lectura: un cliente malicioso puede mentir en ese header.
- No confíes en la extensión del archivo enviado por el cliente para detectar el tipo real: usa `lookupMimeType()` sobre el contenido ya guardado o lee los magic bytes del archivo.
- Guarda los archivos fuera del directorio raíz del servidor para evitar path traversal si algún nombre de archivo contiene `../`.
- Genera siempre un nombre propio en el servidor (UUID o timestamp); nunca uses directamente el nombre que envía el cliente.

**Streaming**

- Usa siempre `file.openRead()` en lugar de `file.readAsBytes()` para archivos mayores de unos pocos KB.
- Incluye `content-length` cuando el tamaño se conoce; mejora la experiencia de descarga (el cliente puede mostrar un porcentaje).
- Implementa soporte de `Range` para vídeo y audio; sin él, buscar en un reproductor descarga el archivo desde el principio cada vez.

---

## Errores comunes

**WebSocket: `WebSocketException: Connection closed before full header was received`**

El cliente intenta conectarse sin el header `Upgrade: websocket`. Asegúrate de que la URL usa el esquema `ws://` (o `wss://`), no `http://`.

**SSE: la respuesta llega de golpe en lugar de en streaming**

Muchos servidores intermedios (nginx por defecto) y CDNs almacenan en buffer la respuesta antes de enviarla. Añade `X-Accel-Buffering: no` al header de la respuesta para nginx y configura el proxy para no buffear ese endpoint. En desarrollo sin proxy este problema no aparece.

**Upload: `Bad state: Stream has already been listened to`**

El cuerpo de `Request` es un `Stream` de un solo uso. No llames a `request.read()` más de una vez ni apliques un middleware que lea el cuerpo antes de que llegue al handler de upload.

**Upload: nombre de archivo con `../` permite path traversal**

```dart
// MAL
final ruta = 'uploads/$nombreArchivo'; // si nombreArchivo == '../server.dart'

// BIEN
final nombreSeguro = path.basename(nombreArchivo); // elimina cualquier directorio
final ruta = 'uploads/$nombreSeguro';
```

Importa `package:path/path.dart as path` y usa `path.basename()` siempre.

**Streaming: `Connection reset by peer` al enviar archivos grandes**

Si el cliente cierra la conexión antes de que termine el streaming, el `Stream` lanza una excepción. Shelf la captura internamente, pero si tienes lógica post-respuesta (por ejemplo, borrar un archivo temporal), envuélvela en `try/catch`.

**SSE/WebSocket: leaks de `StreamController` al escalar con múltiples isolates**

`ConnectionHub` y `NotificacionesHandler` usan estado en memoria. Si ejecutas el servidor con múltiples isolates o instancias, cada proceso tendrá su propio hub y los clientes conectados a instancias distintas no recibirán los broadcasts. Usa un pub/sub externo (Redis, PostgreSQL LISTEN/NOTIFY) para coordinar entre instancias.
