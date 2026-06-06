# 1. Lectura de archivos en Dart

## 📚 Introducción

Leer archivos es fundamental para procesar datos almacenados en disco. Dart ofrece varias formas de leer archivos de texto y binarios usando la librería `dart:io`.

## 📝 Explicación

- Usa la clase `File` de `dart:io` para acceder a archivos.
- Métodos principales: `readAsString`, `readAsLines`, `readAsBytes`.
- Las operaciones de lectura pueden ser síncronas o asíncronas.

## 💻 Ejemplo práctico

```dart
import 'dart:io';

void main() async {
  var archivo = File('datos.txt');
  String contenido = await archivo.readAsString();
  print(contenido);

  List<String> lineas = await archivo.readAsLines();
  print(lineas);
}
```

## Ejemplo avanzado: manejo de errores y archivos binarios

```dart
import 'dart:io';
void main() async {
  try {
    var archivo = File('imagen.png');
    List<int> bytes = await archivo.readAsBytes();
    print('Tamaño: ${bytes.length} bytes');
  } catch (e) {
    print('Error al leer archivo: $e');
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Lee un archivo de texto y muestra solo las líneas que contienen la palabra "Dart".
2. Lee un archivo binario y muestra su tamaño en bytes.

### Soluciones

```dart
// Ejercicio 1
import 'dart:io';
void main() async {
  var archivo = File('ejemplo.txt');
  var lineas = await archivo.readAsLines();
  for (var l in lineas) {
    if (l.contains('Dart')) print(l);
  }
}

// Ejercicio 2
import 'dart:io';
void main() async {
  var archivo = File('foto.jpg');
  var bytes = await archivo.readAsBytes();
  print('Tamaño: ${bytes.length} bytes');
}
```

## ✅ Buenas prácticas

- Usa operaciones asíncronas para no bloquear la ejecución.
- Maneja excepciones al leer archivos.

## ⚠️ Errores comunes

- Olvidar el manejo de errores.
- Leer archivos grandes de forma síncrona.
