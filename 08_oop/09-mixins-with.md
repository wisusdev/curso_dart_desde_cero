# 9. Mixins y with

## Introducción

Los mixins permiten reutilizar código entre clases sin usar herencia múltiple. Se combinan usando la palabra clave `with`.

## Explicación

- Un mixin es una clase sin constructores que se usa para compartir métodos.
- Se declara con `mixin` o como una clase normal sin constructores.
- Se aplica a una clase con `with`.

## Ejemplo práctico

```dart
mixin Nadador {
  void nadar() => print('Estoy nadando');
}

class Animal {}
class Delfin extends Animal with Nadador {}

void main() {
  var d = Delfin();
  d.nadar();
}
```

## Ejemplo avanzado: múltiples mixins

```dart
mixin Volador {
  void volar() => print('Vuelo alto');
}

class Murcielago extends Animal with Nadador, Volador {}

void main() {
  var m = Murcielago();
  m.nadar();
  m.volar();
}
```

## ‍ Ejercicios propuestos

1. Crea un mixin que agregue un método `correr` a una clase.
2. Usa dos mixins en una misma clase.

### Soluciones

```dart
// Ejercicio 1
mixin Corredor {
  void correr() => print('Corriendo rápido');
}

// Ejercicio 2
class Atleta with Nadador, Corredor {}
```

## Cláusula `on` en mixins

La cláusula `on` restringe qué clases pueden usar el mixin y permite acceder a miembros de la clase base:

```dart
class Ave {
  String get nombre => 'Ave';
  void moverAlas() => print('$nombre mueve las alas');
}

mixin Canto on Ave {
  void cantar() {
    moverAlas(); // puede acceder a métodos de Ave
    print('$nombre canta');
  }
}

class Canario extends Ave with Canto {}

void main() {
  Canario().cantar(); // Ave mueve las alas / Ave canta
}
```

## `mixin class` (Dart 3.0+)

`mixin class` permite declarar algo que funciona tanto como mixin como clase base:

```dart
mixin class Serializable {
  Map<String, dynamic> toJson() => {};

  static Serializable fromJson(Map<String, dynamic> json) => Serializable();
}

// Usado como mixin
class Producto with Serializable {}

// Usado como clase base
class EntidadBase extends Serializable {}
```

## Extension types (Dart 3.3+)

Los extension types permiten crear wrappers de costo cero sobre tipos existentes, con una interfaz diferente:

```dart
extension type Metros(double value) {
  Metros operator +(Metros other) => Metros(value + other.value);
  Metros operator *(double factor) => Metros(value * factor);
  String toString() => '${value}m';
}

void main() {
  var distancia = Metros(5.0) + Metros(3.0);
  print(distancia); // 8.0m
}
```

## Buenas prácticas

- Usa mixins para compartir funcionalidad entre clases no relacionadas.
- Usa `on` cuando el mixin dependa de una clase base específica.
- Prefiere `mixin class` cuando la misma lógica se usa como mixin y como clase base.
- Usa extension types para envolver primitivos o tipos externos con semántica de dominio.
- Evita lógica compleja en los mixins.

## Errores comunes

- Definir constructores en mixins (salvo en `mixin class`).
- Abusar de la composición de mixins generando orden de resolución confuso.
- Ignorar la cláusula `on` cuando el mixin asume comportamiento de la clase base.
