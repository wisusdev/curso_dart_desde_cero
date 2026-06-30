# 1. Listas en Dart

## Introducción

Las listas son colecciones ordenadas de elementos. En Dart, las listas son objetos de la clase `List` y pueden ser de longitud fija o dinámica. Dart 3.x añade soporte de spread operator y collection if/for en los literales de lista.

## Explicación

- Se crean con corchetes `[]` o usando el constructor `List.filled`, `List.generate`, etc.
- Deben tiparse: `List<int>`, `List<String>`, etc.
- Soportan métodos como `add`, `remove`, `insert`, `sort`, `map`, `where`, etc.
- El spread operator `...` inserta todos los elementos de otra colección.
- El spread nulable `...?` es seguro si la colección puede ser null.
- Collection `if` y collection `for` permiten construir listas condicionalmente.

## Ejemplo práctico

```dart
void main() {
  List<int> numeros = [1, 2, 3, 4];
  numeros.add(5);
  numeros.remove(2);
  print(numeros); // [1, 3, 4, 5]

  var frutas = <String>['manzana', 'pera'];
  frutas.addAll(['naranja', 'uva']);
  print(frutas);
}
```

## Ejemplo avanzado: spread operator

```dart
void main() {
  var base = [1, 2, 3];
  var extra = [4, 5];
  var combinado = [...base, ...extra, 6];
  print(combinado); // [1, 2, 3, 4, 5, 6]

  List<int>? opcionales;
  var seguro = [0, ...?opcionales, 99]; // ...? es seguro con null
  print(seguro); // [0, 99]
}
```

## Ejemplo avanzado: collection if y collection for

```dart
void main() {
  bool incluirAdmin = true;
  var roles = [
    'usuario',
    'moderador',
    if (incluirAdmin) 'admin',   // collection if
  ];
  print(roles); // [usuario, moderador, admin]

  var pares = [
    for (var i = 0; i <= 10; i += 2) i, // collection for
  ];
  print(pares); // [0, 2, 4, 6, 8, 10]
}
```

## Null-aware elements en colecciones (Dart 3.7)

A partir de Dart 3.7 puedes usar `?` como prefijo de un elemento o spread para omitirlo automáticamente cuando es `null`. Antes había que usar operadores ternarios o `if` dentro del literal:

```dart
void main() {
  String? apodo; // null
  String nombre = 'Ana';

  // Elemento null-aware: ?apodo se omite si es null
  var etiquetas = [nombre, ?apodo, 'usuario'];
  print(etiquetas); // [Ana, usuario]

  // Spread null-aware ya existía (...?), ahora también hay elemento ?
  List<int>? extras; // null
  var numeros = [1, 2, ...?extras, 3];
  print(numeros); // [1, 2, 3]

  // Combinación: elemento individual y spread
  int? bonus;
  List<int>? adicionales = [10, 20];
  var puntos = [100, ?bonus, ...?adicionales];
  print(puntos); // [100, 10, 20]
}
```

Comparación con el estilo anterior (Dart 3.6 y anteriores):

```dart
// Antes: requería collection-if
var etiquetas = [
  nombre,
  if (apodo != null) apodo!,
  'usuario',
];

// Ahora (Dart 3.7): más conciso
var etiquetas2 = [nombre, ?apodo, 'usuario'];
```

## Ejemplo avanzado: records como elementos

```dart
void main() {
  // Lista de records nombrados
  var puntos = <(int, int)>[
    (1, 2),
    (3, 4),
    (5, 6),
  ];

  for (var (x, y) in puntos) {
    print('x=$x, y=$y');
  }
}
```

## Ejemplo avanzado: listas fijas y multidimensionales

```dart
void main() {
  var fija = List<int>.filled(3, 0);
  fija[0] = 10;
  print(fija); // [10, 0, 0]

  var generada = List.generate(5, (i) => i * i);
  print(generada); // [0, 1, 4, 9, 16]

  var matriz = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
  ];
  print(matriz[1][2]); // 6
}
```

## Ejercicios propuestos

1. Crea una lista de lenguajes favoritos usando collection if para agregar uno condicionalmente.
2. Combina dos listas con el spread operator y filtra los pares.

### Soluciones

```dart
// Ejercicio 1
void main() {
  bool aprendeDart = true;
  var lenguajes = [
    'Python',
    'JavaScript',
    if (aprendeDart) 'Dart',
  ];
  print(lenguajes);
}

// Ejercicio 2
void main() {
  var a = [1, 2, 3];
  var b = [4, 5, 6];
  var combinado = [...a, ...b];
  var pares = combinado.where((n) => n % 2 == 0).toList();
  print(pares); // [2, 4, 6]
}
```

## Buenas prácticas

- Tipar siempre las listas para evitar errores de tipo.
- Usa `List.unmodifiable` para comunicar que una lista no debe modificarse.
- Prefiere `List.generate` sobre bucles para crear listas de tamaño conocido.
- Usa el spread operator para combinar listas de forma declarativa.

## Errores comunes

- Acceder a índices fuera de rango (lanza `RangeError`).
- Modificar listas mientras se itera sobre ellas.
- Olvidar que `List.filled` crea una lista donde todos los elementos comparten la misma referencia para tipos de objeto.
