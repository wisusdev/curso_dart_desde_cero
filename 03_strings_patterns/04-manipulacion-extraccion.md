# 4. Manipulación y extracción de cadenas

## 📚 Introducción

Dart ofrece múltiples métodos para manipular y extraer partes de una cadena, como `substring`, `split`, `replaceAll`, entre otros.

## 📝 Explicación

- `substring(inicio, [fin])`: extrae una subcadena.
- `split(separador)`: divide la cadena en una lista.
- `replaceAll(viejo, nuevo)`: reemplaza todas las ocurrencias.
- `trim()`, `trimLeft()`, `trimRight()`: eliminan espacios.

## 💻 Ejemplo práctico

```dart
void main() {
  String texto = '  Hola, mundo  ';
  print(texto.trim()); // 'Hola, mundo'
  print(texto.substring(2, 6)); // 'Hola'
  print(texto.split(',')); // ['  Hola', ' mundo  ']
  print(texto.replaceAll('o', '0'));
}
```

## Ejemplo avanzado

```dart
void main() {
  String datos = 'nombre:Ana;edad:30;ciudad:Madrid';
  var partes = datos.split(';');
  for (var parte in partes) {
    var kv = parte.split(':');
    print('${kv[0]} => ${kv[1]}');
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Extrae el dominio de un correo electrónico usando `split`.
2. Reemplaza todos los espacios por guiones bajos en una cadena.

### Soluciones

```dart
// Ejercicio 1
String correo = 'ana@mail.com';
print(correo.split('@')[1]);

// Ejercicio 2
String frase = 'Hola mundo Dart';
print(frase.replaceAll(' ', '_'));
```

## ✅ Buenas prácticas

- Usa los métodos de String en vez de manipulación manual.
- Documenta el propósito de la manipulación.

## ⚠️ Errores comunes

- Índices fuera de rango en `substring`.
- No eliminar espacios innecesarios.
