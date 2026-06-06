# 8. Codificación y decodificación de strings

## 📚 Introducción

Codificar y decodificar cadenas es esencial para el intercambio de datos, especialmente en redes y almacenamiento.

## 📝 Explicación

- Dart soporta UTF-8 y otras codificaciones.
- Usa las clases `utf8`, `base64` del paquete `dart:convert`.

## 💻 Ejemplo práctico

```dart
import 'dart:convert';
void main() {
  String texto = '¡Hola!';
  List<int> bytes = utf8.encode(texto);
  print(bytes);
  String decodificado = utf8.decode(bytes);
  print(decodificado);

  String base64Str = base64.encode(bytes);
  print(base64Str);
  print(utf8.decode(base64.decode(base64Str)));
}
```

## Ejemplo avanzado: codificación personalizada

```dart
String cifrar(String texto) {
  return texto.codeUnits.map((c) => c + 1).join('-');
}
String descifrar(String codificado) {
  return String.fromCharCodes(codificado.split('-').map((s) => int.parse(s) - 1));
}
void main() {
  String original = 'Dart';
  String cifrado = cifrar(original);
  print(cifrado);
  print(descifrar(cifrado));
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Codifica una cadena a base64 y decodifícala.
2. Convierte una cadena a una lista de códigos Unicode y recupérala.

### Soluciones

```dart
// Ejercicio 1
import 'dart:convert';
String texto = 'Dart';
String b64 = base64.encode(utf8.encode(texto));
print(b64);
print(utf8.decode(base64.decode(b64)));

// Ejercicio 2
String palabra = 'Hola';
List<int> codigos = palabra.codeUnits;
print(codigos);
print(String.fromCharCodes(codigos));
```

## ✅ Buenas prácticas

- Usa UTF-8 para máxima compatibilidad.
- Documenta el propósito de la codificación.

## ⚠️ Errores comunes

- Olvidar decodificar antes de mostrar datos.
- Usar codificaciones incompatibles.
