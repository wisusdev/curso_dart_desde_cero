# 1. Sintaxis básica de Dart

## Introducción

Dart es un lenguaje moderno, orientado a objetos y fuertemente tipado, diseñado para ser fácil de aprender y eficiente para el desarrollo de aplicaciones multiplataforma. Su sintaxis es clara y concisa, similar a otros lenguajes como Java, JavaScript o C#. Desde Dart 3.0 el null safety es obligatorio y el lenguaje incorpora records, pattern matching y sealed classes.

## Explicación

- Cada instrucción termina con punto y coma `;`.
- Los bloques de código se delimitan con llaves `{}`.
- Los comentarios pueden ser de una línea (`//`) o multilínea (`/* ... */`).
- Dart es case-sensitive: distingue entre mayúsculas y minúsculas.
- La función `main()` es el punto de entrada y puede retornar `Future<void>` si necesita ser asíncrona.
- Dart 3.0+ requiere sound null safety: todas las variables son no nulables por defecto a menos que se declare explícitamente con `?`.

## Ejemplo básico

```dart
void main() {
  print('Hola, Dart!'); // Imprime en consola
}
```

## Ejemplo con main asíncrono

```dart
Future<void> main() async {
  await Future.delayed(Duration(seconds: 1));
  print('Hola con main asincrono');
}
```

## Records (Dart 3.0)

Los records son un nuevo tipo de datos que permiten agrupar valores sin definir una clase:

```dart
void main() {
  // Record posicional
  var punto = (1, 2);
  print(punto.$1); // 1
  print(punto.$2); // 2

  // Record nombrado
  var persona = (nombre: 'Ana', edad: 30);
  print(persona.nombre); // Ana
  print(persona.edad);   // 30
}
```

## Pattern Matching con if-case (Dart 3.0)

```dart
void main() {
  Object valor = 42;
  if (valor case int n when n > 0) {
    print('Entero positivo: $n');
  }
}
```

## Ejercicios propuestos

1. Escribe un programa que imprima tu nombre y tu edad.
2. Escribe un programa que sume dos números y muestre el resultado.
3. Declara un record con tu nombre y ciudad, e imprime sus campos.

### Soluciones

```dart
// Ejercicio 1
void main() {
  print('Nombre: Ana');
  print('Edad: 25');
}

// Ejercicio 2
void main() {
  int a = 5;
  int b = 7;
  print('La suma es: ${a + b}');
}

// Ejercicio 3
void main() {
  var info = (nombre: 'Ana', ciudad: 'Madrid');
  print('${info.nombre} vive en ${info.ciudad}');
}
```

## Buenas prácticas

- Usa nombres descriptivos para variables y funciones.
- Indenta correctamente tu código.
- Comenta solo lo necesario.
- Aprovecha el sistema de tipos para que el compilador detecte errores.
- Habilita análisis estático ejecutando `dart analyze` en el proyecto.

## Errores comunes

- Olvidar el punto y coma al final de una instrucción.
- No cerrar correctamente las llaves de un bloque.
- Usar variables sin inicializarlas (el compilador lo detectará con null safety activo).
- Intentar asignar `null` a una variable no nulable.
