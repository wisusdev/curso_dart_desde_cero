# 5. Retorno de valores

## Introducción

Las funciones pueden retornar valores de cualquier tipo. Dart 3.0 introduce los records, que permiten retornar múltiples valores sin necesidad de definir una clase auxiliar.

## Explicación

- Usa `return` para devolver un valor.
- Si no se especifica tipo de retorno ni `return`, la función retorna `void` (null implícito).
- El tipo de retorno debe declararse explícitamente para mayor seguridad.
- Records permiten retornar múltiples valores de forma tipada y sin boilerplate.

## Ejemplo práctico

```dart
int doble(int n) {
  return n * 2;
}

String saludar(String nombre) => 'Hola, $nombre!';

void main() {
  print(doble(5));
  print(saludar('Ana'));
}
```

## Ejemplo avanzado: retorno de records (Dart 3.0)

Records son la forma idiomática de retornar múltiples valores en Dart 3.x:

```dart
// Record posicional
(double, double) minMax(List<double> lista) {
  if (lista.isEmpty) throw ArgumentError('Lista vacia');
  var min = lista.reduce((a, b) => a < b ? a : b);
  var max = lista.reduce((a, b) => a > b ? a : b);
  return (min, max);
}

// Record nombrado
({String nombre, int edad}) crearPersona(String n, int e) {
  return (nombre: n, edad: e);
}

void main() {
  var (min, max) = minMax([3.0, 1.5, 7.2, 2.8]);
  print('Min: $min, Max: $max');

  var persona = crearPersona('Ana', 30);
  print('${persona.nombre} tiene ${persona.edad} anos');
}
```

## Ejemplo avanzado: retorno de colecciones y objetos

```dart
List<int> paresHasta(int n) {
  return [for (int i = 0; i <= n; i += 2) i];
}

class Persona {
  final String nombre;
  Persona(this.nombre);
}

Persona crearPersonaDesdeJson(Map<String, dynamic> json) =>
    Persona(json['nombre'] as String);

void main() {
  print(paresHasta(10));
  var p = crearPersonaDesdeJson({'nombre': 'Luis'});
  print(p.nombre);
}
```

## Ejemplo avanzado: retorno condicional y early return

```dart
String clasificar(int n) {
  if (n < 0) return 'negativo';
  if (n == 0) return 'cero';
  if (n < 10) return 'pequeno';
  return 'grande';
}

void main() {
  for (var n in [-5, 0, 3, 100]) {
    print('$n: ${clasificar(n)}');
  }
}
```

## Ejercicios propuestos

1. Escribe una función que retorne el mayor y el menor de una lista usando un record.
2. Escribe una función que retorne la suma y el promedio de una lista de enteros como record nombrado.

### Soluciones

```dart
// Ejercicio 1
(int, int) extremos(List<int> lista) {
  lista.sort();
  return (lista.first, lista.last);
}

void main() {
  var (menor, mayor) = extremos([4, 1, 8, 3, 6]);
  print('Menor: $menor, Mayor: $mayor');
}

// Ejercicio 2
({int suma, double promedio}) estadisticas(List<int> lista) {
  final suma = lista.reduce((a, b) => a + b);
  final promedio = suma / lista.length;
  return (suma: suma, promedio: promedio);
}

void main() {
  final stats = estadisticas([10, 20, 30, 40]);
  print('Suma: ${stats.suma}, Promedio: ${stats.promedio}');
}
```

## Buenas prácticas

- Declara el tipo de retorno siempre que sea posible.
- Usa records para retornar múltiples valores en lugar de listas o mapas sin tipar.
- Usa funciones puras (sin efectos secundarios) para facilitar pruebas y depuración.
- Aplica early return para reducir anidamiento en funciones con múltiples condiciones.

## Errores comunes

- No retornar valor cuando se espera uno (el compilador lo detecta con null safety).
- Retornar un tipo diferente al declarado.
- Usar listas o mapas para retornar múltiples valores cuando un record sería más claro y seguro.
