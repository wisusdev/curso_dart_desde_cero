# 4. Interfaces y clases abstractas

## Introducción

Las interfaces y clases abstractas permiten definir contratos y comportamientos que deben implementar otras clases.

## Explicación

- Una clase abstracta se declara con `abstract` y puede tener métodos sin implementar.
- Cualquier clase puede ser usada como interfaz en Dart.
- Se implementa una interfaz con `implements`.

## Ejemplo práctico

```dart
abstract class Figura {
  double area();
}

class Circulo implements Figura {
  double radio;
  Circulo(this.radio);
  @override
  double area() => 3.1416 * radio * radio;
}

void main() {
  var c = Circulo(2);
  print(c.area());
}
```

## Ejemplo avanzado: múltiples interfaces

```dart
abstract class Dibujable {
  void dibujar();
}

class Rectangulo implements Figura, Dibujable {
  double ancho, alto;
  Rectangulo(this.ancho, this.alto);
  @override
  double area() => ancho * alto;
  @override
  void dibujar() => print('Dibujando rectángulo');
}
```

## ‍ Ejercicios propuestos

1. Define una clase abstracta `Empleado` con un método `salario()`.
2. Implementa una clase `Programador` que herede de `Empleado`.

### Soluciones

```dart
// Ejercicio 1 y 2
abstract class Empleado {
  double salario();
}
class Programador implements Empleado {
  @override
  double salario() => 3000;
}
```

## Sealed classes como alternativa tipada (Dart 3.0+)

Las `sealed class` son clases abstractas cerradas: todas sus subclases deben declararse en la misma librería. Esto permite al compilador verificar exhaustividad en expresiones `switch`.

```dart
sealed class Forma {}
class Circulo extends Forma { final double radio; Circulo(this.radio); }
class Rectangulo extends Forma { final double ancho, alto; Rectangulo(this.ancho, this.alto); }
class Triangulo extends Forma { final double base, altura; Triangulo(this.base, this.altura); }

double calcularArea(Forma f) => switch (f) {
  Circulo(:var radio)        => 3.1416 * radio * radio,
  Rectangulo(:var ancho, :var alto) => ancho * alto,
  Triangulo(:var base, :var altura) => base * altura / 2,
  // No se necesita `default`: el compilador garantiza exhaustividad
};
```

## Modificador `interface` (Dart 3.0+)

El modificador `interface` permite usar una clase como contrato puro sin permitir que otras librerías la extiendan (solo implementen):

```dart
interface class Repositorio {
  Future<List<String>> obtenerTodos() async => [];
  Future<void> guardar(String item) async {}
}

// Otra librería puede implementar pero no extender
class RepositorioMemoria implements Repositorio {
  final _datos = <String>[];
  @override
  Future<List<String>> obtenerTodos() async => List.unmodifiable(_datos);
  @override
  Future<void> guardar(String item) async => _datos.add(item);
}
```

## Buenas prácticas

- Usa `sealed` en lugar de clases abstractas cuando quieras exhaustividad garantizada en `switch`.
- Usa `interface` cuando defines un contrato que otras librerías deben implementar pero no extender.
- Usa clases abstractas cuando necesitas proporcionar implementaciones parciales.
- Marca todos los métodos sobreescritos con `@override`.

## Errores comunes

- No implementar todos los métodos de la interfaz.
- Instanciar clases abstractas o selladas directamente.
- Definir subclases de una `sealed class` en librerías distintas (error de compilación).
