# 2. Guias y tutoriales recomendados

## Introduccion

Existen numerosos recursos de calidad para aprender Dart, desde guias oficiales hasta tutoriales de la comunidad. Esta seccion prioriza recursos actualizados para Dart 3.x y herramientas del ecosistema moderno.

## Recursos oficiales

- [Language tour de Dart 3](https://dart.dev/language) - Referencia completa del lenguaje actualizada.
- [Codelabs oficiales de Dart](https://dart.dev/codelabs) - Tutoriales interactivos paso a paso.
- [Effective Dart](https://dart.dev/effective-dart) - Guia de estilo y mejores practicas del equipo de Dart.
- [Dart 3 migration guide](https://dart.dev/resources/dart-3-migration) - Como migrar proyectos de Dart 2 a Dart 3.
- [DartPad](https://dartpad.dev/) - Editor online para probar codigo sin instalacion.
- [pub.dev](https://pub.dev/) - Repositorio oficial de paquetes Dart y Flutter.

## Guias de estilo de la comunidad

- [Very Good Ventures (VGV) Style Guide](https://verygood.ventures/blog/a-very-good-analysis) - Guia de analisis estatico ampliamente adoptada en proyectos Flutter/Dart. Incluye el paquete `very_good_analysis`.
- [Leancode Flutter starter](https://github.com/leancodepl/flutter_corelibrary) - Otro conjunto de convenciones populares en proyectos empresariales.

### Configurar very_good_analysis

```yaml
# pubspec.yaml
dev_dependencies:
  very_good_analysis: ^6.0.0
```

```yaml
# analysis_options.yaml
include: package:very_good_analysis/analysis_options.yaml
```

## Herramientas de desarrollo

### dart format

```bash
# Formatear el proyecto completo
dart format .

# Verificar en CI sin modificar archivos
dart format --output=none --set-exit-if-changed .
```

### dart analyze

```bash
# Analizar y mostrar todos los warnings
dart analyze

# Fallar si hay infos (util en CI estricto)
dart analyze --fatal-infos
```

### dart fix

```bash
# Ver correcciones disponibles
dart fix --dry-run

# Aplicar correcciones automaticas
dart fix --apply
```

### build_runner (codegen)

```bash
# Generar codigo una vez
dart run build_runner build

# Generar y observar cambios (modo watch)
dart run build_runner watch

# Regenerar limpiando cache
dart run build_runner build --delete-conflicting-outputs
```

## Recursos de la comunidad

- [Flutter & Dart en Udemy](https://www.udemy.com/topic/dart/) - Cursos en video, verificar fecha de actualizacion.
- [Medium - Dart tag](https://medium.com/tag/dart) - Articulos de la comunidad; filtra por recientes.
- [Stack Overflow - Dart](https://stackoverflow.com/questions/tagged/dart) - Preguntas y respuestas tecnicas.
- [r/dartlang en Reddit](https://www.reddit.com/r/dartlang/) - Noticias y discusiones.
- [Dart GitHub](https://github.com/dart-lang) - Codigo fuente, issues y propuestas del lenguaje (DEPs).

## Ejemplo: explorar paquetes en pub.dev

```bash
# Buscar paquetes populares para HTTP
# Abre https://pub.dev/packages?q=http&sort=popularity

# Ver el score de un paquete antes de usarlo:
# - Likes: popularidad en la comunidad
# - Pub points: calidad (documentacion, analisis, nulo safety, etc.)
# - Popularity: uso en otros paquetes

# Agregar un paquete al proyecto
dart pub add nombre_paquete
```

## Ejercicio propuesto

1. Realiza el codelab oficial "Intro to Dart" en dart.dev/codelabs y practica los conceptos en DartPad.
2. Agrega `very_good_analysis` a un proyecto y ejecuta `dart analyze` para ver que convenciones aplica.

## Buenas practicas

- Prefiere recursos oficiales de dart.dev sobre tutoriales de terceros desactualizados.
- Verifica la fecha de publicacion y la version de Dart que usa cualquier tutorial externo.
- Revisa el score de pub.dev antes de agregar un paquete: busca al menos 130 pub points y compatible con Dart 3.
- Contribuye a la comunidad: reporta bugs en GitHub y responde preguntas en Stack Overflow.

## Errores comunes

- Seguir tutoriales de Dart 2 sin adaptar el codigo a null safety y las APIs de Dart 3.
- Agregar paquetes con bajo score o sin mantenimiento reciente.
- No usar `dart analyze` durante el desarrollo, acumulando warnings hasta el final.
