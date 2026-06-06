# 5. Estructuras de control en Dart

## 📚 Introducción

Las estructuras de control permiten modificar el flujo de ejecución de un programa: condicionales, bucles y control de errores.

## 📝 Explicación

### Condicionales
- `if`, `else if`, `else`
- `switch`, `case`, `default`

### Bucles
- `for`, `while`, `do-while`
- Bucles sobre colecciones: `for-in`

### Control de errores
- `try`, `catch`, `finally`, `throw`

## 💻 Ejemplo práctico

```dart
void main() {
  int edad = 18;
  if (edad >= 18) {
    print('Mayor de edad');
  } else {
    print('Menor de edad');
  }

  for (int i = 0; i < 3; i++) {
    print('Iteración $i');
  }

  var lista = [1, 2, 3];
  for (var n in lista) {
    print(n);
  }

  try {
    int x = int.parse('abc');
  } catch (e) {
    print('Error: $e');
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Escribe un programa que imprima los números del 1 al 10 usando un bucle.
2. Escribe un programa que pida un número y diga si es positivo, negativo o cero.

### Soluciones

```dart
// Ejercicio 1
void main() {
  for (int i = 1; i <= 10; i++) {
    print(i);
  }
}

// Ejercicio 2
import 'dart:io';
void main() {
  print('Introduce un número:');
  int n = int.parse(stdin.readLineSync()!);
  if (n > 0) {
    print('Positivo');
  } else if (n < 0) {
    print('Negativo');
  } else {
    print('Cero');
  }
}
```

## ✅ Buenas prácticas

- Usa bloques `{}` incluso para instrucciones simples.
- Maneja siempre las excepciones posibles.

## ⚠️ Errores comunes

- Olvidar el `break` en los `case` de un `switch`.
- Bucle infinito por condiciones incorrectas.
