# 12. Optimización y rendimiento en Dart

## 📚 Introducción

Optimizar el código mejora la velocidad y el uso de recursos de tus aplicaciones Dart.

## 📝 Explicación

- Usa tipos específicos y evita el uso excesivo de `dynamic`.
- Prefiere colecciones fijas si el tamaño no cambia.
- Minimiza el uso de variables globales.
- Usa algoritmos y estructuras de datos eficientes.
- Evita operaciones costosas dentro de bucles.

## 💻 Ejemplo práctico

```dart
// Uso de listas fijas para optimizar memoria
void main() {
  var lista = List.filled(1000, 0);
  for (int i = 0; i < lista.length; i++) {
    lista[i] = i * 2;
  }
  print(lista.take(10));
}

// Medición de tiempo de ejecución
import 'dart:math';
import 'dart:io';

void main() {
  var sw = Stopwatch()..start();
  var suma = 0;
  for (int i = 0; i < 1000000; i++) {
    suma += Random().nextInt(100);
  }
  sw.stop();
  print('Tiempo: ${sw.elapsedMilliseconds} ms');
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Optimiza un programa que calcule la suma de los primeros 100000 números.
2. Mide el tiempo de ejecución de una función recursiva y una iterativa.

### Soluciones

```dart
// Ejercicio 1
void main() {
  int suma = 0;
  for (int i = 1; i <= 100000; i++) {
    suma += i;
  }
  print('Suma: $suma');
}

// Ejercicio 2
import 'dart:math';
void main() {
  int fibRec(int n) => n <= 1 ? n : fibRec(n-1) + fibRec(n-2);
  int fibIter(int n) {
    int a = 0, b = 1;
    for (int i = 2; i <= n; i++) {
      int temp = a + b;
      a = b;
      b = temp;
    }
    return b;
  }
  var sw = Stopwatch()..start();
  fibRec(20);
  sw.stop();
  print('Recursivo: ${sw.elapsedMilliseconds} ms');
  sw.reset();
  sw.start();
  fibIter(20);
  sw.stop();
  print('Iterativo: ${sw.elapsedMilliseconds} ms');
}
```

## ✅ Buenas prácticas

- Mide el rendimiento antes y después de optimizar.
- Prefiere algoritmos iterativos para grandes volúmenes de datos.

## ⚠️ Errores comunes

- Optimizar prematuramente sin medir.
- Usar variables globales innecesarias.
