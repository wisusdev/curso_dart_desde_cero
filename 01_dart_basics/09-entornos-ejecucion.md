# 9. Configuración y entornos de ejecución en Dart

## Introducción

Dart puede ejecutarse en diferentes entornos: consola, web, móvil (Flutter) y servidores. Es importante configurar correctamente el entorno de desarrollo y conocer las diferencias entre plataformas.

## Explicación

- Instala Dart SDK desde https://dart.dev/get-dart
- Usa editores como VS Code o IntelliJ con la extensión oficial de Dart.
- Ejecuta programas con `dart run archivo.dart`.
- Usa `dart create` para iniciar nuevos proyectos con plantillas.
- Configura entornos virtuales y dependencias en `pubspec.yaml`.
- Dart 3.x requiere SDK >= 3.0.0; declara la restricción en `pubspec.yaml`.

### Plataformas de ejecución

- `dart:io` — disponible solo en consola/servidor (VM nativa)
- `dart:html` — disponible solo en web (compilado a JS)
- `package:http` — funciona en todas las plataformas
- Flutter — extiende Dart para móvil, escritorio y web

### Comandos esenciales

```bash
dart --version                  # muestra la version del SDK
dart create mi_app              # crea un nuevo proyecto
dart run                        # ejecuta el proyecto actual
dart run bin/main.dart          # ejecuta un archivo especifico
dart compile exe bin/main.dart  # compila a ejecutable nativo
dart compile js bin/main.dart   # compila a JavaScript
dart analyze                    # analisis estatico del codigo
dart fix --apply                # aplica correcciones automaticas
dart format .                   # formatea todo el codigo
dart test                       # ejecuta las pruebas
```

## Ejemplo práctico

```bash
# Instalar Dart SDK (macOS con Homebrew)
brew tap dart-lang/dart
brew install dart

dart --version

dart create mi_app
cd mi_app
dart run
```

## Ejemplo avanzado: estructura de un proyecto Dart

```
mi_app/
  bin/
    mi_app.dart    # punto de entrada principal
  lib/
    src/           # codigo interno de la libreria
    mi_app.dart    # API publica (barrel)
  test/
    mi_app_test.dart
  pubspec.yaml
  analysis_options.yaml
```

## Ejemplo avanzado: analysis_options.yaml

El archivo `analysis_options.yaml` configura el linter y las reglas de análisis:

```yaml
include: package:lints/recommended.yaml

analyzer:
  errors:
    missing_return: error
  exclude:
    - '**/*.g.dart'

linter:
  rules:
    - prefer_const_constructors
    - avoid_print
    - prefer_final_fields
```

## Ejercicios propuestos

1. Instala Dart en tu sistema y ejecuta un programa de ejemplo.
2. Crea un nuevo proyecto y agrega `analysis_options.yaml` con las reglas recomendadas.

### Soluciones

```bash
# Ejercicio 1
dart --version
dart run hola.dart

# Ejercicio 2
dart create demo
cd demo
# Agrega al pubspec.yaml:
# dev_dependencies:
# lints: ^3.0.0
# Crea analysis_options.yaml con: include: package:lints/recommended.yaml
dart pub get
dart analyze
```

## Buenas prácticas

- Usa entornos separados para cada proyecto.
- Mantén el SDK y las dependencias actualizadas.
- Incluye `analysis_options.yaml` en todos los proyectos para mantener calidad de código.
- Ejecuta `dart analyze` en CI/CD para detectar errores antes de desplegar.
- Usa `dart fix --apply` para aplicar correcciones automáticas sugeridas por el analyzer.

## Errores comunes

- No instalar el SDK correctamente o tener una versión incompatible con el proyecto.
- Olvidar actualizar dependencias tras cambios en `pubspec.yaml`.
- No configurar el linter, lo que lleva a código inconsistente.
