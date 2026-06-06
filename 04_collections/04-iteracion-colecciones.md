# 4. Iteración sobre colecciones

## 📚 Introducción

Iterar sobre colecciones es fundamental para procesar y transformar datos. Dart ofrece varias formas de recorrer listas, mapas y sets.

## 📝 Explicación

- `for`, `for-in`, `forEach` para listas y sets.
- Para mapas, se puede iterar sobre claves, valores o pares clave-valor.

## 💻 Ejemplo práctico

```dart
void main() {
  var lista = [1, 2, 3];
  for (var n in lista) {
    print(n);
  }

  lista.forEach((n) => print(n * 2));

  var mapa = {'a': 1, 'b': 2};
  mapa.forEach((k, v) => print('$k: $v'));
}
```

## Ejemplo avanzado: iteración con índices y filtros

```dart
void main() {
  var lista = ['a', 'b', 'c'];
  for (int i = 0; i < lista.length; i++) {
    print('Índice $i: ${lista[i]}');
  }

  var pares = [1, 2, 3, 4].where((n) => n % 2 == 0);
  print(pares.toList());
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Imprime todos los valores de un set usando un bucle.
2. Recorre un mapa e imprime solo las claves.

### Soluciones

```dart
// Ejercicio 1
var set = {1, 2, 3};
for (var v in set) {
  print(v);
}

// Ejercicio 2
var mapa = {'x': 10, 'y': 20};
for (var k in mapa.keys) {
  print(k);
}
```

## ✅ Buenas prácticas

- Usa `for-in` para simplicidad y legibilidad.
- Prefiere métodos funcionales (`map`, `where`, etc.) para transformaciones.

## ⚠️ Errores comunes

- Modificar la colección mientras se itera.
- Olvidar convertir iterables a listas si es necesario.
