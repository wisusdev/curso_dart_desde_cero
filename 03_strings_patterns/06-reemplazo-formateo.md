# 6. Reemplazo y formateo de strings

## 📚 Introducción

El reemplazo y formateo de cadenas es esencial para limpiar, transformar y mostrar información textual de manera flexible.

## 📝 Explicación

- `replaceAll`, `replaceFirst`, `replaceRange` permiten modificar partes de una cadena.
- Para formateo avanzado, se puede usar interpolación y el paquete `intl`.

## 💻 Ejemplo práctico

```dart
void main() {
  String texto = 'Dart es divertido';
  print(texto.replaceAll(' ', '-'));
  print(texto.replaceFirst('divertido', 'potente'));
  print(texto.replaceRange(0, 4, 'Flutter'));
}
```

## Ejemplo avanzado: formateo con intl

```dart
import 'package:intl/intl.dart';
void main() {
  var ahora = DateTime.now();
  var formato = DateFormat('dd/MM/yyyy');
  print(formato.format(ahora));
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Reemplaza todas las vocales de una cadena por asteriscos.
2. Formatea una fecha en el formato "año-mes-día".

### Soluciones

```dart
// Ejercicio 1
String texto = 'Dart es genial';
print(texto.replaceAll(RegExp(r'[aeiou]'), '*'));

// Ejercicio 2
import 'package:intl/intl.dart';
void main() {
  var fecha = DateTime(2025, 8, 11);
  var formato = DateFormat('yyyy-MM-dd');
  print(formato.format(fecha));
}
```

## ✅ Buenas prácticas

- Usa expresiones regulares para reemplazos complejos.
- Prefiere interpolación para formateo simple.

## ⚠️ Errores comunes

- No escapar caracteres especiales en expresiones regulares.
- Usar formateo manual en vez de paquetes especializados.
