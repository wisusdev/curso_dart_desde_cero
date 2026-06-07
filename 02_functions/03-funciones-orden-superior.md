# 3. Funciones de orden superior en Dart

## Introducción

Una función de orden superior es aquella que recibe una función como parámetro o retorna una función. Esto permite patrones funcionales, mayor reutilización y código más expresivo. En Dart, las funciones son objetos de primera clase.

## Explicación

- Las funciones pueden pasarse como argumentos y retornarse desde otras funciones.
- Los métodos de colecciones (`map`, `where`, `reduce`, `fold`) son ejemplos de funciones de orden superior.
- Combinar funciones de orden superior con `typedef` mejora la legibilidad.

## Ejemplo práctico

```dart
void operar(int a, int b, int Function(int, int) operacion) {
  print('Resultado: ${operacion(a, b)}');
}

int sumar(int x, int y) => x + y;
int multiplicar(int x, int y) => x * y;

void main() {
  operar(3, 4, sumar);
  operar(3, 4, multiplicar);
}
```

## Ejemplo avanzado: función que retorna función

```dart
int Function(int) crearMultiplicador(int factor) {
  return (int x) => x * factor;
}

void main() {
  var porDos = crearMultiplicador(2);
  var porDiez = crearMultiplicador(10);
  print(porDos(5));   // 10
  print(porDiez(5));  // 50
}
```

## Ejemplo avanzado: composición de funciones

```dart
T Function(S) componer<S, T, U>(T Function(U) f, U Function(S) g) {
  return (S x) => f(g(x));
}

void main() {
  var doble = (int n) => n * 2;
  var incrementar = (int n) => n + 1;

  var dobleDeIncremento = componer(doble, incrementar);
  print(dobleDeIncremento(3)); // (3+1)*2 = 8
}
```

## Ejemplo avanzado: currying

```dart
int Function(int) sumarN(int n) => (int x) => x + n;

void main() {
  var sumar5 = sumarN(5);
  var sumar10 = sumarN(10);

  var numeros = [1, 2, 3, 4];
  print(numeros.map(sumar5).toList());  // [6, 7, 8, 9]
  print(numeros.map(sumar10).toList()); // [11, 12, 13, 14]
}
```

## Ejemplo avanzado: memoización

```dart
Map<int, int> Function(int) memoizar(int Function(int) f) {
  final cache = <int, int>{};
  return (int n) {
    return cache.putIfAbsent(n, () => f(n)) as Map<int, int> Function(int);
  };
}

// Version practica de memoizacion para Fibonacci
int Function(int) memoFib() {
  final cache = <int, int>{};
  late int Function(int) fib;
  fib = (int n) => cache.putIfAbsent(n, () => n <= 1 ? n : fib(n - 1) + fib(n - 2));
  return fib;
}

void main() {
  final fib = memoFib();
  print(fib(40)); // rapido gracias a la cache
}
```

## Ejercicios propuestos

1. Escribe una función que reciba una lista y una función, y aplique esa función a cada elemento imprimiendo el resultado.
2. Escribe una función que retorne otra función que sume un número fijo a cualquier entero.

### Soluciones

```dart
// Ejercicio 1
void aplicar(List<int> lista, void Function(int) f) {
  for (var n in lista) {
    f(n);
  }
}

void main() {
  aplicar([1, 2, 3], (n) => print(n * n));
}

// Ejercicio 2
int Function(int) sumarFijo(int fijo) => (int x) => x + fijo;

void main() {
  var sumar3 = sumarFijo(3);
  print(sumar3(7));  // 10
  print(sumar3(10)); // 13
}
```

## Buenas prácticas

- Usa funciones de orden superior para evitar código repetido.
- Documenta bien las funciones que reciben otras funciones; usa `typedef` para nombrar los tipos.
- Prefiere el estilo funcional (`map`, `where`, `fold`) sobre bucles imperativos cuando sea más claro.

## Errores comunes

- Olvidar el tipo de la función parámetro (usar `Function` genérico en lugar del tipo específico).
- No retornar la función correctamente desde una función generadora.
- Confundir un tear-off con una invocación: `lista.map(f)` vs `lista.map(f())`.
