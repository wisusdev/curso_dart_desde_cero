# 3. Herencia

## 📚 Introducción

La herencia permite crear nuevas clases basadas en otras, reutilizando y extendiendo su funcionalidad.

## 📝 Explicación

- Se usa la palabra clave `extends` para heredar de una clase base.
- Las subclases pueden sobrescribir métodos y acceder a los de la superclase con `super`.

## 💻 Ejemplo práctico

```dart
class Animal {
  void hablar() => print('Hace un sonido');
}

class Perro extends Animal {
  @override
  void hablar() => print('Guau!');
}

void main() {
  var a = Animal();
  var p = Perro();
  a.hablar();
  p.hablar();
}
```

## Ejemplo avanzado: herencia múltiple con mixins

```dart
mixin Volador {
  void volar() => print('Estoy volando');
}

class Pajaro extends Animal with Volador {}

void main() {
  var piolin = Pajaro();
  piolin.hablar();
  piolin.volar();
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea una clase base `Vehiculo` y una subclase `Coche` que sobrescriba un método.
2. Usa `super` para llamar al método de la clase base.

### Soluciones

```dart
// Ejercicio 1 y 2
class Vehiculo {
  void encender() => print('Vehículo encendido');
}
class Coche extends Vehiculo {
  @override
  void encender() {
    super.encender();
    print('Coche listo para conducir');
  }
}
```

## ✅ Buenas prácticas

- Usa herencia solo cuando haya una relación "es-un".
- Prefiere composición sobre herencia excesiva.

## ⚠️ Errores comunes

- Sobrescribir métodos sin llamar a `super` cuando es necesario.
- Abusar de la herencia en vez de usar mixins o composición.
