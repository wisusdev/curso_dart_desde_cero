# 7. Namespaces y organización del código en Dart

## 📚 Introducción

Dart permite organizar el código en librerías y partes, facilitando la reutilización y el mantenimiento.

## 📝 Explicación

### Librerías
- Cada archivo Dart es una librería.
- Se pueden importar librerías con `import`.
- Alias de librería con `as`.
- Exportar solo lo necesario con `show` y `hide`.

### Partes
- Permiten dividir una librería en varios archivos.
- Se usa `part` y `part of`.

## 💻 Ejemplo práctico

**main.dart**
```dart
import 'utilidades.dart' as util;

void main() {
  util.saludar('Mundo');
}
```

**utilidades.dart**
```dart
void saludar(String nombre) {
  print('Hola, $nombre!');
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea una librería con una función que calcule el área de un círculo.
2. Divide una librería en dos archivos usando `part` y `part of`.

### Soluciones

**area.dart**
```dart
double areaCirculo(double radio) => 3.1416 * radio * radio;
```

**main.dart**
```dart
import 'area.dart';
void main() {
  print(areaCirculo(2));
}
```

**principal.dart**
```dart
part 'secundaria.dart';
void main() {
  mensaje();
}
```

**secundaria.dart**
```dart
part of 'principal.dart';
void mensaje() => print('Parte secundaria');
```

## ✅ Buenas prácticas

- Usa alias para evitar conflictos de nombres.
- Exporta solo lo necesario.

## ⚠️ Errores comunes

- Olvidar actualizar las rutas de importación.
- Usar `part` entre librerías independientes.
