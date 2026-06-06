# 3. Funciones de orden superior en Dart

## 📚 Introducción

Una función de orden superior es aquella que recibe una función como parámetro o retorna una función. Esto permite patrones funcionales y mayor reutilización.

## 📝 Explicación

- Las funciones son objetos de primera clase en Dart.
- Se pueden pasar funciones como argumentos y retornarlas.

## 💻 Ejemplo práctico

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
Function crearMultiplicador(int factor) {
  return (int x) => x * factor;
}

void main() {
  var porDos = crearMultiplicador(2);
  print(porDos(5)); // 10
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Escribe una función que reciba una lista y una función, y aplique esa función a cada elemento.
2. Escribe una función que retorne otra función que sume un número fijo.

### Soluciones

```dart
// Ejercicio 1
void aplicar(List<int> lista, int Function(int) f) {
  for (var n in lista) {
    print(f(n));
  }
}

// Ejercicio 2
Function sumarFijo(int fijo) {
  return (int x) => x + fijo;
}
```

## ✅ Buenas prácticas

- Usa funciones de orden superior para evitar código repetido.
- Documenta bien las funciones que reciben otras funciones.

## ⚠️ Errores comunes

- Olvidar el tipo de la función parámetro.
- No retornar la función correctamente.
