# 8. Codificación y decodificación de strings

## Introducción

Codificar y decodificar cadenas es esencial para el intercambio de datos, almacenamiento y seguridad. Dart provee soporte nativo para UTF-8, UTF-16, Base64 y Latin-1 a través de `dart:convert`.

## Explicación

- `dart:convert` provee los codecs más comunes: `utf8`, `latin1`, `base64`, `base64Url`, `ascii`, `json`.
- `utf8.encode(string)` retorna `List<int>` (bytes UTF-8).
- `utf8.decode(bytes)` convierte bytes a `String`.
- `base64.encode(bytes)` y `base64.decode(string)` para Base64.
- `String.fromCharCodes(iterable)` reconstruye un string desde códigos Unicode.
- Los strings en Dart son UTF-16 internamente; `codeUnits` da las unidades de código, `runes` da los puntos de código Unicode.

## Ejemplo práctico

```dart
import 'dart:convert';

void main() {
  String texto = 'Hola!';

  // UTF-8
  List<int> bytes = utf8.encode(texto);
  print(bytes);                       // [72, 111, 108, 97, 33]
  String decodificado = utf8.decode(bytes);
  print(decodificado);                // Hola!

  // Base64
  String b64 = base64.encode(bytes);
  print(b64);                         // SG9sYSE=
  print(utf8.decode(base64.decode(b64))); // Hola!
}
```

## Ejemplo avanzado: codificación personalizada con codeUnits

```dart
void main() {
  String original = 'Dart';

  // Obtener unidades de codigo UTF-16
  List<int> codigos = original.codeUnits;
  print(codigos); // [68, 97, 114, 116]

  // Reconstruir desde codigos
  print(String.fromCharCodes(codigos)); // Dart

  // Iterar sobre puntos de codigo Unicode (Runes)
  for (var rune in original.runes) {
    print('U+${rune.toRadixString(16).toUpperCase().padLeft(4, '0')}');
  }
}
```

## Ejemplo avanzado: URL encoding

```dart
import 'dart:convert';

void main() {
  String url = 'https://ejemplo.com/buscar?q=Dart 3.0&lang=es';

  // Uri.encodeFull preserva los delimitadores de URL
  print(Uri.encodeFull(url));
  // https://ejemplo.com/buscar?q=Dart%203.0&lang=es

  // Uri.encodeComponent codifica todo excepto los caracteres no reservados
  print(Uri.encodeComponent('Dart 3.0 & Flutter'));
  // Dart%203.0%20%26%20Flutter

  // Decodificar
  print(Uri.decodeFull('Dart%203.0'));   // Dart 3.0
}
```

## Ejemplo avanzado: cifrado simple con codeUnits

```dart
String cifrar(String texto, int desplazamiento) {
  return String.fromCharCodes(
    texto.codeUnits.map((c) => c + desplazamiento),
  );
}

String descifrar(String cifrado, int desplazamiento) {
  return String.fromCharCodes(
    cifrado.codeUnits.map((c) => c - desplazamiento),
  );
}

void main() {
  String original = 'Dart';
  String cifrado = cifrar(original, 3);
  print(cifrado);                    // Gduw
  print(descifrar(cifrado, 3));      // Dart
}
```

## Ejercicios propuestos

1. Codifica una cadena a Base64 y decodifícala.
2. Escribe una función que convierta una lista de bytes a una cadena hexadecimal y viceversa.

### Soluciones

```dart
// Ejercicio 1
import 'dart:convert';

void main() {
  String texto = 'Dart 3.0';
  String b64 = base64.encode(utf8.encode(texto));
  print(b64);                              // RGFydCAzLjA=
  print(utf8.decode(base64.decode(b64))); // Dart 3.0
}

// Ejercicio 2
import 'dart:convert';

String bytesAHex(List<int> bytes) =>
    bytes.map((b) => b.toRadixString(16).padLeft(2, '0')).join();

List<int> hexABytes(String hex) {
  var result = <int>[];
  for (var i = 0; i < hex.length; i += 2) {
    result.add(int.parse(hex.substring(i, i + 2), radix: 16));
  }
  return result;
}

void main() {
  var bytes = utf8.encode('Dart');
  var hex = bytesAHex(bytes);
  print(hex);                             // 44617274
  print(utf8.decode(hexABytes(hex)));     // Dart
}
```

## Buenas prácticas

- Usa UTF-8 para máxima compatibilidad al almacenar o transmitir texto.
- Usa `base64Url` en lugar de `base64` para datos en URLs (evita `+` y `/`).
- Documenta siempre qué codificación se usa en cada punto del sistema.
- Para URL encoding usa `Uri.encodeComponent` y `Uri.encodeFull` en lugar de implementaciones manuales.

## Errores comunes

- Olvidar decodificar antes de mostrar o procesar datos recibidos.
- Usar codificaciones incompatibles entre emisor y receptor.
- Confundir `codeUnits` (UTF-16) con `runes` (puntos de código Unicode): difieren para caracteres fuera del BMP.
