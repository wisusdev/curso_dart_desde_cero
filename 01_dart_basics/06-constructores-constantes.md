# 6. Constructores del lenguaje y constantes en Dart

## 📚 Introducción

Dart permite definir constructores personalizados y constantes para inicializar objetos y valores inmutables.

## 📝 Explicación

### Constructores
- Constructor por defecto
- Constructores nombrados
- Constructores constantes (`const`)

### Constantes
- `const` para valores en tiempo de compilación
- `final` para valores en tiempo de ejecución

## 💻 Ejemplo práctico

```dart
class Punto {
  final int x, y;
  const Punto(this.x, this.y);

  Punto.origen() : x = 0, y = 0;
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

## 🏋️‍♂️ Ejercicios propuestos

1. Crea una clase `Rectangulo` con constructor por defecto y uno nombrado que cree un cuadrado.
2. Define una constante global para la gravedad.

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
const double gravedad = 9.81;
```

## ✅ Buenas prácticas

- Usa `const` siempre que sea posible para optimizar el uso de memoria.
- Prefiere constructores nombrados para claridad.

## ⚠️ Errores comunes

- Intentar modificar un objeto constante.
- No inicializar todas las variables finales en el constructor.
