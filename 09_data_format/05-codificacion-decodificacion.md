# 5. Codificacion y decodificacion de datos

## Introduccion

Codificar y decodificar datos es esencial para el almacenamiento, la transmision y la seguridad. Dart provee `dart:convert` con soporte nativo para UTF-8, Base64, JSON y Latin-1. Para codificaciones adicionales o cifrado, se pueden usar paquetes de pub.dev.

## Explicacion

- `utf8.encode(String)` convierte una cadena a bytes (`Uint8List`).
- `utf8.decode(List<int>)` convierte bytes a cadena.
- `base64Encode(List<int>)` y `base64Decode(String)` trabajan con Base64 estandar.
- `base64Url` es la variante URL-safe de Base64 (usa `-` y `_` en lugar de `+` y `/`).
- `jsonEncode` / `jsonDecode` estan cubiertos en el tema 1; internamente usan `dart:convert`.
- `latin1` codifica y decodifica Latin-1 (ISO-8859-1).
- Para codificacion hexadecimal no hay una funcion incorporada, pero es sencillo implementarla.

## Ejemplo practico: UTF-8 y Base64

```dart
import 'dart:convert';

void main() {
  const texto = 'Hola mundo con acento: anos';
  final bytes = utf8.encode(texto);
  print('Bytes: $bytes');

  // Base64 estandar
  final b64 = base64Encode(bytes);
  print('Base64: $b64');

  // Decodificar de vuelta
  final decodificado = utf8.decode(base64Decode(b64));
  print('Decodificado: $decodificado');
}
```

## Ejemplo: Base64 URL-safe

```dart
import 'dart:convert';

void main() {
  const datos = 'datos+con/caracteres especiales==';
  final bytes = utf8.encode(datos);

  // Base64 estandar puede incluir +, /, = que no son seguros en URLs
  final b64Estandar = base64Encode(bytes);
  print('Estandar: $b64Estandar');

  // Base64 URL-safe usa - y _ en lugar de + y /
  final b64Url = base64Url.encode(bytes);
  print('URL-safe: $b64Url');

  // Decodificar URL-safe
  final recuperado = utf8.decode(base64Url.decode(b64Url));
  print('Recuperado: $recuperado');
}
```

## Ejemplo: codificacion hexadecimal

```dart
import 'dart:convert';

String bytesAHex(List<int> bytes) =>
    bytes.map((b) => b.toRadixString(16).padLeft(2, '0')).join();

List<int> hexABytes(String hex) {
  final result = <int>[];
  for (var i = 0; i < hex.length; i += 2) {
    result.add(int.parse(hex.substring(i, i + 2), radix: 16));
  }
  return result;
}

void main() {
  const texto = 'Dart 3';
  final bytes = utf8.encode(texto);
  final hex = bytesAHex(bytes);
  print('Hex: $hex'); // 44617274203

  final recuperado = utf8.decode(hexABytes(hex));
  print('Recuperado: $recuperado'); // Dart 3
}
```

## Ejemplo: manejo de archivos binarios con dart:io

```dart
import 'dart:io';
import 'dart:convert';

void main() async {
  final archivo = File('ejemplo.txt');

  // Escribir con codificacion UTF-8
  await archivo.writeAsBytes(utf8.encode('Texto con caracteres especiales: aeiou'));

  // Leer y decodificar
  final contenido = await archivo.readAsBytes();
  print(utf8.decode(contenido));

  // Leer directamente como string (usa UTF-8 por defecto)
  final texto = await archivo.readAsString(encoding: utf8);
  print(texto);
}
```

## Ejemplo: pipeline de codecs con dart:convert

`dart:convert` permite encadenar codecs usando el operador `fuse`:

```dart
import 'dart:convert';

void main() {
  // Serializar un objeto a JSON y luego a bytes UTF-8 en un solo paso
  final codec = utf8.fuse(json);

  final objeto = {'nombre': 'Ana', 'edad': 30};
  final bytes = codec.encode(objeto);
  print(bytes);

  // Decodificar de vuelta
  final recuperado = codec.decode(bytes) as Map<String, dynamic>;
  print(recuperado['nombre']); // Ana
}
```

## Ejercicios propuestos

1. Codifica tu nombre en Base64 URL-safe y decodificalo de vuelta.
2. Escribe una funcion que convierta una lista de bytes a hexadecimal y otra que invierta el proceso.
3. Usa `utf8.fuse(json)` para serializar y deserializar un mapa a bytes en un solo paso.

### Soluciones

```dart
// Ejercicio 1
import 'dart:convert';
void main() {
  const nombre = 'Dart Developer';
  final b64 = base64Url.encode(utf8.encode(nombre));
  print('Codificado: $b64');
  print('Decodificado: ${utf8.decode(base64Url.decode(b64))}');
}

// Ejercicio 2
import 'dart:convert';
String aHex(List<int> bytes) =>
    bytes.map((b) => b.toRadixString(16).padLeft(2, '0')).join();

List<int> desdeHex(String hex) => [
      for (var i = 0; i < hex.length; i += 2)
        int.parse(hex.substring(i, i + 2), radix: 16),
    ];

void main() {
  final bytes = utf8.encode('Hola');
  final hex = aHex(bytes);
  print(hex);
  print(utf8.decode(desdeHex(hex)));
}

// Ejercicio 3
import 'dart:convert';
void main() {
  final codec = utf8.fuse(json);
  final mapa = {'clave': 'valor', 'numero': 42};
  final bytes = codec.encode(mapa);
  final recuperado = codec.decode(bytes) as Map<String, dynamic>;
  print(recuperado);
}
```

## Buenas practicas

- Usa `utf8` por defecto para texto; es el estandar en la web y APIs modernas.
- Usa `base64Url` en lugar de `base64` cuando los datos codificados se van a incluir en URLs o tokens JWT.
- Usa `utf8.fuse(json)` para pipelines de serializacion eficientes.
- Captura `FormatException` al decodificar datos externos que puedan estar corruptos o mal formados.
- Para criptografia real (hash, cifrado, firmas), usa el paquete `pointycastle` o `cryptography` de pub.dev; no implementes algoritmos propios.

## Errores comunes

- Usar `base64` estandar en URLs sin sanitizar los caracteres especiales (`+`, `/`, `=`).
- No capturar `FormatException` al decodificar datos que no son Base64 valido.
- Confundir codificacion con cifrado: Base64 es solo transformacion, no proporciona seguridad.
- Usar codificaciones incompatibles entre el emisor y el receptor (p. ej., Latin-1 vs UTF-8).
