# 5. Métodos y funciones de colecciones

## 📚 Introducción

Dart provee métodos y funciones muy potentes para trabajar con colecciones, permitiendo transformaciones, búsquedas y filtrados eficientes.

## 📝 Explicación

- Métodos comunes: `map`, `where`, `reduce`, `fold`, `any`, `every`, `expand`, `toList`, `toSet`.
- Permiten aplicar funciones a los elementos y obtener nuevos resultados.

## 💻 Ejemplo práctico

```dart
void main() {
  var numeros = [1, 2, 3, 4];
  var dobles = numeros.map((n) => n * 2).toList();
  print(dobles);

  var pares = numeros.where((n) => n % 2 == 0).toList();
  print(pares);

  int suma = numeros.reduce((a, b) => a + b);
  print(suma);
}
```

## Ejemplo avanzado: uso de `fold` y `expand`

```dart
void main() {
  var palabras = ['hola', 'mundo'];
  var concatenado = palabras.fold('', (a, b) => a + b);
  print(concatenado);

  var listas = [[1, 2], [3, 4]];
  var plano = listas.expand((l) => l).toList();
  print(plano);
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Usa `map` para convertir una lista de números a sus cuadrados.
2. Usa `any` para verificar si una lista contiene un número mayor a 10.

### Soluciones

```dart
// Ejercicio 1
var nums = [2, 3, 4];
var cuadrados = nums.map((n) => n * n).toList();

// Ejercicio 2
print(nums.any((n) => n > 10));
```

## ✅ Buenas prácticas

- Encadena métodos para operaciones complejas.
- Usa funciones puras para transformaciones.

## ⚠️ Errores comunes

- Olvidar convertir el resultado a lista o set.
- Usar métodos destructivos sin querer.
