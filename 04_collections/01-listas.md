# 1. Listas en Dart

## 📚 Introducción

Las listas son colecciones ordenadas de elementos. En Dart, las listas son objetos de la clase `List` y pueden ser de longitud fija o dinámica.

## 📝 Explicación

- Se crean con corchetes `[]` o usando el constructor `List()`.
- Pueden contener cualquier tipo de dato, pero es recomendable tiparlas: `List<int>`, `List<String>`, etc.
- Soportan métodos como `add`, `remove`, `insert`, `sort`, entre otros.

## 💻 Ejemplo práctico

```dart
void main() {
  List<int> numeros = [1, 2, 3, 4];
  numeros.add(5);
  numeros.remove(2);
  print(numeros); // [1, 3, 4, 5]

  var frutas = <String>[];
  frutas.addAll(['manzana', 'pera']);
  print(frutas);
}
```

## Ejemplo avanzado: listas fijas y multidimensionales

```dart
void main() {
  var fija = List.filled(3, 0);
  fija[0] = 10;
  print(fija); // [10, 0, 0]

  var matriz = [
    [1, 2],
    [3, 4]
  ];
  print(matriz[1][0]); // 3
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea una lista de tus lenguajes favoritos y agrega uno nuevo.
2. Elimina el primer elemento de una lista de números.

### Soluciones

```dart
// Ejercicio 1
var lenguajes = ['Dart', 'Python'];
lenguajes.add('JavaScript');

// Ejercicio 2
var nums = [10, 20, 30];
nums.removeAt(0);
```

## ✅ Buenas prácticas

- Tipar las listas para evitar errores de tipo.
- Usar listas fijas si el tamaño no cambia.

## ⚠️ Errores comunes

- Acceder a índices fuera de rango.
- Modificar listas mientras se itera sobre ellas.
