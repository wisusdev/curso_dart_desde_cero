# 4. Iteración sobre colecciones

## Introducción

Iterar sobre colecciones es fundamental para procesar y transformar datos. Dart ofrece varias formas de recorrer listas, mapas y sets.

## Explicación

- `for`, `for-in`, `forEach` para listas y sets.
- Para mapas, se puede iterar sobre claves, valores o pares clave-valor.

## Ejemplo práctico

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

## ‍ Ejercicios propuestos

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

## Iteración con índice: `Iterable.indexed` (Dart 3.3+)

Antes de Dart 3.3 era necesario mantener un contador manual. Ahora puedes usar `.indexed`:

```dart
void main() {
  var frutas = ['manzana', 'pera', 'naranja'];
  for (var (i, fruta) in frutas.indexed) {
    print('$i: $fruta');
  }
  // 0: manzana
  // 1: pera
  // 2: naranja
}
```

## Pattern matching en iteración (Dart 3.0+)

Puedes desestructurar registros y objetos directamente en el `for`:

```dart
void main() {
  var puntos = [(1, 2), (3, 4), (5, 6)];
  for (var (x, y) in puntos) {
    print('x=$x y=$y');
  }

  var personas = [
    (nombre: 'Ana', edad: 30),
    (nombre: 'Luis', edad: 25),
  ];
  for (var (:nombre, :edad) in personas) {
    print('$nombre tiene $edad años');
  }
}
```

## `entries` en mapas para clave y valor simultáneos

```dart
void main() {
  var capitales = {'España': 'Madrid', 'Francia': 'París'};
  for (var MapEntry(key: pais, value: capital) in capitales.entries) {
    print('Capital de $pais: $capital');
  }
}
```

## Buenas prácticas

- Usa `for-in` para simplicidad y legibilidad.
- Usa `.indexed` (Dart 3.3+) en lugar de mantener un contador manual.
- Prefiere métodos funcionales (`map`, `where`, `fold`) para transformaciones declarativas.
- Usa `entries` en mapas cuando necesitas clave y valor simultáneamente.

## Errores comunes

- Modificar la colección mientras se itera (lanza `ConcurrentModificationError`).
- Olvidar convertir iterables a listas con `.toList()` si se necesita acceso por índice.
- Usar `forEach` cuando se necesita `return` o `break` (usa `for-in` en su lugar).
