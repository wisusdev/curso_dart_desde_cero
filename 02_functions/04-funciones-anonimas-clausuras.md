# 4. Funciones anónimas y clausuras en Dart

## Introducción

Las funciones anónimas (lambdas) son funciones sin nombre, útiles para operaciones rápidas y en línea. Una clausura es una función que captura y recuerda las variables de su entorno léxico, incluso después de que ese entorno haya salido de ámbito.

## Explicación

- Sintaxis de función anónima:
  ```dart
  (parametros) { cuerpo }
  (parametros) => expresion  // flecha para una sola expresion
  ```
- Las clausuras capturan variables por referencia, no por valor.
- Son fundamentales para callbacks, event handlers y programación funcional.

## Ejemplo práctico

```dart
void main() {
  var lista = [1, 2, 3];
  lista.forEach((n) {
    print('Numero: $n');
  });

  // Clausura: captura la variable c
  Function crearContador() {
    int c = 0;
    return () {
      c++;
      print('Contador: $c');
    };
  }

  var inc = crearContador();
  inc(); // 1
  inc(); // 2
  inc(); // 3
}
```

## Ejemplo avanzado: uso en colecciones

```dart
void main() {
  var nombres = ['Ana', 'Luis', 'Sara'];

  var mayusculas = nombres.map((n) => n.toUpperCase()).toList();
  print(mayusculas); // [ANA, LUIS, SARA]

  var largos = nombres.where((n) => n.length > 3).toList();
  print(largos); // [Luis, Sara]

  var concatenado = nombres.fold('', (prev, n) => prev.isEmpty ? n : '$prev, $n');
  print(concatenado); // Ana, Luis, Sara
}
```

## Ejemplo avanzado: clausuras que comparten estado

```dart
void main() {
  int contador = 0;

  var incrementar = () => contador++;
  var decrementar = () => contador--;
  var obtener = () => contador;

  incrementar();
  incrementar();
  incrementar();
  decrementar();
  print(obtener()); // 2 — las tres clausuras comparten la misma variable
}
```

## Ejemplo avanzado: clausura en bucle (captura por referencia)

```dart
void main() {
  // Correcto: cada iteracion tiene su propia variable i gracias al for
  var funciones = <int Function()>[];
  for (var i = 0; i < 3; i++) {
    funciones.add(() => i);
  }
  // En Dart, el for crea una nueva variable en cada iteracion
  print(funciones[0]()); // 0
  print(funciones[1]()); // 1
  print(funciones[2]()); // 2
}
```

## Ejercicios propuestos

1. Usa una función anónima para filtrar los números pares de una lista.
2. Crea una clausura que acumule la suma de los valores que recibe y retorne el acumulado.

### Soluciones

```dart
// Ejercicio 1
void main() {
  var lista = [1, 2, 3, 4, 5, 6];
  var pares = lista.where((n) => n % 2 == 0).toList();
  print(pares); // [2, 4, 6]
}

// Ejercicio 2
int Function(int) crearAcumulador() {
  int suma = 0;
  return (int x) {
    suma += x;
    return suma;
  };
}

void main() {
  var acum = crearAcumulador();
  print(acum(5));  // 5
  print(acum(3));  // 8
  print(acum(10)); // 18
}
```

## Buenas prácticas

- Usa funciones anónimas para operaciones cortas en línea.
- Extrae funciones anónimas largas a funciones con nombre para mejorar la legibilidad y el testeo.
- No abuses de las clausuras con estado mutable; prefiere clases cuando el estado se vuelve complejo.

## Errores comunes

- Olvidar que la clausura captura la variable, no su valor en el momento de creación.
- Usar funciones anónimas muy largas que dificultan la lectura.
- Crear clausuras dentro de bucles sin entender qué variable capturan.
