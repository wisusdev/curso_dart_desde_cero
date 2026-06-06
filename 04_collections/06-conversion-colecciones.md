# 6. Conversión entre colecciones

## 📚 Introducción

Convertir entre listas, mapas y sets es común en Dart y permite adaptar los datos a diferentes necesidades.

## 📝 Explicación

- `toList()`, `toSet()`, `toString()` convierten entre tipos.
- Se pueden crear mapas a partir de listas y viceversa.

## 💻 Ejemplo práctico

```dart
void main() {
  var lista = [1, 2, 2, 3];
  var set = lista.toSet();
  print(set); // {1, 2, 3}

  var set2 = {'a', 'b', 'c'};
  var lista2 = set2.toList();
  print(lista2);

  var mapa = {'x': 1, 'y': 2};
  var claves = mapa.keys.toList();
  print(claves);
}
```

## Ejemplo avanzado: crear un mapa a partir de una lista

```dart
void main() {
  var nombres = ['Ana', 'Luis', 'Sara'];
  var mapa = {for (var n in nombres) n: n.length};
  print(mapa); // {Ana: 3, Luis: 4, Sara: 4}
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Convierte una lista con elementos repetidos en un set.
2. Crea un mapa donde las claves sean números y los valores sus cuadrados.

### Soluciones

```dart
// Ejercicio 1
var lista = [1, 1, 2, 3];
var set = lista.toSet();

// Ejercicio 2
var nums = [2, 3, 4];
var mapa = {for (var n in nums) n: n * n};
```

## ✅ Buenas prácticas

- Convierte solo cuando sea necesario para evitar copias innecesarias.
- Usa comprensiones de colecciones para crear nuevas estructuras.

## ⚠️ Errores comunes

- Olvidar que los sets eliminan duplicados.
- No tipar las colecciones al convertirlas.
