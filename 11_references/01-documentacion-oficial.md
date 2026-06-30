# 1. Documentacion oficial de Dart

## Introduccion

La documentacion oficial es el recurso mas confiable y actualizado para aprender y consultar sobre Dart. Con Dart 3.x, la documentacion incluye guias de migracion, novedades del lenguaje (records, patterns, sealed classes) y referencias completas de la API.

## Enlaces principales

- [Sitio oficial de Dart](https://dart.dev/)
- [API Docs (dart.dev/api)](https://api.dart.dev/)
- [Language tour actualizado para Dart 3](https://dart.dev/language)
- [Paquetes en pub.dev](https://pub.dev/)
- [DartPad - editor online](https://dartpad.dev/)
- [Ejemplos oficiales](https://dart.dev/samples)
- [Dart 3.0 migration guide](https://dart.dev/resources/dart-3-migration)
- [Effective Dart](https://dart.dev/effective-dart)
- [Novedades por version (changelog)](https://dart.dev/resources/whats-new)

## Herramientas del ecosistema

### dart format

Formatea el codigo automaticamente segun el estilo oficial de Dart:

```bash
# Formatear todos los archivos del proyecto
dart format .

# Verificar sin modificar (util en CI)
dart format --output=none --set-exit-if-changed .
```

### dart analyze

Analiza el codigo en busca de errores, warnings y lints:

```bash
# Analizar todo el proyecto
dart analyze

# Con un archivo de reglas personalizado (analysis_options.yaml)
dart analyze --fatal-infos
```

### dart fix

Aplica correcciones automaticas sugeridas por el analizador:

```bash
# Ver que fixes estan disponibles
dart fix --dry-run

# Aplicar todos los fixes disponibles
dart fix --apply
```

### pubspec.yaml y dependencias

```bash
# Agregar una dependencia
dart pub add http

# Agregar dependencia de desarrollo
dart pub add --dev build_runner

# Actualizar dependencias
dart pub upgrade

# Ver dependencias obsoletas
dart pub outdated
```

## Guia de novedades por version

### Dart 3.0 (mayo 2023)

- **Null safety obligatorio**: ya no es opt-in; todo el codigo debe ser null-safe.
- **Records**: nuevos tipos de datos inmutables anonimos. Ej: `(String, int)` o `({String nombre, int edad})`.
- **Patterns y destructuring**: `switch`, `if-case`, `for-in` con destructuring de records, listas y mapas.
- **Sealed classes**: jerarquias cerradas para exhaustividad en pattern matching.
- **Class modifiers**: `final class`, `interface class`, `base class`, `mixin class`.

### Dart 3.3 (feb 2024)

- **Extension types**: wrappers de costo cero sobre tipos existentes.
- **`Iterable.indexed`**: iteracion con indice sin contador manual.

### Dart 3.5 (ago 2024)

- **Pub workspaces**: soporte nativo para monorepos con un `pubspec.lock` compartido.
- **`dart:js_interop` mejorado**: interop estatico con JavaScript en compilaciones web.

### Dart 3.6 (nov 2024)

- **Digit separators**: `1_000_000` para mejorar legibilidad de literales numericos.

### Dart 3.7 (feb 2025)

- **Wildcard variables**: multiples `_` en el mismo ambito; `_` ya no es un identificador valido.
- **Null-aware elements**: `[?elemento, ...?lista]` para omitir valores nulos en colecciones.

### Dart 3.12 (mayo 2026)

Para consultar las novedades exactas de cada version intermedia (3.8–3.12):

```bash
dart --version
```

Visita [dart.dev/resources/whats-new](https://dart.dev/resources/whats-new) para el changelog completo.

**SDK minimo recomendado en proyectos nuevos:**

```yaml
environment:
  sdk: '>=3.12.0 <4.0.0'
```

## Ejemplo: DartPad para pruebas rapidas

DartPad permite ejecutar Dart directamente en el navegador sin instalacion:

```dart
// Prueba records y pattern matching de Dart 3 en DartPad
void main() {
  final punto = (x: 3.0, y: 4.0);
  final distancia = switch (punto) {
    (x: final x, y: final y) => (x * x + y * y),
  };
  print('Distancia al cuadrado: $distancia');
}
```

## Ejercicio propuesto

1. Busca en la documentacion oficial como usar `sealed class` con pattern matching y escribe un ejemplo que modele diferentes tipos de respuesta de una API.

### Solucion

```dart
sealed class ApiResult {}

final class Exito extends ApiResult {
  const Exito(this.datos);
  final Map<String, dynamic> datos;
}

final class Error extends ApiResult {
  const Error(this.codigo, this.mensaje);
  final int codigo;
  final String mensaje;
}

final class Cargando extends ApiResult {
  const Cargando();
}

void mostrar(ApiResult resultado) {
  switch (resultado) {
    case Exito(:final datos):
      print('Datos: $datos');
    case Error(:final codigo, :final mensaje):
      print('Error $codigo: $mensaje');
    case Cargando():
      print('Cargando...');
  }
}

void main() {
  mostrar(const Exito({'usuario': 'Ana'}));
  mostrar(const Error(404, 'No encontrado'));
  mostrar(const Cargando());
}
```

## Buenas practicas

- Consulta la documentacion con la version de Dart correcta; usa el selector de version en dart.dev.
- Lee las notas de migracion antes de actualizar el SDK en proyectos existentes.
- Verifica la compatibilidad de los paquetes de pub.dev con Dart 3 antes de agregarlos.
- Usa DartPad para probar fragmentos de codigo rapidamente antes de integrarlos al proyecto.

## Errores comunes

- Seguir ejemplos de tutoriales que usan APIs obsoletas de Dart 2.
- No revisar el `CHANGELOG` de un paquete al actualizar su version.
- Usar documentacion de la API sin verificar si aplica a la version del SDK instalada.
