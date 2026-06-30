# 8. Paquetes y dependencias en Dart (pubspec.yaml)

## Introducción

Dart gestiona dependencias y paquetes mediante el archivo `pubspec.yaml` y la herramienta `dart pub`. El repositorio central de paquetes es pub.dev.

## Explicación

- `pubspec.yaml` define el nombre, versión, SDK mínimo y dependencias del proyecto.
- Se instalan dependencias con `dart pub get`.
- Los paquetes se importan en el código con `import 'package:nombre/archivo.dart'`.
- Las dependencias de desarrollo (testing, code generation) van en `dev_dependencies`.
- El archivo `pubspec.lock` fija las versiones exactas instaladas.

### Restricciones de versión comunes

- `^1.0.0` — compatible con 1.x.x (semver, recomendado)
- `>=1.0.0 <2.0.0` — rango explícito
- `any` — cualquier versión (no recomendado en producción)

## Ejemplo práctico

### pubspec.yaml

```yaml
name: ejemplo_paquete
description: Ejemplo de proyecto Dart
version: 1.0.0
environment:
  sdk: '>=3.12.0 <4.0.0'
dependencies:
  http: ^1.2.0
dev_dependencies:
  test: ^1.24.0
  lints: ^4.0.0
```

### main.dart

```dart
import 'package:http/http.dart' as http;

void main() async {
  var respuesta = await http.get(Uri.parse('https://api.github.com'));
  print(respuesta.statusCode);
}
```

## Ejemplo avanzado: dependencias locales y de git

```yaml
dependencies:
  mi_utilidad:
    path: ../mi_utilidad

  otro_paquete:
    git:
      url: https://github.com/usuario/repo.git
      ref: main
```

## Comandos útiles de dart pub

```bash
dart pub get          # instala dependencias
dart pub upgrade      # actualiza dependencias dentro de las restricciones
dart pub outdated     # muestra paquetes con versiones nuevas disponibles
dart pub add http     # agrega una dependencia y actualiza pubspec.yaml
dart pub remove http  # elimina una dependencia
dart pub publish      # publica el paquete en pub.dev
```

## Pub workspaces (Dart 3.5)

Los workspaces permiten gestionar múltiples paquetes Dart relacionados en un mismo repositorio, compartiendo la resolución de dependencias y el `pubspec.lock`:

```text
mi_proyecto/
  pubspec.yaml          # root del workspace
  packages/
    core/
      pubspec.yaml
    api/
      pubspec.yaml
    cli/
      pubspec.yaml
```

### pubspec.yaml (root)

```yaml
name: mi_workspace
environment:
  sdk: '>=3.12.0 <4.0.0'
workspace:
  - packages/core
  - packages/api
  - packages/cli
```

### packages/api/pubspec.yaml

```yaml
name: api
environment:
  sdk: '>=3.12.0 <4.0.0'
dependencies:
  core:
    workspace: true   # referencia local al paquete del workspace
  http: ^1.2.0
```

```bash
# Desde la raíz del workspace, instala todo en un paso
dart pub get
```

Los workspaces son ideales para monorepos: un solo `dart pub get` resuelve las dependencias de todos los paquetes y garantiza que usan versiones compatibles entre sí.

## Ejercicios propuestos

1. Agrega la dependencia `path` a tu proyecto y úsala para unir dos rutas.
2. Instala y usa el paquete `intl` para formatear una fecha.

### Soluciones

`pubspec.yaml`

```yaml
dependencies:
  path: ^1.9.0
  intl: ^0.19.0
```

`main.dart`

```dart
import 'package:path/path.dart' as p;
import 'package:intl/intl.dart';

void main() {
  print(p.join('carpeta', 'archivo.txt'));
  var ahora = DateTime.now();
  var formato = DateFormat('dd/MM/yyyy');
  print(formato.format(ahora));
}
```

## Buenas prácticas

- Declara la restricción de SDK en `environment` para evitar instalaciones en versiones incompatibles.
- Usa `^` para versiones compatibles con semver.
- Separa dependencias de producción de las de desarrollo en `dev_dependencies`.
- Ejecuta `dart pub outdated` periódicamente para mantener dependencias actualizadas.
- Incluye `pubspec.lock` en el control de versiones para proyectos (no para paquetes publicables).

## Errores comunes

- Olvidar ejecutar `dart pub get` tras modificar `pubspec.yaml`.
- Importar paquetes no instalados.
- No declarar la restricción de SDK mínima, lo que puede causar incompatibilidades.
