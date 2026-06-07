# 5. Métodos útiles de la clase String

## Introducción

La clase `String` en Dart ofrece numerosos métodos para trabajar con texto de forma eficiente y expresiva. Conocerlos evita reimplementar funcionalidades ya provistas por el SDK.

## Explicación

Métodos clave de `String`:

- `length`: número de unidades de código UTF-16 (no siempre equivale a caracteres visibles).
- `contains(Pattern)`: verifica si contiene una subcadena o patrón.
- `startsWith(Pattern)`, `endsWith(Pattern)`: verifica inicio o fin.
- `indexOf(Pattern)`, `lastIndexOf(Pattern)`: posición de una subcadena.
- `toUpperCase()`, `toLowerCase()`: cambia el caso.
- `padLeft(width, [padding])`, `padRight(width, [padding])`: rellena la cadena.
- `replaceFirst`, `replaceAll`, `replaceRange`: reemplazo.
- `trimLeft()`, `trimRight()`, `trim()`: elimina espacios.
- `isEmpty`, `isNotEmpty`: verificación de vacío.
- `codeUnitAt(index)`: código UTF-16 en posición dada.
- `characters` (paquete externo): iteración correcta por grafema.

## Ejemplo práctico

```dart
void main() {
  String texto = 'Dart es genial';
  print(texto.length);           // 14
  print(texto.contains('genial')); // true
  print(texto.startsWith('Dart')); // true
  print(texto.endsWith('genial')); // true
  print(texto.indexOf('e'));       // 5
  print(texto.toUpperCase());      // DART ES GENIAL
  print(texto.padLeft(20, '*'));   // ******Dart es genial
  print(texto.isEmpty);            // false
}
```

## Ejemplo avanzado: métodos encadenados

```dart
void main() {
  var entrada = '  Dart 3.0  ';
  var resultado = entrada
      .trim()
      .toLowerCase()
      .replaceAll(' ', '-');
  print(resultado); // dart-3.0

  // Relleno con ceros para codigos
  String codigo = '123'.padLeft(8, '0');
  print(codigo); // 00000123
}
```

## Ejemplo avanzado: split y join

```dart
void main() {
  var csv = 'Ana,Luis,Sara,Marco';
  var nombres = csv.split(',');
  print(nombres);               // [Ana, Luis, Sara, Marco]

  // Filtrar y reunir
  var largos = nombres.where((n) => n.length > 3).join(' | ');
  print(largos);                // Luis | Sara | Marco
}
```

## Ejemplo avanzado: replaceFirstMapped y replaceAllMapped

```dart
void main() {
  var texto = 'hola mundo dart';

  // Capitalizar la primera letra de cada palabra
  var capitalizado = texto.replaceAllMapped(
    RegExp(r'\b\w'),
    (m) => m.group(0)!.toUpperCase(),
  );
  print(capitalizado); // Hola Mundo Dart
}
```

## Ejercicios propuestos

1. Verifica si una cadena empieza y termina con la misma letra.
2. Rellena un número con ceros a la izquierda hasta tener 8 dígitos y capitaliza cada palabra de un título.

### Soluciones

```dart
// Ejercicio 1
void main() {
  String palabra = 'arenera';
  bool palíndromo = palabra[0] == palabra[palabra.length - 1];
  print(palíndromo); // true
}

// Ejercicio 2
void main() {
  String numero = '123';
  print(numero.padLeft(8, '0')); // 00000123

  String titulo = 'dart desde cero';
  var capitalizado = titulo.replaceAllMapped(
    RegExp(r'\b\w'),
    (m) => m.group(0)!.toUpperCase(),
  );
  print(capitalizado); // Dart Desde Cero
}
```

## Buenas prácticas

- Consulta la documentación oficial (api.dart.dev/String) para descubrir más métodos.
- Usa métodos encadenados para operaciones complejas sobre strings.
- Valida con `isEmpty`/`isNotEmpty` en lugar de `length == 0`.
- Usa `replaceAllMapped` cuando el reemplazo dependa del valor encontrado.

## Errores comunes

- No validar la existencia de subcadenas antes de operar con sus índices.
- Confundir `length` con el número de caracteres visibles en strings con emojis o caracteres compuestos.
- Usar `substring` con índices basados en `length` sin considerar caracteres multibyte.
