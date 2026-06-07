# 1. Clases e instancias en Dart

## Introducción

Dart es un lenguaje orientado a objetos. Todo en Dart es un objeto, incluso los tipos primitivos. Las clases permiten definir estructuras y comportamientos personalizados.

## Explicación

- Una clase define atributos (variables) y métodos (funciones).
- Se crean instancias usando el operador `new` (opcional) o directamente el constructor.
- Dart soporta constructores por defecto, nombrados y de fábrica.

## Ejemplo práctico

```dart
class Persona {
  String nombre;
  int edad;
  Persona(this.nombre, this.edad);
  void saludar() => print('Hola, soy $nombre y tengo $edad años.');
}

void main() {
  var p = Persona('Ana', 30);
  p.saludar();
}
```

## Ejemplo avanzado: constructores nombrados y de fábrica

```dart
class Punto {
  final int x, y;
  Punto(this.x, this.y);
  Punto.origen() : x = 0, y = 0;
  factory Punto.desdeLista(List<int> coords) {
    return Punto(coords[0], coords[1]);
  }
}

void main() {
  var a = Punto(2, 3);
  var b = Punto.origen();
  var c = Punto.desdeLista([5, 6]);
  print('${a.x},${a.y} | ${b.x},${b.y} | ${c.x},${c.y}');
}
```

## ‍ Ejercicios propuestos

1. Crea una clase `Libro` con atributos título y autor, y un método para mostrar la información.
2. Crea una instancia de la clase y llama al método.

### Soluciones

```dart
// Ejercicio 1 y 2
class Libro {
  String titulo, autor;
  Libro(this.titulo, this.autor);
  void info() => print('$titulo de $autor');
}
void main() {
  var libro = Libro('1984', 'Orwell');
  libro.info();
}
```

## Records como alternativa ligera a clases (Dart 3.0+)

Para datos simples sin comportamiento, los records son preferibles a crear una clase completa:

```dart
// En lugar de una clase con solo campos
(String nombre, int edad) crearPersona(String n, int e) => (n, e);

// Con campos nombrados (más legible)
({String nombre, int edad}) crearPersona(String n, int e) => (nombre: n, edad: e);

void main() {
  var p = crearPersona('Ana', 30);
  print(p.nombre); // Ana
  print(p.edad);   // 30
}
```

Los records son inmutables, tienen igualdad estructural automática y no requieren `@immutable` ni sobreescribir `==` y `hashCode`.

## Constructores `const`

Cuando todos los campos son constantes, se puede declarar el constructor como `const` para crear instancias en tiempo de compilación:

```dart
class Color {
  final int r, g, b;
  const Color(this.r, this.g, this.b);
  static const rojo = Color(255, 0, 0);
}

void main() {
  const c = Color(0, 0, 255); // tiempo de compilación
  print(identical(c, const Color(0, 0, 255))); // true: misma instancia
}
```

## Buenas prácticas

- Usa records para datos simples sin métodos.
- Usa clases cuando necesitas comportamiento, herencia o identidad de objeto.
- Inicializa todos los atributos en el constructor.
- Usa `const` constructores cuando los datos son fijos en compilación.
- Prefiere `final` en los campos para favorecer la inmutabilidad.

## Errores comunes

- No inicializar atributos obligatorios (null safety lo detecta en compilación).
- Usar `new` al crear instancias (obsoleto desde Dart 2, evítalo).
- Crear clases para datos sin comportamiento cuando un record es suficiente.
