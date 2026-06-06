# 3. WebSockets en Dart

## 📚 Introducción

WebSockets permiten comunicación bidireccional en tiempo real entre cliente y servidor. Dart soporta WebSockets tanto en consola como en Flutter.

## 📝 Explicación

- Usa `dart:io` para WebSockets en consola/servidor.
- Usa el paquete `web_socket_channel` en Flutter/web.
- Permite enviar y recibir mensajes en tiempo real.

## 💻 Ejemplo práctico: cliente WebSocket

```dart
import 'dart:io';

void main() async {
  var socket = await WebSocket.connect('wss://echo.websocket.org');
  socket.listen((mensaje) => print('Recibido: $mensaje'));
  socket.add('Hola WebSocket!');
}
```

## Ejemplo avanzado: servidor WebSocket

```dart
import 'dart:io';

void main() async {
  var server = await HttpServer.bind('localhost', 4040);
  server.transform(WebSocketTransformer()).listen((WebSocket ws) {
    ws.listen((mensaje) {
      print('Cliente: $mensaje');
      ws.add('Eco: $mensaje');
    });
  });
  print('Servidor WebSocket en puerto 4040');
}
```

## Ejemplo avanzado: WebSockets en Flutter/web

```dart
import 'package:web_socket_channel/web_socket_channel.dart';

final channel = WebSocketChannel.connect(Uri.parse('wss://echo.websocket.org'));

channel.stream.listen((mensaje) {
  print('Recibido: $mensaje');
});

channel.sink.add('Hola desde Flutter!');
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea un cliente WebSocket que envíe y reciba mensajes.
2. Implementa un servidor WebSocket que responda con la fecha actual.

### Soluciones

```dart
// Ejercicio 1
import 'dart:io';
void main() async {
  var socket = await WebSocket.connect('wss://echo.websocket.org');
  socket.listen((msg) => print(msg));
  socket.add('Ping');
}

// Ejercicio 2
import 'dart:io';
void main() async {
  var server = await HttpServer.bind('localhost', 4041);
  server.transform(WebSocketTransformer()).listen((ws) {
    ws.listen((_) {
      ws.add(DateTime.now().toString());
    });
  });
}
```

## ✅ Buenas prácticas

- Cierra los sockets correctamente.
- Maneja errores y reconexiones.

## ⚠️ Errores comunes

- No cerrar el socket al terminar.
- No manejar desconexiones inesperadas.
