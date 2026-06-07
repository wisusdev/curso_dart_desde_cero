# 6. Paso de parámetros por valor y por referencia

## Introducción

En Dart, los tipos primitivos se pasan efectivamente por valor (se copia la referencia al objeto inmutable) y los objetos mutables se pasan por referencia compartida. Entender esto es clave para evitar efectos colaterales no deseados.

## Explicación

- `int`, `double`, `bool` y `String` son tipos inmutables; aunque se pasan por referencia, no pueden modificarse.
- Los objetos mutables (como `List`, `Map`, `Set` y objetos de clases propias) se pasan por referencia: la función recibe la misma referencia al objeto en el heap.
- Para evitar modificar el original, crea una copia explícita dentro de la función.

## Ejemplo práctico

```dart
void cambiarValor(int x) {
  x = 100; // solo cambia la copia local
}

void cambiarLista(List<int> l) {
  l[0] = 99; // modifica el objeto original
}

void main() {
  int a = 5;
  cambiarValor(a);
  print(a); // 5 — no cambia

  var lista = [1, 2, 3];
  cambiarLista(lista);
  print(lista); // [99, 2, 3] — cambiado
}
```

## Ejemplo avanzado: copiar para evitar efectos colaterales

```dart
List<int> doblarElementos(List<int> l) {
  // Opera sobre una copia para no modificar el original
  return [...l.map((n) => n * 2)];
}

void main() {
  var original = [1, 2, 3];
  var resultado = doblarElementos(original);
  print(original);  // [1, 2, 3] — sin cambios
  print(resultado); // [2, 4, 6]
}
```

## Ejemplo avanzado: inmutabilidad con List.unmodifiable

```dart
void intentarModificar(List<int> l) {
  try {
    l.add(99);
  } catch (e) {
    print('No se puede modificar: $e');
  }
}

void main() {
  var lista = List<int>.unmodifiable([1, 2, 3]);
  intentarModificar(lista); // lanza UnsupportedError
}
```

## Ejemplo avanzado: records son inmutables

```dart
void modificarRecord((int, int) punto) {
  // Los records son inmutables; no se pueden modificar sus campos
  // punto.$1 = 99; // Error de compilacion
  print('Punto recibido: ${punto.$1}, ${punto.$2}');
}

void main() {
  var p = (3, 4);
  modificarRecord(p);
  print(p); // (3, 4) — sin cambios posibles
}
```

## Ejercicios propuestos

1. Escribe una función que intente cambiar el valor de una variable `int` y otra que cambie el primer elemento de una lista. Observa la diferencia.
2. Escribe una función que reciba un mapa y devuelva una copia modificada sin alterar el original.

### Soluciones

```dart
// Ejercicio 1
void cambiarInt(int x) { x = 0; }
void cambiarLista(List<int> l) { l[0] = 0; }

void main() {
  int n = 5;
  cambiarInt(n);
  print(n); // 5

  var lista = [1, 2, 3];
  cambiarLista(lista);
  print(lista); // [0, 2, 3]
}

// Ejercicio 2
Map<String, int> actualizarMapa(Map<String, int> m, String clave, int valor) {
  return {...m, clave: valor}; // spread crea una copia con el valor actualizado
}

void main() {
  var original = {'a': 1, 'b': 2};
  var actualizado = actualizarMapa(original, 'a', 99);
  print(original);   // {a: 1, b: 2}
  print(actualizado); // {a: 99, b: 2}
}
```

## Buenas prácticas

- Documenta si una función modifica sus argumentos o trabaja sobre copias.
- Usa spread (`...`) o `List.from` / `Map.from` para copiar colecciones si no quieres modificar el original.
- Prefiere pasar objetos inmutables o usar `List.unmodifiable` para comunicar intención.
- Considera retornar un nuevo valor en lugar de modificar el parámetro (estilo funcional).

## Errores comunes

- Esperar que los objetos no cambien tras pasar a una función que los modifica.
- Modificar argumentos sin documentarlo.
- Olvidar que `String` es inmutable: `s.toUpperCase()` retorna un nuevo `String`, no modifica el original.
