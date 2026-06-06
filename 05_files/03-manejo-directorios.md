# 3. Manejo de directorios

## 📚 Introducción

Dart permite crear, listar y eliminar directorios usando la clase `Directory` de la librería `dart:io`.

## 📝 Explicación

- Métodos principales: `create`, `list`, `delete`.
- Se pueden crear directorios recursivamente.

## 💻 Ejemplo práctico

```dart
import 'dart:io';
void main() async {
  var dir = Directory('nueva_carpeta');
  await dir.create();
  print('Directorio creado');

  await for (var entidad in dir.list()) {
    print(entidad.path);
  }
  await dir.delete(recursive: true);
  print('Directorio eliminado');
}
```

## Ejemplo avanzado: listar archivos de un directorio

```dart
import 'dart:io';
void main() async {
  var dir = Directory('.');
  await for (var entidad in dir.list(recursive: true)) {
    if (entidad is File) print(entidad.path);
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea un directorio y dentro de él un archivo de texto.
2. Lista todos los archivos `.dart` de un directorio.

### Soluciones

```dart
// Ejercicio 1
import 'dart:io';
void main() async {
  var dir = Directory('proyecto');
  await dir.create();
  var archivo = File('proyecto/info.txt');
  await archivo.writeAsString('Información');
}

// Ejercicio 2
import 'dart:io';
void main() async {
  var dir = Directory('.');
  await for (var entidad in dir.list()) {
    if (entidad is File && entidad.path.endsWith('.dart')) {
      print(entidad.path);
    }
  }
}
```

## ✅ Buenas prácticas

- Usa rutas relativas para portabilidad.
- Elimina directorios solo si es necesario.

## ⚠️ Errores comunes

- Eliminar directorios por error.
- No manejar excepciones al crear/eliminar directorios.
