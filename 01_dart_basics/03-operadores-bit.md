# 3. Operadores bit a bit en Dart

## Introducción

Los operadores bit a bit permiten manipular los bits individuales de los números enteros. Son útiles en programación de bajo nivel, optimización y ciertas estructuras de datos. Dart 3.x añade el operador `>>>` (unsigned right shift).

## Explicación

- `&` AND bit a bit
- `|` OR bit a bit
- `^` XOR bit a bit
- `~` NOT bit a bit (complemento a uno)
- `<<` Desplazamiento a la izquierda (signed)
- `>>` Desplazamiento a la derecha (signed, preserva el signo)
- `>>>` Desplazamiento a la derecha sin signo (unsigned, Dart 3.x): rellena con ceros desde la izquierda independientemente del signo

## Ejemplo práctico

```dart
void main() {
  int a = 5; // 0101
  int b = 3; // 0011
  print(a & b);  // 1  (0001)
  print(a | b);  // 7  (0111)
  print(a ^ b);  // 6  (0110)
  print(~a);     // -6
  print(a << 1); // 10 (1010)
  print(b >> 1); // 1  (0001)
}
```

## Ejemplo avanzado: unsigned right shift

```dart
void main() {
  int negativo = -1;
  // >> preserva el signo (signed shift)
  print(negativo >> 1);  // -1

  // >>> desplaza sin signo (unsigned shift), Dart 3.x
  print(negativo >>> 1); // 9223372036854775807
}
```

## Ejemplo avanzado: máscaras de bits

```dart
void main() {
  int flags = 0; // sin permisos
  const int leer    = 1 << 0; // bit 0
  const int escribir = 1 << 1; // bit 1
  const int ejecutar = 1 << 2; // bit 2

  // Activar permisos de lectura y escritura
  flags |= leer | escribir;
  print(flags); // 3 (011)

  // Verificar permiso de ejecucion
  print((flags & ejecutar) != 0); // false

  // Eliminar permiso de escritura
  flags &= ~escribir;
  print(flags); // 1 (001)
}
```

## Ejercicios propuestos

1. Intercambia los valores de dos variables usando XOR.
2. Multiplica un número por 8 usando desplazamiento de bits.
3. Usa `>>>` para desplazar un número negativo y observa la diferencia con `>>`.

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

// Ejercicio 3
void main() {
  int n = -8;
  print(n >> 1);  // -4 (signed)
  print(n >>> 1); // 9223372036854775804 (unsigned)
}
```

## Buenas prácticas

- Usa operadores bit a bit solo cuando sea necesario y documenta su uso.
- Prefiere operaciones aritméticas para mayor claridad, salvo que la optimización lo requiera.
- Usa `>>>` cuando necesites desplazamiento sin signo y trabajes con valores de bits sin importar el signo.

## Errores comunes

- Olvidar que solo funcionan con enteros.
- Confundir los operadores lógicos (`&&`, `||`) con los bit a bit (`&`, `|`).
- Asumir que `>>` y `>>>` son equivalentes con valores negativos.
