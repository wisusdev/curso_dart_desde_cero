# 1. Clases e instancias en Dart

## 📚 Introducción

Dart es un lenguaje orientado a objetos. Todo en Dart es un objeto, incluso los tipos primitivos. Las clases permiten definir estructuras y comportamientos personalizados.

## 📝 Explicación

- Una clase define atributos (variables) y métodos (funciones).
- Se crean instancias usando el operador `new` (opcional) o directamente el constructor.
- Dart soporta constructores por defecto, nombrados y de fábrica.

## 💻 Ejemplo práctico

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

## 🏋️‍♂️ Ejercicios propuestos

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

## ✅ Buenas prácticas

- Usa nombres descriptivos para clases y atributos.
- Inicializa todos los atributos en el constructor.

## ⚠️ Errores comunes

- No inicializar atributos obligatorios.
- Olvidar el uso de `this` para distinguir variables.
