# 5. Codificación y decodificación de datos

## 📚 Introducción

Codificar y decodificar datos es esencial para el almacenamiento, transmisión y seguridad. Dart soporta varios formatos: base64, utf8, json, xml, etc.

## 📝 Explicación

- Usa `dart:convert` para codificar/decodificar base64 y utf8.
- Codificación transforma datos a un formato seguro para transmisión.
- Decodificación recupera los datos originales.

## 💻 Ejemplo práctico: base64 y utf8

```dart
import 'dart:convert';

void main() {
  String texto = 'Hola mundo';
  String b64 = base64Encode(utf8.encode(texto));
  print(b64); // SG9sYSBtdW5kbw==

  String decodificado = utf8.decode(base64Decode(b64));
  print(decodificado); // Hola mundo
}
```

## Ejemplo avanzado: codificación personalizada

```dart
String codificarHex(List<int> bytes) => bytes.map((b) => b.toRadixString(16).padLeft(2, '0')).join();

void main() {
  var bytes = utf8.encode('Dart');
  print(codificarHex(bytes)); // 44617274
}
```

## Ejemplo avanzado: manejo de archivos binarios

```dart
import 'dart:io';
import 'dart:convert';

void main() async {
  var archivo = File('ejemplo.txt');
  await archivo.writeAsBytes(utf8.encode('Texto binario'));
  var contenido = await archivo.readAsBytes();
  print(utf8.decode(contenido));
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Codifica una cadena a base64 y decodifícala.
2. Escribe una función que convierta una lista de bytes a hexadecimal.

### Soluciones

```dart
// Ejercicio 1
import 'dart:convert';
void main() {
  String s = 'Dart';
  String b64 = base64Encode(utf8.encode(s));
  print(b64);
  print(utf8.decode(base64Decode(b64)));
}

// Ejercicio 2
String aHex(List<int> bytes) => bytes.map((b) => b.toRadixString(16)).join();
```

## ✅ Buenas prácticas

- Usa codificación estándar para interoperabilidad.
- Valida los datos antes de decodificar.

## ⚠️ Errores comunes

- No manejar excepciones de codificación.
- Usar codificaciones incompatibles entre sistemas.
