# 2. Escritura de archivos en Dart

## 📚 Introducción

Escribir archivos permite guardar información generada por el programa. Dart facilita la escritura de archivos de texto y binarios usando la librería `dart:io`.

## 📝 Explicación

- Usa la clase `File` y métodos como `writeAsString`, `writeAsBytes`.
- Puedes sobrescribir o agregar contenido usando el parámetro `mode`.

## 💻 Ejemplo práctico

```dart
import 'dart:io';
void main() async {
  var archivo = File('salida.txt');
  await archivo.writeAsString('¡Hola, Dart!');
  await archivo.writeAsString('\nNueva línea', mode: FileMode.append);
}
```

## Ejemplo avanzado: escritura binaria y manejo de errores

```dart
import 'dart:io';
void main() async {
  try {
    var archivo = File('datos.bin');
    await archivo.writeAsBytes([1, 2, 3, 4]);
  } catch (e) {
    print('Error al escribir archivo: $e');
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Escribe una lista de nombres en un archivo, cada uno en una línea.
2. Agrega texto a un archivo existente sin sobrescribirlo.

### Soluciones

```dart
// Ejercicio 1
import 'dart:io';
void main() async {
  var archivo = File('nombres.txt');
  var nombres = ['Ana', 'Luis', 'Sara'];
  await archivo.writeAsString(nombres.join('\n'));
}

// Ejercicio 2
import 'dart:io';
void main() async {
  var archivo = File('log.txt');
  await archivo.writeAsString('Nueva entrada\n', mode: FileMode.append);
}
```

## ✅ Buenas prácticas

- Usa `FileMode.append` para no sobrescribir archivos.
- Maneja errores al escribir archivos.

## ⚠️ Errores comunes

- Sobrescribir archivos por error.
- No cerrar archivos en operaciones complejas.
