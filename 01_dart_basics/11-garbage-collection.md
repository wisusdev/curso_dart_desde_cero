# 11. Garbage Collection en Dart

## 📚 Introducción

Dart gestiona la memoria automáticamente mediante un recolector de basura (GC), lo que simplifica el desarrollo y previene fugas de memoria.

## 📝 Explicación

- El GC libera memoria de objetos que ya no tienen referencias.
- Los objetos en el heap son monitoreados por el GC.
- El programador no necesita liberar memoria manualmente.

## 💻 Ejemplo práctico

```dart
class Persona {
  String nombre;
  Persona(this.nombre);
}

void main() {
  var p = Persona('Ana');
  print(p.nombre);
  p = Persona('Luis'); // El objeto anterior puede ser recolectado
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea una clase y genera varias instancias dentro de una función.
2. Observa el uso de memoria antes y después de eliminar referencias.

### Soluciones

```dart
// Ejercicio 1
class Dato {
  int valor;
  Dato(this.valor);
}

void crearDatos() {
  for (int i = 0; i < 1000; i++) {
    var d = Dato(i);
  }
}

void main() {
  crearDatos();
  print('Datos creados');
}
```

## ✅ Buenas prácticas

- Elimina referencias a objetos grandes cuando no se necesiten.
- Evita ciclos de referencias innecesarios.

## ⚠️ Errores comunes

- Mantener referencias innecesarias a objetos.
- Pensar que el GC es inmediato (puede tardar en liberar memoria).
