# 12. Optimización y rendimiento en Dart

## Introducción

Optimizar el código mejora la velocidad y el uso de recursos de tus aplicaciones Dart. Dart ofrece compilación AOT (Ahead-of-Time) para producción y JIT (Just-in-Time) para desarrollo, lo que permite un rendimiento nativo en apps compiladas.

## Explicación

- Usa tipos específicos y evita el uso excesivo de `dynamic`.
- Prefiere `const` para objetos inmutables conocidos en tiempo de compilación.
- Usa colecciones tipadas (`List<int>` en lugar de `List<dynamic>`).
- Minimiza el uso de variables globales.
- Usa algoritmos y estructuras de datos eficientes.
- Evita operaciones costosas dentro de bucles.
- Para tareas CPU-intensivas, usa `Isolate` para no bloquear el event loop.
- Herramienta `dart compile exe` genera binarios nativos optimizados con compilación AOT.

## Ejemplo práctico: listas fijas y medición de tiempo

```dart
void main() {
  // Lista de tamano fijo es mas eficiente en memoria
  var lista = List.filled(1000, 0);
  for (int i = 0; i < lista.length; i++) {
    lista[i] = i * 2;
  }
  print(lista.take(5).toList());

  // Medicion de tiempo
  var sw = Stopwatch()..start();
  var suma = 0;
  for (int i = 0; i < 1000000; i++) {
    suma += i;
  }
  sw.stop();
  print('Suma: $suma en ${sw.elapsedMilliseconds} ms');
}
```

## Ejemplo avanzado: const vs new

```dart
class Config {
  final String host;
  final int port;
  const Config(this.host, this.port);
}

void main() {
  // Cada llamada a new Config() crea un objeto nuevo en el heap
  // const Config() siempre devuelve la misma instancia canonicalizada
  final a = const Config('localhost', 8080);
  final b = const Config('localhost', 8080);
  print(identical(a, b)); // true: misma instancia
}
```

## Ejemplo avanzado: Isolates para tareas CPU-intensivas

```dart
import 'dart:isolate';

int calcularFibonacci(int n) {
  if (n <= 1) return n;
  return calcularFibonacci(n - 1) + calcularFibonacci(n - 2);
}

void main() async {
  // Ejecutar en un Isolate separado para no bloquear el event loop
  final resultado = await Isolate.run(() => calcularFibonacci(35));
  print('Fibonacci(35) = $resultado');
}
```

## Ejemplo avanzado: evitar allocations innecesarias en bucles

```dart
void main() {
  final numeros = List.generate(100000, (i) => i);

  // Menos eficiente: crea un nuevo objeto String en cada iteracion
  // for (var n in numeros) { print('Numero: ' + n.toString()); }

  // Mas eficiente: usa StringBuffer para concatenaciones multiples
  var sb = StringBuffer();
  for (var n in numeros.take(10)) {
    sb.writeln('Numero: $n');
  }
  print(sb.toString());
}
```

## Ejercicios propuestos

1. Optimiza un programa que calcule la suma de los primeros 100000 números.
2. Compara el tiempo de ejecución de Fibonacci recursivo vs iterativo.

### Soluciones

```dart
// Ejercicio 1
void main() {
  // Formula de Gauss: O(1) en lugar de O(n)
  const int n = 100000;
  final suma = n * (n + 1) ~/ 2;
  print('Suma: $suma');
}

// Ejercicio 2
int fibRec(int n) => n <= 1 ? n : fibRec(n - 1) + fibRec(n - 2);

int fibIter(int n) {
  if (n <= 1) return n;
  int a = 0, b = 1;
  for (int i = 2; i <= n; i++) {
    final temp = a + b;
    a = b;
    b = temp;
  }
  return b;
}

void main() {
  var sw = Stopwatch()..start();
  fibRec(30);
  sw.stop();
  print('Recursivo: ${sw.elapsedMilliseconds} ms');

  sw.reset();
  sw.start();
  fibIter(30);
  sw.stop();
  print('Iterativo: ${sw.elapsedMilliseconds} ms');
}
```

## Buenas prácticas

- Mide el rendimiento antes y después de optimizar (no optimices a ciegas).
- Usa `dart compile exe` para generar binarios optimizados en producción.
- Prefiere algoritmos iterativos sobre recursivos para grandes volúmenes de datos.
- Usa `Isolate.run()` para operaciones computacionalmente costosas.
- Usa `StringBuffer` para construir cadenas largas en un bucle.
- Activa `dart analyze` con reglas de linting para detectar patrones ineficientes.

## Errores comunes

- Optimizar prematuramente sin medir primero con `Stopwatch` o DevTools.
- Usar variables globales innecesarias que impiden la optimización del compilador.
- Bloquear el event loop con cálculos pesados sin usar Isolates.
- Crear objetos temporales dentro de bucles de alta frecuencia.
