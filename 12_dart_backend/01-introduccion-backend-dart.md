# 1. Introducción al backend con Dart

## Introducción

Dart compila a código nativo (AOT) igual que Go o Rust, lo que lo hace una opción viable para servidores de alto rendimiento. El mismo lenguaje corre en tu app Flutter y en tu API, lo que permite compartir modelos, validaciones y lógica de negocio sin duplicación.

## Por qué usar Dart en el backend

| Ventaja | Detalle |
| --- | --- |
| Código compartido | Modelos, DTOs y validaciones en un paquete común para cliente y servidor |
| Compilación nativa | `dart compile exe` genera un binario AOT sin VM; arranque en milisegundos |
| Null safety + tipos fuertes | Menos errores en runtime que con JavaScript/TypeScript |
| Mismo lenguaje, mismo equipo | Desarrolladores Flutter pueden escribir el backend sin cambiar de stack |
| Concurrencia con Isolates | Paralelismo real sin bloquear el event loop |

## Ecosistema de frameworks

### Shelf

El framework HTTP oficial del equipo de Dart. Es minimalista y componible: todo es un `Handler` (función que transforma `Request` → `Response`). Ideal para proyectos que quieren control total.

```
pub.dev/packages/shelf
```

### Dart Frog

Meta-framework de Very Good Ventures (VGV) construido sobre Shelf. Aporta estructura de proyecto basada en sistema de archivos, hot reload, middleware por carpeta e inyección de dependencias. Ideal para APIs REST con convenciones claras.

```
dartfrog.vgv.dev
```

### Serverpod

Framework full-stack que genera código para cliente y servidor a partir de definiciones de endpoints. Incluye ORM, caché Redis y soporte WebSockets. Ideal para proyectos Flutter + backend acoplados.

```
serverpod.dev
```

## Cuándo elegir cada uno

| Caso de uso | Framework recomendado |
| --- | --- |
| Microservicio o API pequeña | Shelf |
| API REST con convenciones | Dart Frog |
| Full stack Flutter + servidor | Serverpod |
| Control total, sin magia | Shelf + shelf_router |

## Configuración inicial con Shelf

```bash
# Crear proyecto
dart create -t server-shelf mi_api
cd mi_api
dart pub get
dart run bin/server.dart
```

El template `server-shelf` genera la estructura mínima:

```text
mi_api/
  bin/
    server.dart       # punto de entrada
  lib/
    # tu lógica aquí
  pubspec.yaml
```

**pubspec.yaml**

```yaml
name: mi_api
description: API con Shelf
version: 1.0.0
environment:
  sdk: '>=3.12.0 <4.0.0'
dependencies:
  shelf: ^1.4.2
  shelf_router: ^1.1.4
dev_dependencies:
  lints: ^4.0.0
  test: ^1.25.0
```

## Concurrencia en el servidor: Isolates

Dart es single-threaded por event loop, igual que Node.js. Para trabajo CPU-intensivo usa `Isolate.run`:

```dart
import 'dart:isolate';

Future<String> procesarReporte(List<int> datos) {
  // Se ejecuta en un Isolate separado; no bloquea el servidor
  return Isolate.run(() => _calcular(datos));
}

String _calcular(List<int> datos) {
  // Operacion costosa
  return datos.fold(0, (a, b) => a + b).toString();
}
```

## Buenas prácticas

- Usa `dart compile exe` para producción, no `dart run`.
- Separa la lógica de negocio de los handlers HTTP en capas (handler → service → repository).
- Comparte modelos entre cliente y servidor en un paquete `core` dentro de un pub workspace.
- Configura todo con variables de entorno; nunca hardcodees URLs ni credenciales.

## Errores comunes

- Hacer operaciones síncronas bloqueantes en el handler (leer archivos grandes, consultas lentas sin `await`).
- No manejar excepciones en los handlers: un error no capturado cierra la conexión sin respuesta.
- Olvidar que Dart AOT no incluye reflexión: los paquetes que dependen de `dart:mirrors` no funcionan.
