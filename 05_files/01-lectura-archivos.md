# 1. Lectura de archivos en Dart

## Introducción

Leer archivos es fundamental para procesar datos almacenados en disco. Dart ofrece varias formas de leer archivos de texto y binarios usando la librería `dart:io`.

## Explicación

- Usa la clase `File` de `dart:io` para acceder a archivos.
- Métodos principales: `readAsString`, `readAsLines`, `readAsBytes`.
- Las operaciones de lectura pueden ser síncronas o asíncronas.

## Ejemplo práctico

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

## ‍ Ejercicios propuestos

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

## Lectura en streaming para archivos grandes

Para archivos grandes, leer todo en memoria puede ser costoso. Usa `openRead()` que devuelve un `Stream<List<int>>`:

```dart
import 'dart:io';
import 'dart:convert';

Future<void> procesarLineas(String ruta) async {
  final archivo = File(ruta);
  await archivo
      .openRead()
      .transform(utf8.decoder)
      .transform(const LineSplitter())
      .forEach(print);
}
```

## Verificar existencia antes de leer

```dart
import 'dart:io';

Future<String?> leerSiExiste(String ruta) async {
  final archivo = File(ruta);
  if (!await archivo.exists()) return null;
  return archivo.readAsString();
}
```

## Buenas prácticas

- Usa operaciones asíncronas para no bloquear la ejecución.
- Maneja excepciones al leer archivos.
- Usa streams (`openRead`) para archivos grandes en lugar de `readAsBytes`.
- Verifica la existencia del archivo antes de leerlo para evitar `FileSystemException`.
- `dart:io` solo está disponible en plataformas nativas (no en web); usa `package:http` o APIs del navegador en contextos web.

## Errores comunes

- Olvidar el manejo de errores con `try/catch`.
- Leer archivos grandes de forma síncrona bloqueando el hilo principal.
- Asumir que `dart:io` está disponible en Flutter Web.
