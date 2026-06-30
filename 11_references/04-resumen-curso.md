# 4. Resumen de todo el curso

## Resumen general

Este curso cubrió desde los fundamentos de Dart hasta temas avanzados como bases de datos, seguridad, web y buenas practicas, con enfasis en las caracteristicas de Dart 3.x hasta la version 3.12 (junio 2026). A continuacion, un repaso de los modulos:

1. **Fundamentos de Dart:** Sintaxis, variables, tipos de datos, operadores. Null safety, `late`, `final`, `const`. Records y pattern matching introducidos en Dart 3.
2. **Funciones:** Declaracion, parametros nombrados y opcionales, funciones anonimas y de alto orden. Closures, `Function` type, `typedef`.
3. **Cadenas y patrones:** Manipulacion de strings, interpolacion, expresiones regulares con `RegExp`. `StringBuffer` para construccion eficiente.
4. **Colecciones:** `List`, `Map`, `Set`, `Iterable`. Metodos funcionales: `map`, `where`, `fold`, `expand`. Collection if/for de Dart. `Iterable` lazy vs eager.
5. **Archivos:** Lectura, escritura y manejo de archivos con `dart:io`. Streams de archivo, manejo de rutas con `path`.
6. **Seguridad:** Hashing con `crypto`, cifrado simetrico y asimetrico, almacenamiento seguro. No exponer secretos en el codigo fuente.
7. **Bases de datos:** SQL con `sqlite3` o `drift`, conexion a PostgreSQL con `postgres`, consultas, transacciones y ORM basico.
8. **OOP:** Clases, herencia, interfaces (`implements`), mixins, clases abstractas. Sealed classes de Dart 3. Generadores (`sync*`, `async*`). Generics.
9. **Formato de datos:** `jsonEncode`/`jsonDecode` de `dart:convert`. `json_serializable` y `freezed` para codegen. Records para datos estructurados. `DateTime`, `Duration`, `intl`. Paquete `xml`.
10. **Web y redes:** `package:http` 1.x con `Client` y `BaseClient`. Pattern matching en manejo de errores HTTP. Reintentos con backoff exponencial. `Isolate.run` para peticiones pesadas. `web_socket_channel` para WebSockets. Sesiones, cookies, headers y autenticacion.
11. **Referencias:** Documentacion oficial, Effective Dart, Very Good Ventures style guide. Herramientas: `dart format`, `dart analyze`, `dart fix`. DartPad, pub.dev.
12. **Dart en el Backend:** Shelf (framework HTTP oficial) y shelf_router. Middleware: logging, CORS, autenticacion. API REST completa con capas handler/service/repository. JWT, bcrypt, seguridad avanzada, CRUD profesional. ORM con Drift + PostgreSQL y Stormberry. Testing unitario, de handler y de integracion. Dart Frog: routing por sistema de archivos y providers. Compilacion AOT con `dart compile exe`. Docker multi-stage y despliegue en Fly.io, Railway y Cloud Run.
13. **Dart en la Web con Jaspr:** Framework web nativo Dart con SSR e hidratacion. Componentes StatelessComponent y StatefulComponent. HTML DSL. Routing con jaspr_router. Formularios, datos asincronos y estilos CSS. Compartir modelos entre backend y frontend con pub workspace. dart:js_interop para localStorage. Proyecto full-stack: autenticacion JWT + CRUD de tareas consumiendo la API Shelf desde Jaspr.

## Novedades de Dart 3.5 – 3.12 incorporadas en el curso

### Digit separators (Dart 3.6)

```dart
var millon = 1_000_000;
var hex    = 0xFF_EC_D0_8B;
var bin    = 0b1111_0000;
```

### Wildcard variables (Dart 3.7)

```dart
// Multiples _ en el mismo ambito (antes error de compilacion)
var (_, segundo, _) = ('ignorado', 2, 'ignorado');
print(segundo); // 2

// Descartar explicitamente un valor de retorno
var _ = operacionConEfectosColaterales();
```

### Null-aware elements en colecciones (Dart 3.7)

```dart
String? apodo; // null
var etiquetas = ['usuario', ?apodo, 'activo']; // apodo se omite
print(etiquetas); // [usuario, activo]

List<int>? extras;
var nums = [1, 2, ...?extras, 3]; // extras se omite (ya existia)
```

### Pub workspaces (Dart 3.5)

```yaml
# pubspec.yaml raiz del monorepo
name: mi_workspace
environment:
  sdk: '>=3.12.0 <4.0.0'
workspace:
  - packages/core
  - packages/api
```

### Extension types (Dart 3.3+)

```dart
extension type Euros(double value) {
  @override
  String toString() => '${value.toStringAsFixed(2)} EUR';
}

extension type Dolares(double value) {
  Euros toEuros() => Euros(value * 0.92);
}

void main() {
  var precio = Dolares(100.0);
  print(precio.toEuros()); // 92.00 EUR
}
```

## Caracteristicas clave de Dart 3.x

### Records

```dart
// Record posicional
final punto = (3.0, 4.0);
final (x, y) = punto;

// Record nombrado
final persona = (nombre: 'Ana', edad: 30);
print(persona.nombre);
```

### Pattern matching y switch expressions

```dart
final descripcion = switch (statusCode) {
  200 => 'OK',
  201 => 'Creado',
  404 => 'No encontrado',
  >= 500 => 'Error del servidor',
  _ => 'Otro',
};
```

### Sealed classes

```dart
sealed class Forma {}
final class Circulo extends Forma { final double radio; const Circulo(this.radio); }
final class Rectangulo extends Forma { final double ancho, alto; const Rectangulo(this.ancho, this.alto); }

double area(Forma f) => switch (f) {
  Circulo(:final radio) => 3.1416 * radio * radio,
  Rectangulo(:final ancho, :final alto) => ancho * alto,
};
```

### Null safety completo

```dart
String? nullable;         // puede ser null
String nonNullable = 'x'; // nunca null
String result = nullable ?? 'default';
nullable?.toUpperCase();  // no se ejecuta si es null
```

## Herramientas esenciales del ecosistema

| Herramienta               | Uso                                            |
|---------------------------|------------------------------------------------|
| `dart format .`           | Formatear codigo automaticamente               |
| `dart analyze`            | Analisis estatico y linting                    |
| `dart fix --apply`        | Aplicar correcciones automaticas               |
| `dart test`               | Ejecutar pruebas unitarias                     |
| `dart pub add <pkg>`      | Agregar dependencia                            |
| `dart pub outdated`       | Ver paquetes desactualizados                   |
| `dart run build_runner`   | Generar codigo (codegen)                       |
| DartPad                   | Probar codigo en el navegador                  |
| pub.dev                   | Buscar y evaluar paquetes                      |

## Paquetes clave del ecosistema

| Paquete                   | Uso                                            |
|---------------------------|------------------------------------------------|
| `http: ^1.2.0`            | Peticiones HTTP                                |
| `web_socket_channel`      | WebSockets multiplataforma                     |
| `intl: ^0.20.0`           | Internacionalizacion y fechas                  |
| `xml`                     | Parseo y creacion de XML                       |
| `json_serializable`       | Codegen para fromJson/toJson                   |
| `freezed`                 | Clases inmutables con union types              |
| `test: ^1.25.0`           | Pruebas unitarias                              |
| `mocktail`                | Mocking en pruebas                             |
| `very_good_analysis`      | Reglas de linting estrictas                    |
| `lints: ^4.0.0`           | Reglas de linting oficiales de Dart            |
| `drift`                   | ORM para SQLite                                |
| `crypto`                  | Hashing (SHA, MD5)                             |
| `shelf: ^1.4.2`           | Framework HTTP oficial                         |
| `shelf_router: ^1.1.4`    | Routing declarativo para Shelf                 |
| `dart_frog`               | Meta-framework REST sobre Shelf (VGV)          |

## Consejos finales

- Practica con proyectos reales; la teoria se consolida construyendo cosas concretas.
- Consulta la documentacion oficial (dart.dev) antes de buscar en foros; suele tener la respuesta.
- Mantente actualizado con las novedades del lenguaje en dart.dev/resources/whats-new.
- Usa `dart analyze` y `dart format` desde el primer dia del proyecto, no al final.
- Escribe pruebas conforme desarrollas; no esperes a tener todo listo.
- Participa en la comunidad: GitHub, Stack Overflow, foros de Flutter/Dart.

## Ejercicio final

1. Elige uno de los modulos y crea un mini-proyecto que integre al menos tres conceptos distintos. Por ejemplo: una CLI que consulte una API REST, procese el JSON de respuesta con un modelo `freezed`, y muestre los resultados formateados con fechas usando `intl`.

## Buenas practicas para seguir creciendo

- Documenta y prueba todo el codigo que escribas.
- Revisa el codigo de proyectos open source en Dart para aprender patrones nuevos.
- Comparte tus proyectos y solicita retroalimentacion de la comunidad.

Felicidades por completar el curso de Dart desde cero.
