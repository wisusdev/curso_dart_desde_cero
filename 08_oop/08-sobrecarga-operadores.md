# 8. Sobrecarga de operadores

## 📚 Introducción

Dart permite sobrecargar operadores para personalizar el comportamiento de las clases al usar operadores como `+`, `-`, `==`, etc.

## 📝 Explicación

- Se sobrecargan implementando métodos especiales como `operator +`.
- Permite operaciones intuitivas entre objetos personalizados.

## 💻 Ejemplo práctico

```dart
class Vector {
  final int x, y;
  Vector(this.x, this.y);
  Vector operator +(Vector otro) => Vector(x + otro.x, y + otro.y);
  @override
  String toString() => '($x, $y)';
}

void main() {
  var a = Vector(1, 2);
  var b = Vector(3, 4);
  print(a + b); // (4, 6)
}
```

## Ejemplo avanzado: igualdad personalizada

```dart
class Punto {
  final int x, y;
  Punto(this.x, this.y);
  @override
  bool operator ==(Object otro) =>
      otro is Punto && x == otro.x && y == otro.y;
  @override
  int get hashCode => x.hashCode ^ y.hashCode;
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Sobrecarga el operador `*` para una clase `Escalar` que multiplique un valor.
2. Implementa el operador `==` para comparar dos objetos por un atributo.

### Soluciones

```dart
// Ejercicio 1
class Escalar {
  int valor;
  Escalar(this.valor);
  Escalar operator *(int n) => Escalar(valor * n);
}

// Ejercicio 2
class Persona {
  String nombre;
  Persona(this.nombre);
  @override
  bool operator ==(Object otro) => otro is Persona && nombre == otro.nombre;
  @override
  int get hashCode => nombre.hashCode;
}
```

## ✅ Buenas prácticas

- Sobrecarga solo los operadores necesarios.
- Mantén la semántica esperada de los operadores.

## ⚠️ Errores comunes

- No implementar `hashCode` junto con `==`.
- Sobrecargar operadores de forma confusa.
