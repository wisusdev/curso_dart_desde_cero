# 9. Mixins y with

## 📚 Introducción

Los mixins permiten reutilizar código entre clases sin usar herencia múltiple. Se combinan usando la palabra clave `with`.

## 📝 Explicación

- Un mixin es una clase sin constructores que se usa para compartir métodos.
- Se declara con `mixin` o como una clase normal sin constructores.
- Se aplica a una clase con `with`.

## 💻 Ejemplo práctico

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

## 🏋️‍♂️ Ejercicios propuestos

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

## ✅ Buenas prácticas

- Usa mixins para compartir funcionalidad entre clases no relacionadas.
- Evita lógica compleja en los mixins.

## ⚠️ Errores comunes

- Definir constructores en mixins.
- Abusar de la composición de mixins.
