# 4. Interfaces y clases abstractas

## 📚 Introducción

Las interfaces y clases abstractas permiten definir contratos y comportamientos que deben implementar otras clases.

## 📝 Explicación

- Una clase abstracta se declara con `abstract` y puede tener métodos sin implementar.
- Cualquier clase puede ser usada como interfaz en Dart.
- Se implementa una interfaz con `implements`.

## 💻 Ejemplo práctico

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

## 🏋️‍♂️ Ejercicios propuestos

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

## ✅ Buenas prácticas

- Usa clases abstractas para definir contratos.
- Implementa todas las interfaces requeridas.

## ⚠️ Errores comunes

- No implementar todos los métodos de la interfaz.
- Instanciar clases abstractas directamente.
