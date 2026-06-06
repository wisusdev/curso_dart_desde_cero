# 3. Operadores bit a bit en Dart

## 📚 Introducción

Los operadores bit a bit permiten manipular los bits individuales de los números enteros. Son útiles en programación de bajo nivel, optimización y ciertas estructuras de datos.

## 📝 Explicación

- `&` AND bit a bit
- `|` OR bit a bit
- `^` XOR bit a bit
- `~` NOT bit a bit
- `<<` Desplazamiento a la izquierda
- `>>` Desplazamiento a la derecha

## 💻 Ejemplo práctico

```dart
void main() {
  int a = 5; // 0101
  int b = 3; // 0011
  print(a & b); // 1
  print(a | b); // 7
  print(a ^ b); // 6
  print(~a);    // -6
  print(a << 1); // 10
  print(b >> 1); // 1
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Intercambia los valores de dos variables usando XOR.
2. Multiplica un número por 8 usando desplazamiento de bits.

### Soluciones

```dart
// Ejercicio 1
void main() {
  int x = 4, y = 7;
  x = x ^ y;
  y = x ^ y;
  x = x ^ y;
  print('x: $x, y: $y');
}

// Ejercicio 2
void main() {
  int n = 6;
  print(n << 3); // 48
}
```

## ✅ Buenas prácticas

- Usa operadores bit a bit solo cuando sea necesario y documenta su uso.
- Prefiere operaciones aritméticas para mayor claridad, salvo que la optimización lo requiera.

## ⚠️ Errores comunes

- Olvidar que solo funcionan con enteros.
- Confundir los operadores lógicos con los bit a bit.
