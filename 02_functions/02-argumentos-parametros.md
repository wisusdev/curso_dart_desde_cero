# 2. Argumentos y parámetros en funciones

## Introducción

Dart permite definir funciones con parámetros posicionales, nombrados y opcionales, lo que da gran flexibilidad al invocarlas. Con null safety los parámetros nombrados son no nulables por defecto y deben marcarse `required` o tener un valor por defecto.

## Explicación

- **Posicionales requeridos:** se pasan en orden, son obligatorios.
- **Posicionales opcionales:** entre corchetes `[]`, pueden tener valor por defecto.
- **Nombrados:** entre llaves `{}`, se pasan por nombre.
  - `required` marca un parámetro nombrado como obligatorio.
  - Pueden tener valor por defecto si son opcionales.

## Ejemplo de todos los tipos

```dart
void mostrarDatos(
  String nombre,           // posicional requerido
  int edad, {              // nombrado
  required String pais,    // nombrado requerido
  String ciudad = 'Desconocida', // nombrado opcional con default
}) {
  print('$nombre, $edad, $ciudad, $pais');
}

void main() {
  mostrarDatos('Ana', 30, pais: 'Espana');
  mostrarDatos('Luis', 25, pais: 'Mexico', ciudad: 'CDMX');
}
```

## Ejemplo avanzado: parámetros posicionales opcionales

```dart
void imprimirLista(List<int> numeros, [String mensaje = 'Lista:']) {
  print(mensaje);
  for (var n in numeros) {
    print(n);
  }
}

void main() {
  imprimirLista([1, 2, 3]);
  imprimirLista([4, 5, 6], 'Numeros:');
}
```

## Ejemplo avanzado: parámetros de tipo función

```dart
void ejecutar(int a, int b, {required int Function(int, int) operacion}) {
  print('Resultado: ${operacion(a, b)}');
}

void main() {
  ejecutar(10, 3, operacion: (a, b) => a + b);
  ejecutar(10, 3, operacion: (a, b) => a * b);
}
```

## Ejemplo avanzado: parámetros con tipos genéricos

```dart
T transformar<T>(T valor, T Function(T) f) => f(valor);

void main() {
  print(transformar(5, (n) => n * 2));           // 10
  print(transformar('hola', (s) => s.toUpperCase())); // HOLA
}
```

## Ejercicios propuestos

1. Crea una función que reciba nombre, edad y un parámetro requerido de país, con ciudad opcional.
2. Crea una función genérica que aplique una transformación a cada elemento de una lista.

### Soluciones

```dart
// Ejercicio 1
void datos(String nombre, int edad, {required String pais, String ciudad = 'N/A'}) {
  print('$nombre, $edad, $ciudad, $pais');
}

void main() {
  datos('Ana', 30, pais: 'Espana');
  datos('Luis', 25, pais: 'Mexico', ciudad: 'Guadalajara');
}

// Ejercicio 2
List<R> transformarLista<T, R>(List<T> lista, R Function(T) f) =>
    lista.map(f).toList();

void main() {
  print(transformarLista([1, 2, 3], (n) => n * n));     // [1, 4, 9]
  print(transformarLista(['a', 'b'], (s) => s.toUpperCase())); // [A, B]
}
```

## Buenas prácticas

- Usa parámetros nombrados para funciones con muchos argumentos: mejora la legibilidad en el lugar de llamada.
- Marca con `required` los parámetros nombrados que no tienen un valor por defecto sensato.
- Da valores por defecto a los parámetros opcionales para evitar null checks innecesarios.
- Prefiere parámetros nombrados sobre posicionales cuando hay más de dos argumentos.

## Errores comunes

- Olvidar `required` en parámetros nombrados obligatorios (el compilador lo detecta).
- Confundir el orden de los parámetros posicionales.
- Usar tipos nulables (`String?`) en parámetros que siempre deben tener valor; usa `required` en su lugar.
