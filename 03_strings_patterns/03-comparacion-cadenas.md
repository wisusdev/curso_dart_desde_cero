# 3. Comparación de cadenas

## Introducción

Comparar cadenas es fundamental para validar datos, buscar coincidencias o implementar lógica condicional. Dart ofrece varias formas de comparar cadenas, desde igualdad simple hasta comparación lexicográfica.

## Explicación

- `==` compara el contenido de dos cadenas (no las referencias).
- `.compareTo(other)` retorna 0 si son iguales, negativo si la primera es menor, positivo si es mayor (orden lexicográfico).
- `.toLowerCase()` o `.toUpperCase()` normalizan antes de comparar sin considerar mayúsculas/minúsculas.
- En Dart, `String` implementa `Comparable<String>`, lo que permite ordenar listas de cadenas.

## Ejemplo práctico

```dart
void main() {
  String a = 'Dart';
  String b = 'dart';
  print(a == b);                          // false
  print(a.toLowerCase() == b.toLowerCase()); // true
  print(a.compareTo(b));                  // negativo (D < d en ASCII)
  print(a.toLowerCase().compareTo(b.toLowerCase())); // 0
}
```

## Ejemplo avanzado: ordenar lista de strings

```dart
void main() {
  var nombres = ['Sara', 'ana', 'Luis', 'beatriz'];

  // Orden por defecto (lexicografico, case-sensitive)
  nombres.sort();
  print(nombres); // [Luis, Sara, ana, beatriz]

  // Orden case-insensitive
  nombres.sort((a, b) => a.toLowerCase().compareTo(b.toLowerCase()));
  print(nombres); // [ana, beatriz, Luis, Sara]
}
```

## Ejemplo avanzado: comparación en switch con pattern matching

```dart
void saludar(String idioma) {
  final mensaje = switch (idioma.toLowerCase()) {
    'es' => 'Hola',
    'en' => 'Hello',
    'fr' => 'Bonjour',
    'de' => 'Hallo',
    _    => 'Hi',
  };
  print(mensaje);
}

void main() {
  saludar('ES');
  saludar('en');
  saludar('zh');
}
```

## Ejemplo avanzado: comparación segura con null safety

```dart
void comparar(String? a, String? b) {
  if (a == null || b == null) {
    print('Al menos un valor es null');
    return;
  }
  // a y b promovidos a String no-nulable
  print(a.toLowerCase() == b.toLowerCase()
      ? 'Iguales (ignorando mayusculas)'
      : 'Diferentes');
}

void main() {
  comparar('Dart', 'dart');   // Iguales
  comparar('Dart', null);     // Al menos un valor es null
}
```

## Ejercicios propuestos

1. Compara dos cadenas ignorando mayúsculas/minúsculas y muestra si son iguales.
2. Ordena alfabéticamente una lista de nombres sin distinción de mayúsculas/minúsculas.

### Soluciones

```dart
// Ejercicio 1
void main() {
  String a = 'Hola';
  String b = 'hola';
  print(a.toLowerCase() == b.toLowerCase()); // true
}

// Ejercicio 2
void main() {
  var lista = ['Manzana', 'cereza', 'Banana', 'durazno'];
  lista.sort((a, b) => a.toLowerCase().compareTo(b.toLowerCase()));
  print(lista); // [Banana, cereza, durazno, Manzana]
}
```

## Buenas prácticas

- Normaliza las cadenas (`.toLowerCase()` o `.trim()`) antes de comparar para evitar errores sutiles.
- Usa `==` para comparar contenido; en Dart nunca se necesita `.equals()` como en Java.
- Usa `compareTo` solo cuando necesites orden relativo (mayor/menor), no solo igualdad.

## Errores comunes

- Olvidar normalizar mayúsculas antes de comparar contraseñas o nombres de usuario (aunque las contraseñas deben compararse con hash, no en texto plano).
- Intentar comparar con `identical()` pensando que hace lo mismo que `==` para strings (puede fallar para strings creados dinámicamente).
