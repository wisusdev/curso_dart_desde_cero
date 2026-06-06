# 4. Streams de entrada y salida

## 📚 Introducción

Los streams permiten procesar datos de entrada y salida de manera asíncrona y eficiente, especialmente útil para archivos grandes o flujos continuos.

## 📝 Explicación

- Usa `openRead` y `openWrite` de la clase `File` para trabajar con streams.
- Los streams pueden ser escuchados con `listen`.

## 💻 Ejemplo práctico

```dart
import 'dart:io';
void main() async {
  var archivo = File('grande.txt');
  var stream = archivo.openRead();
  await for (var datos in stream.transform(SystemEncoding().decoder)) {
    print(datos);
  }
}
```

## Ejemplo avanzado: escribir en un archivo usando streams

```dart
import 'dart:io';
void main() async {
  var archivo = File('salida.txt');
  var sink = archivo.openWrite();
  sink.write('Línea 1\n');
  sink.write('Línea 2\n');
  await sink.flush();
  await sink.close();
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Lee un archivo línea por línea usando streams.
2. Escribe varias líneas en un archivo usando un sink.

### Soluciones

```dart
// Ejercicio 1
import 'dart:io';
void main() async {
  var archivo = File('datos.txt');
  var stream = archivo.openRead();
  await for (var linea in stream.transform(SystemEncoding().decoder).transform(LineSplitter())) {
    print(linea);
  }
}

// Ejercicio 2
import 'dart:io';
void main() async {
  var archivo = File('output.txt');
  var sink = archivo.openWrite();
  for (var i = 0; i < 5; i++) {
    sink.writeln('Línea $i');
  }
  await sink.flush();
  await sink.close();
}
```

## ✅ Buenas prácticas

- Usa streams para archivos grandes o flujos continuos.
- Cierra siempre los sinks después de escribir.

## ⚠️ Errores comunes

- No cerrar el sink después de escribir.
- No manejar errores en streams.
