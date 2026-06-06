# 4. Funciones anónimas y clausuras en Dart

## 📚 Introducción

Las funciones anónimas (lambdas) son funciones sin nombre, útiles para operaciones rápidas. Una clausura es una función que captura variables de su entorno.

## 📝 Explicación

- Sintaxis de función anónima:
  ```dart
  (parámetros) {
    // cuerpo
  }
  ```
- Clausura: función que accede a variables externas.

## 💻 Ejemplo práctico

```dart
void main() {
  var lista = [1, 2, 3];
  lista.forEach((n) {
    print('Número: $n');
  });

  Function contador() {
    int c = 0;
    return () {
      c++;
      print('Contador: $c');
    };
  }

  var inc = contador();
  inc(); // 1
  inc(); // 2
}
```

## Ejemplo avanzado: uso en colecciones

```dart
void main() {
  var nombres = ['Ana', 'Luis', 'Sara'];
  var mayusculas = nombres.map((n) => n.toUpperCase()).toList();
  print(mayusculas);
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Usa una función anónima para filtrar los números pares de una lista.
2. Crea una clausura que acumule la suma de los valores que recibe.

### Soluciones

```dart
// Ejercicio 1
void main() {
  var lista = [1,2,3,4,5,6];
  var pares = lista.where((n) => n % 2 == 0).toList();
  print(pares);
}

// Ejercicio 2
Function acumulador() {
  int suma = 0;
  return (int x) {
    suma += x;
    print('Suma: $suma');
  };
}
```

## ✅ Buenas prácticas

- Usa funciones anónimas para operaciones cortas.
- No abuses de las clausuras para evitar código difícil de depurar.

## ⚠️ Errores comunes

- Olvidar que la clausura mantiene el estado de las variables capturadas.
- Usar funciones anónimas muy largas.
