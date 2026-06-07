# 3. WebSockets en Dart

## Introduccion

WebSockets permiten comunicacion bidireccional y persistente en tiempo real entre cliente y servidor. Dart ofrece dos formas de trabajar con WebSockets: `dart:io WebSocket` para aplicaciones nativas/servidor, y `package:web_socket_channel` como abstraccion multiplataforma recomendada para Flutter y la web.

## Explicacion

- `dart:io WebSocket.connect` abre una conexion WebSocket en aplicaciones de consola o servidor.
- `package:web_socket_channel` es la solucion moderna y multiplataforma (Dart nativo, Flutter, web).
- `WebSocketChannel.connect(Uri)` devuelve un canal con `.stream` (recibir) y `.sink` (enviar).
- Los mensajes pueden ser `String` o `List<int>` (binario).
- Para servers, `dart:io HttpServer` con `WebSocketTransformer` acepta conexiones entrantes.
- Siempre cierra el canal con `channel.sink.close()` al terminar para liberar recursos.

```yaml
dependencies:
  web_socket_channel: ^3.0.0
```

## Ejemplo: cliente con web_socket_channel (recomendado)

```dart
import 'package:web_socket_channel/web_socket_channel.dart';

void main() async {
  final channel = WebSocketChannel.connect(
    Uri.parse('wss://echo.websocket.events'),
  );

  // Escuchar mensajes entrantes
  channel.stream.listen(
    (mensaje) => print('Recibido: $mensaje'),
    onError: (error) => print('Error: $error'),
    onDone: () => print('Conexion cerrada'),
  );

  // Enviar mensajes
  channel.sink.add('Hola WebSocket!');
  channel.sink.add('Segundo mensaje');

  // Esperar un momento y cerrar
  await Future.delayed(const Duration(seconds: 2));
  await channel.sink.close();
}
```

## Ejemplo: cliente con dart:io (nativo)

```dart
import 'dart:io';

void main() async {
  final socket = await WebSocket.connect('wss://echo.websocket.events');

  socket.listen(
    (mensaje) => print('Recibido: $mensaje'),
    onError: (error) => print('Error: $error'),
    onDone: () => print('Conexion cerrada'),
  );

  socket.add('Ping desde dart:io');

  await Future.delayed(const Duration(seconds: 2));
  await socket.close();
}
```

## Ejemplo: servidor WebSocket con dart:io

```dart
import 'dart:io';
import 'dart:convert';

void main() async {
  final server = await HttpServer.bind('localhost', 4040);
  print('Servidor WebSocket en ws://localhost:4040');

  await for (final req in server) {
    if (WebSocketTransformer.isUpgradeRequest(req)) {
      final ws = await WebSocketTransformer.upgrade(req);
      _manejarCliente(ws);
    } else {
      req.response
        ..statusCode = HttpStatus.badRequest
        ..write('Se esperaba una conexion WebSocket')
        ..close();
    }
  }
}

void _manejarCliente(WebSocket ws) {
  print('Cliente conectado');
  ws.listen(
    (mensaje) {
      print('Cliente: $mensaje');
      final respuesta = jsonEncode({
        'eco': mensaje,
        'timestamp': DateTime.now().toIso8601String(),
      });
      ws.add(respuesta);
    },
    onDone: () => print('Cliente desconectado'),
    onError: (error) => print('Error del cliente: $error'),
  );
}
```

## Ejemplo: reconexion automatica

```dart
import 'package:web_socket_channel/web_socket_channel.dart';

Future<void> conectarConReintentos(String urlStr) async {
  const maxIntentos = 5;
  var intento = 0;

  while (intento < maxIntentos) {
    try {
      final channel = WebSocketChannel.connect(Uri.parse(urlStr));

      await channel.ready; // lanza excepcion si falla la conexion

      channel.stream.listen(
        (msg) => print('Mensaje: $msg'),
        onDone: () => print('Desconectado'),
        onError: (e) => print('Error: $e'),
      );

      channel.sink.add('Conectado en intento ${intento + 1}');
      await Future.delayed(const Duration(seconds: 5));
      await channel.sink.close();
      return; // conexion exitosa, salir del bucle
    } catch (e) {
      intento++;
      if (intento >= maxIntentos) rethrow;
      final espera = Duration(seconds: 1 << intento);
      print('Reintentando en ${espera.inSeconds}s... ($intento/$maxIntentos)');
      await Future.delayed(espera);
    }
  }
}

void main() async {
  await conectarConReintentos('wss://echo.websocket.events');
}
```

## Ejemplo: mensajes JSON tipados

```dart
import 'package:web_socket_channel/web_socket_channel.dart';
import 'dart:convert';

sealed class WsMessage {}

class TextoMsg extends WsMessage {
  const TextoMsg(this.texto);
  final String texto;
}

class EcoMsg extends WsMessage {
  const EcoMsg(this.texto, this.timestamp);
  final String texto;
  final String timestamp;
}

WsMessage parsearMensaje(String raw) {
  final mapa = jsonDecode(raw) as Map<String, dynamic>;
  if (mapa.containsKey('eco')) {
    return EcoMsg(mapa['eco'] as String, mapa['timestamp'] as String);
  }
  return TextoMsg(raw);
}

void main() async {
  final channel = WebSocketChannel.connect(Uri.parse('wss://echo.websocket.events'));
  channel.stream.listen((raw) {
    final msg = parsearMensaje(raw as String);
    switch (msg) {
      case EcoMsg(:final texto, :final timestamp):
        print('Eco[$timestamp]: $texto');
      case TextoMsg(:final texto):
        print('Texto: $texto');
    }
  });
  channel.sink.add('{"eco": "prueba", "timestamp": "2025-01-01"}');
  await Future.delayed(const Duration(seconds: 2));
  await channel.sink.close();
}
```

## Ejercicios propuestos

1. Crea un cliente WebSocket que envie tres mensajes y muestre los ecos recibidos.
2. Implementa un servidor WebSocket que responda con la fecha y hora actuales en formato ISO 8601.
3. Adapta el ejemplo de reconexion para que use backoff exponencial con un maximo de espera de 30 segundos.

### Soluciones

```dart
// Ejercicio 1
import 'package:web_socket_channel/web_socket_channel.dart';
void main() async {
  final channel = WebSocketChannel.connect(Uri.parse('wss://echo.websocket.events'));
  channel.stream.listen((msg) => print('Eco: $msg'));
  for (var i = 1; i <= 3; i++) {
    channel.sink.add('Mensaje $i');
    await Future.delayed(const Duration(milliseconds: 300));
  }
  await Future.delayed(const Duration(seconds: 1));
  await channel.sink.close();
}

// Ejercicio 2
import 'dart:io';
void main() async {
  final server = await HttpServer.bind('localhost', 4041);
  print('Servidor en ws://localhost:4041');
  await for (final req in server) {
    if (WebSocketTransformer.isUpgradeRequest(req)) {
      final ws = await WebSocketTransformer.upgrade(req);
      ws.listen((_) => ws.add(DateTime.now().toIso8601String()));
    }
  }
}

// Ejercicio 3
Duration calcularEspera(int intento) {
  final segundos = (1 << intento).clamp(1, 30);
  return Duration(seconds: segundos);
}
```

## Buenas practicas

- Usa `package:web_socket_channel` para codigo multiplataforma; reserva `dart:io WebSocket` para servidores.
- Siempre cierra el canal con `channel.sink.close()` al terminar, incluso en caso de error.
- Implementa reconexion con backoff exponencial; las conexiones WebSocket se pueden perder por inactividad de la red.
- Para servidores de produccion, usa un framework como `shelf` con `shelf_web_socket` en lugar de `dart:io` directamente.
- Valida con `WebSocketTransformer.isUpgradeRequest` antes de intentar el upgrade.

## Errores comunes

- No cerrar el canal al terminar, dejando la conexion abierta indefinidamente.
- No manejar `onDone` y `onError` en el stream listener.
- Confundir `ws://` (sin cifrar) con `wss://` (TLS); en produccion siempre usa `wss://`.
- No implementar reconexion, haciendo la aplicacion fragil ante interrupciones de red.
