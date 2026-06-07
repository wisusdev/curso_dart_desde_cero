# 11. Garbage Collection en Dart

## Introducción

Dart gestiona la memoria automáticamente mediante un recolector de basura (GC), lo que simplifica el desarrollo y previene fugas de memoria. El GC de Dart utiliza un algoritmo generacional que optimiza la recolección de objetos de corta duración.

## Explicación

- El GC libera memoria de objetos que ya no tienen referencias activas.
- Los objetos en el heap son monitoreados por el GC.
- El programador no necesita liberar memoria manualmente.
- Dart usa un GC generacional con dos generaciones:
  - **Young generation (new space):** objetos recién creados; se recolectan frecuentemente y de forma rápida.
  - **Old generation (old space):** objetos que sobreviven varias recolecciones; se recolectan con menos frecuencia.
- Los objetos `const` en tiempo de compilación son canónicos: Dart reutiliza la misma instancia, reduciendo la presión sobre el GC.

## Ejemplo práctico

```dart
class Persona {
  String nombre;
  Persona(this.nombre);
}

void main() {
  var p = Persona('Ana');
  print(p.nombre);
  p = Persona('Luis'); // el objeto 'Ana' ya no tiene referencias y puede ser recolectado
}
```

## Ejemplo avanzado: presión de memoria y objetos de corta duración

```dart
void main() {
  // Cada iteracion crea un objeto que se vuelve elegible para GC inmediatamente
  for (int i = 0; i < 1000; i++) {
    var temp = List.filled(100, i);
    // temp sale de ambito al final de cada iteracion
  }
  print('Bucle completado');
}
```

## Ejemplo avanzado: evitar fugas con WeakReference

Dart 2.17+ introduce `WeakReference` para mantener una referencia a un objeto sin impedir su recolección:

```dart
void main() {
  var objeto = Object();
  var ref = WeakReference(objeto);

  print(ref.target != null); // true: objeto vivo

  objeto = Object(); // el objeto original puede ser recolectado
  // ref.target podria ser null en algun momento posterior al GC
}
```

## Ejercicios propuestos

1. Crea una clase y genera varias instancias dentro de una función; observa cuándo salen de ámbito.
2. Explica por qué los objetos `const` reducen la presión sobre el GC.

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
    // d sale de ambito al final de cada iteracion
    // el GC puede recolectarlos en el siguiente ciclo
  }
}

void main() {
  crearDatos();
  print('Datos creados y elegibles para GC');
}
```

Respuesta al ejercicio 2: los objetos `const` se crean una única vez en tiempo de compilación y se reutilizan (son canónicos). Esto significa que `const Punto(0, 0)` siempre devuelve la misma instancia, sin asignaciones en el heap en tiempo de ejecución, por lo que el GC no necesita recolectarlos.

## Buenas prácticas

- Elimina referencias a objetos grandes cuando no se necesiten (asigna null o deja que salgan de ámbito).
- Evita ciclos de referencias innecesarios entre objetos de larga vida.
- Usa `const` donde sea posible para reducir asignaciones en el heap.
- No bloquees el event loop con operaciones largas; esto puede retrasar la ejecución del GC.
- Para diagnóstico de memoria, usa Dart DevTools (Observatory).

## Errores comunes

- Mantener referencias innecesarias a objetos grandes en variables globales o estáticas.
- Pensar que el GC es inmediato: puede tardar en liberar memoria.
- Crear colecciones muy grandes dentro de bucles sin liberarlas entre iteraciones.
