# 1. Manejo de JSON en Dart

## Introduccion

JSON es el formato de intercambio de datos mas comun en aplicaciones modernas. Dart provee soporte nativo para codificar y decodificar JSON mediante `dart:convert`. Para proyectos mas grandes, existen herramientas de generacion de codigo como `json_serializable` y `freezed` que automatizan el trabajo repetitivo.

## Explicacion

- Usa `dart:convert` para trabajar con JSON de forma nativa.
- `jsonEncode` convierte objetos Dart a una cadena JSON.
- `jsonDecode` convierte cadenas JSON a objetos Dart (`Map<String, dynamic>` o `List`).
- Para modelos complejos, `json_serializable` genera los metodos `fromJson`/`toJson` automaticamente.
- `freezed` genera clases inmutables con JSON, igualdad y `copyWith` incluidos.
- Con Dart 3, los **records** permiten representar datos estructurados simples sin necesidad de definir una clase completa.

## Ejemplo practico basico

```dart
import 'dart:convert';

void main() {
  final persona = {'nombre': 'Ana', 'edad': 30};
  final jsonStr = jsonEncode(persona);
  print(jsonStr); // {"nombre":"Ana","edad":30}

  final decodificado = jsonDecode(jsonStr) as Map<String, dynamic>;
  print(decodificado['nombre']); // Ana
}
```

## Ejemplo: listas y objetos anidados

```dart
import 'dart:convert';

void main() {
  final datos = {
    'usuarios': [
      {'id': 1, 'nombre': 'Ana'},
      {'id': 2, 'nombre': 'Luis'},
    ],
    'activo': true,
  };
  final jsonStr = jsonEncode(datos);
  print(jsonStr);

  final decodificado = jsonDecode(jsonStr) as Map<String, dynamic>;
  final usuarios = decodificado['usuarios'] as List<dynamic>;
  for (final u in usuarios) {
    print(u['nombre']);
  }
}
```

## Ejemplo: modelado con clases y fromJson/toJson

```dart
import 'dart:convert';

class Usuario {
  final String nombre;
  final int edad;

  const Usuario({required this.nombre, required this.edad});

  factory Usuario.fromJson(Map<String, dynamic> json) => Usuario(
        nombre: json['nombre'] as String,
        edad: json['edad'] as int,
      );

  Map<String, dynamic> toJson() => {'nombre': nombre, 'edad': edad};
}

void main() {
  final u = Usuario(nombre: 'Ana', edad: 30);
  final jsonStr = jsonEncode(u.toJson());
  print(jsonStr);

  final u2 = Usuario.fromJson(jsonDecode(jsonStr) as Map<String, dynamic>);
  print(u2.nombre); // Ana
}
```

## Ejemplo: records de Dart 3 para datos simples

Los records son ideales cuando no necesitas un modelo completo pero si tipado estructurado:

```dart
import 'dart:convert';

typedef Coordenada = ({double lat, double lng});

Coordenada coordenadaDesdeJson(Map<String, dynamic> json) =>
    (lat: json['lat'] as double, lng: json['lng'] as double);

void main() {
  final raw = '{"lat": 19.432, "lng": -99.133}';
  final mapa = jsonDecode(raw) as Map<String, dynamic>;
  final coord = coordenadaDesdeJson(mapa);
  print('Lat: ${coord.lat}, Lng: ${coord.lng}');
}
```

## Ejemplo: json_serializable (codegen)

Agrega las dependencias en `pubspec.yaml`:

```yaml
dependencies:
  json_annotation: ^4.9.0

dev_dependencies:
  build_runner: ^2.4.0
  json_serializable: ^6.8.0
```

Define tu modelo:

```dart
import 'package:json_annotation/json_annotation.dart';
part 'producto.g.dart';

@JsonSerializable()
class Producto {
  final int id;
  final String nombre;
  final double precio;

  const Producto({required this.id, required this.nombre, required this.precio});

  factory Producto.fromJson(Map<String, dynamic> json) =>
      _$ProductoFromJson(json);

  Map<String, dynamic> toJson() => _$ProductoToJson(this);
}
```

Genera el codigo con:

```bash
dart run build_runner build
```

## Ejemplo: freezed para modelos inmutables

```yaml
dependencies:
  freezed_annotation: ^2.4.0
  json_annotation: ^4.9.0

dev_dependencies:
  build_runner: ^2.4.0
  freezed: ^2.4.0
  json_serializable: ^6.8.0
```

```dart
import 'package:freezed_annotation/freezed_annotation.dart';
part 'articulo.freezed.dart';
part 'articulo.g.dart';

@freezed
class Articulo with _$Articulo {
  const factory Articulo({
    required int id,
    required String titulo,
    @Default(0.0) double precio,
  }) = _Articulo;

  factory Articulo.fromJson(Map<String, dynamic> json) =>
      _$ArticuloFromJson(json);
}

// Uso:
// final a = Articulo(id: 1, titulo: 'Libro');
// final copia = a.copyWith(precio: 9.99);
// print(a == copia); // false
```

## Ejercicios propuestos

1. Decodifica un JSON con una lista de productos y muestra sus nombres.
2. Crea una clase `Libro` con metodos `fromJson` y `toJson`.
3. Usa un record para representar un par `(String nombre, int stock)` y serializa una lista de ellos.

### Soluciones

```dart
// Ejercicio 1
import 'dart:convert';
void main() {
  final jsonStr = '[{"nombre":"Libro A"},{"nombre":"Libro B"}]';
  final lista = jsonDecode(jsonStr) as List<dynamic>;
  for (final p in lista) {
    print(p['nombre']);
  }
}

// Ejercicio 2
import 'dart:convert';
class Libro {
  final String titulo;
  const Libro({required this.titulo});
  factory Libro.fromJson(Map<String, dynamic> json) =>
      Libro(titulo: json['titulo'] as String);
  Map<String, dynamic> toJson() => {'titulo': titulo};
}

// Ejercicio 3
import 'dart:convert';
typedef Producto = ({String nombre, int stock});
void main() {
  final productos = <Producto>[
    (nombre: 'Camiseta', stock: 10),
    (nombre: 'Pantalon', stock: 5),
  ];
  final json = jsonEncode(
    productos.map((p) => {'nombre': p.nombre, 'stock': p.stock}).toList(),
  );
  print(json);
}
```

## Buenas practicas

- Usa `as` al hacer cast despues de `jsonDecode` para mantener el tipado explícito.
- Valida los datos antes de decodificar; usa `try/catch` para capturar `FormatException`.
- Usa clases o records para modelar datos complejos en lugar de `Map<String, dynamic>` en toda la aplicacion.
- Prefiere codegen (`json_serializable`, `freezed`) en proyectos grandes para reducir codigo manual.
- Declara los campos del modelo como `final` para favorecer la inmutabilidad.

## Errores comunes

- Asumir que el JSON siempre tiene la estructura esperada sin validar.
- No capturar `FormatException` cuando el JSON esta malformado.
- Usar `dynamic` en toda la aplicacion en lugar de convertir a tipos concretos.
- Olvidar ejecutar `build_runner` despues de modificar modelos anotados con codegen.
