# 3. Sets en Dart

## Introducción

Los sets son colecciones no ordenadas de elementos únicos. Son útiles para eliminar duplicados, verificar membresía en O(1) y realizar operaciones de conjuntos (unión, intersección, diferencia). Dart 3.x permite usar spread y collection if/for en literales de set.

## Explicación

- Se crean con llaves `{}` o usando `Set<T>()` (cuidado: `{}` vacío es un `Map`, debes usar `<tipo>{}` o `Set<tipo>()`).
- No permiten elementos repetidos.
- El orden de iteración es de inserción en `LinkedHashSet` (implementación por defecto).
- Métodos útiles: `add`, `addAll`, `remove`, `contains`, `union`, `intersection`, `difference`.

## Ejemplo práctico

```dart
void main() {
  Set<int> numeros = {1, 2, 3};
  numeros.add(2); // ignorado, ya existe
  numeros.add(4);
  print(numeros); // {1, 2, 3, 4}

  numeros.remove(1);
  print(numeros.contains(3)); // true
}
```

## Ejemplo avanzado: spread y collection if en sets

```dart
void main() {
  var base = <String>{'dart', 'flutter'};
  bool incluirWeb = true;

  var tecnologias = <String>{
    ...base,
    'firebase',
    if (incluirWeb) 'angular',
  };
  print(tecnologias); // {dart, flutter, firebase, angular}
}
```

## Ejemplo avanzado: operaciones de conjuntos

```dart
void main() {
  var backEnd = {'Dart', 'Python', 'Go'};
  var frontEnd = {'Dart', 'JavaScript', 'TypeScript'};

  print(backEnd.union(frontEnd));
  // {Dart, Python, Go, JavaScript, TypeScript}

  print(backEnd.intersection(frontEnd));
  // {Dart}

  print(backEnd.difference(frontEnd));
  // {Python, Go}
}
```

## Ejemplo avanzado: eliminar duplicados de una lista

```dart
void main() {
  var con Duplicados = [1, 2, 2, 3, 3, 3, 4];
  var sinDuplicados = conDuplicados.toSet().toList();
  print(sinDuplicados); // [1, 2, 3, 4]

  // Preservar orden y eliminar duplicados
  var lista = ['b', 'a', 'b', 'c', 'a'];
  var unica = LinkedHashSet<String>.from(lista).toList();
  print(unica); // [b, a, c]
}
```

## Ejercicios propuestos

1. Crea un set con varios elementos y verifica cuáles son comunes con otro set.
2. A partir de una lista con duplicados, obtén los elementos únicos mantiendo el orden de aparición.

### Soluciones

```dart
// Ejercicio 1
void main() {
  var a = {1, 2, 3, 4, 5};
  var b = {3, 4, 5, 6, 7};
  print(a.intersection(b)); // {3, 4, 5}
  print(a.difference(b));   // {1, 2}
}

// Ejercicio 2
void main() {
  var lista = ['z', 'a', 'z', 'b', 'a', 'c'];
  var unicos = lista.toSet().toList();
  print(unicos); // [z, a, b, c]
}
```

## Buenas prácticas

- Usa `<Tipo>{}` para crear sets vacíos (no `{}`).
- Prefiere sets sobre listas cuando necesites verificar membresía frecuentemente (`contains` es O(1) en sets vs O(n) en listas).
- Usa sets para eliminar duplicados de listas de forma idiomática con `.toSet()`.

## Errores comunes

- Crear un `Map` accidentalmente con `{}` cuando se quiere un `Set` vacío.
- Asumir un orden específico en sets (aunque `LinkedHashSet` preserva el de inserción).
- Intentar acceder por índice (los sets no tienen índices).
