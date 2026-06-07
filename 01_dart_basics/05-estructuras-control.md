# 5. Estructuras de control en Dart

## Introducción

Las estructuras de control permiten modificar el flujo de ejecución de un programa: condicionales, bucles y control de errores. Dart 3.0 introduce switch expressions y pattern matching que amplían significativamente las posibilidades de los condicionales.

## Explicación

### Condicionales
- `if`, `else if`, `else`
- `switch` clásico con `case` y `default`
- Switch expression (Dart 3.0): retorna un valor directamente
- `if-case` (Dart 3.0): desestructura y comprueba en un solo paso

### Bucles
- `for`, `while`, `do-while`
- Bucles sobre colecciones: `for-in`

### Control de errores
- `try`, `catch`, `finally`, `throw`

## Ejemplo práctico

```dart
void main() {
  int edad = 18;
  if (edad >= 18) {
    print('Mayor de edad');
  } else {
    print('Menor de edad');
  }

  for (int i = 0; i < 3; i++) {
    print('Iteracion $i');
  }

  var lista = [1, 2, 3];
  for (var n in lista) {
    print(n);
  }

  try {
    int.parse('abc');
  } catch (e) {
    print('Error: $e');
  }
}
```

## Ejemplo avanzado: switch expression (Dart 3.0)

Las switch expressions retornan un valor y son exhaustivas (el compilador verifica que todos los casos sean cubiertos):

```dart
void main() {
  String estado = 'activo';

  String mensaje = switch (estado) {
    'activo'   => 'Usuario activo',
    'inactivo' => 'Usuario inactivo',
    'baneado'  => 'Usuario baneado',
    _          => 'Estado desconocido',
  };
  print(mensaje);
}
```

## Ejemplo avanzado: pattern matching con switch y guard clauses

```dart
void describir(Object valor) {
  switch (valor) {
    case int n when n < 0:
      print('Entero negativo: $n');
    case int n:
      print('Entero no negativo: $n');
    case String s when s.isEmpty:
      print('Cadena vacia');
    case String s:
      print('Cadena: $s');
    default:
      print('Otro tipo');
  }
}

void main() {
  describir(-5);
  describir(42);
  describir('');
  describir('Hola');
}
```

## Ejemplo avanzado: if-case (Dart 3.0)

```dart
void main() {
  Object datos = (nombre: 'Ana', edad: 30);

  if (datos case (nombre: String n, edad: int e)) {
    print('Nombre: $n, Edad: $e');
  }
}
```

## Ejercicios propuestos

1. Escribe un programa que imprima los números del 1 al 10 usando un bucle.
2. Usa una switch expression para clasificar una nota numérica en A, B, C o F.
3. Usa `if-case` para extraer el valor de un record posicional.

### Soluciones

```dart
// Ejercicio 1
void main() {
  for (int i = 1; i <= 10; i++) {
    print(i);
  }
}

// Ejercicio 2
void main() {
  int nota = 85;
  String grado = switch (nota) {
    >= 90 => 'A',
    >= 80 => 'B',
    >= 70 => 'C',
    _     => 'F',
  };
  print(grado); // B
}

// Ejercicio 3
void main() {
  var punto = (3, 4);
  if (punto case (int x, int y)) {
    print('x=$x, y=$y');
  }
}
```

## Buenas prácticas

- Usa bloques `{}` incluso para instrucciones simples dentro de `if`/`for`.
- Maneja siempre las excepciones posibles.
- Prefiere switch expressions sobre switch statements cuando necesites retornar un valor.
- Usa guard clauses (`when`) en patterns para condiciones adicionales.
- En switch con sealed classes, aprovecha la exhaustividad del compilador.

## Errores comunes

- Olvidar el `break` en los `case` de un switch statement clásico.
- Bucle infinito por condiciones incorrectas.
- No agregar el caso `_` (default) en switch expressions cuando el tipo no es exhaustivo.
