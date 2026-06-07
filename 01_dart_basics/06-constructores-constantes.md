# 6. Constructores del lenguaje y constantes en Dart

## Introducción

Dart permite definir constructores personalizados y constantes para inicializar objetos y valores inmutables. Dart 3.x amplía esto con class modifiers (`base`, `final`, `interface`, `sealed`, `mixin class`) que controlan cómo las clases pueden ser extendidas o implementadas.

## Explicación

### Constructores

- Constructor por defecto
- Constructores nombrados
- Constructores constantes (`const`)
- Constructores de fábrica (`factory`)
- Initializer lists: expresiones que se ejecutan antes del cuerpo del constructor

### Constantes

- `const` para valores en tiempo de compilación
- `final` para valores en tiempo de ejecución

### Class modifiers (Dart 3.0)

- `base class`: solo puede extenderse, no implementarse fuera de la librería
- `final class`: no puede extenderse ni implementarse fuera de la librería
- `interface class`: solo puede implementarse, no extenderse fuera de la librería
- `sealed class`: solo puede extenderse o implementarse dentro de la misma librería; habilita exhaustividad en switch
- `mixin class`: puede usarse como mixin y como clase

## Ejemplo práctico

```dart
class Punto {
  final int x, y;
  const Punto(this.x, this.y);

  Punto.origen() : x = 0, y = 0;

  factory Punto.desdeLista(List<int> coords) {
    return Punto(coords[0], coords[1]);
  }
}

void main() {
  var p1 = Punto(2, 3);
  var p2 = const Punto(1, 1);
  var origen = Punto.origen();
  print('p1: (${p1.x}, ${p1.y})');
  print('p2: (${p2.x}, ${p2.y})');
  print('origen: (${origen.x}, ${origen.y})');
}
```

## Ejemplo avanzado: sealed class con switch exhaustivo (Dart 3.0)

```dart
sealed class Forma {}

class Circulo extends Forma {
  final double radio;
  Circulo(this.radio);
}

class Rectangulo extends Forma {
  final double ancho, alto;
  Rectangulo(this.ancho, this.alto);
}

class Triangulo extends Forma {
  final double base, altura;
  Triangulo(this.base, this.altura);
}

double area(Forma f) => switch (f) {
  Circulo c    => 3.1416 * c.radio * c.radio,
  Rectangulo r => r.ancho * r.alto,
  Triangulo t  => t.base * t.altura / 2,
};

void main() {
  print(area(Circulo(5)));       // 78.54
  print(area(Rectangulo(3, 4))); // 12.0
  print(area(Triangulo(6, 4)));  // 12.0
}
```

## Ejemplo avanzado: final class e interface class

```dart
// No puede extenderse fuera de esta libreria
final class Configuracion {
  final String host;
  final int puerto;
  const Configuracion({required this.host, this.puerto = 8080});
}

// Solo puede implementarse, no extenderse
interface class Repositorio {
  Future<List<String>> obtenerTodos() async => [];
}

class RepositorioEnMemoria implements Repositorio {
  final _datos = <String>[];
  @override
  Future<List<String>> obtenerTodos() async => _datos;
}
```

## Ejercicios propuestos

1. Crea una clase `Rectangulo` con constructor por defecto y uno nombrado que cree un cuadrado.
2. Define una sealed class `Resultado` con subclases `Exito` y `Error`, y usa switch para manejar ambos.

### Soluciones

```dart
// Ejercicio 1
class Rectangulo {
  final int ancho, alto;
  Rectangulo(this.ancho, this.alto);
  Rectangulo.cuadrado(int lado) : ancho = lado, alto = lado;
}

void main() {
  var r1 = Rectangulo(4, 6);
  var r2 = Rectangulo.cuadrado(5);
  print('r1: ${r1.ancho}x${r1.alto}');
  print('r2: ${r2.ancho}x${r2.alto}');
}

// Ejercicio 2
sealed class Resultado {}
class Exito extends Resultado { final String valor; Exito(this.valor); }
class Error extends Resultado { final String mensaje; Error(this.mensaje); }

void manejar(Resultado r) {
  switch (r) {
    case Exito e:  print('OK: ${e.valor}');
    case Error e:  print('Fallo: ${e.mensaje}');
  }
}

void main() {
  manejar(Exito('datos cargados'));
  manejar(Error('sin conexion'));
}
```

## Buenas prácticas

- Usa `const` siempre que sea posible para optimizar el uso de memoria.
- Prefiere constructores nombrados para mayor claridad semántica.
- Usa `sealed class` cuando necesites un conjunto cerrado de subtipos con switch exhaustivo.
- Usa `final class` para clases de valor (value objects) que no deben heredarse.

## Errores comunes

- Intentar modificar un objeto constante.
- No inicializar todas las variables finales en el constructor o en la initializer list.
- Olvidar agregar un nuevo subtipo en todos los switch al extender una sealed class.
