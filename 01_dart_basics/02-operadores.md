# 2. Operadores en Dart

## Introducción

Dart ofrece una amplia variedad de operadores para realizar operaciones matemáticas, lógicas, de comparación y de null safety. Dart 3.x no introduce operadores nuevos respecto a esta categoría, pero el operador `??` y `??=` son fundamentales con null safety obligatorio.

## Explicación

### Operadores aritméticos

- `+` Suma
- `-` Resta
- `*` Multiplicación
- `/` División (retorna double)
- `~/` División entera
- `%` Módulo (resto)

### Operadores de asignación

- `=` Asignación
- `+=`, `-=`, `*=`, `/=`, `~/=`, `%=`
- `??=` Asigna solo si la variable es null

### Operadores de comparación

- `==` Igualdad
- `!=` Diferente
- `>` Mayor que
- `<` Menor que
- `>=` Mayor o igual
- `<=` Menor o igual

### Operadores lógicos

- `&&` AND lógico
- `||` OR lógico
- `!` NOT lógico

### Operadores de null safety

- `??` Retorna el operando derecho si el izquierdo es null
- `?.` Acceso condicional a miembro (devuelve null si el objeto es null)
- `!` Assertion operator: fuerza no-null (lanza si es null)

### Operadores de tipo

- `is` Verifica el tipo
- `is!` Verifica que no sea el tipo
- `as` Casting de tipo

## Ejemplo práctico

```dart
void main() {
  int x = 10;
  int y = 3;
  print(x + y);  // 13
  print(x ~/ y); // 3
  print(x > y);  // true
  print(!(x == y)); // true

  // Null safety
  String? nombre;
  print(nombre ?? 'Sin nombre'); // Sin nombre
  nombre ??= 'Defecto';
  print(nombre); // Defecto
}
```

## Ejemplo avanzado: operadores de tipo

```dart
void main() {
  Object valor = 'Hola';
  if (valor is String) {
    print(valor.toUpperCase()); // tipo promovido a String
  }

  num n = 3.14;
  int entero = n.toInt();
  print(entero); // 3
}
```

## Ejemplo avanzado: operador cascade

```dart
class Builder {
  String resultado = '';
  void agregar(String s) { resultado += s; }
}

void main() {
  var b = Builder()
    ..agregar('Hola')
    ..agregar(' Mundo');
  print(b.resultado); // Hola Mundo
}
```

## Ejercicios propuestos

1. Calcula el área de un triángulo dados su base y altura.
2. Determina si un número es par o impar.
3. Usa el operador `??` para proporcionar un valor por defecto a una variable nulable.

### Soluciones

```dart
// Ejercicio 1
void main() {
  double base = 5;
  double altura = 3;
  double area = (base * altura) / 2;
  print('Area: $area');
}

// Ejercicio 2
void main() {
  int n = 8;
  print(n % 2 == 0 ? 'Par' : 'Impar');
}

// Ejercicio 3
void main() {
  String? ciudad;
  String resultado = ciudad ?? 'Ciudad desconocida';
  print(resultado);
}
```

## Buenas prácticas

- Usa paréntesis para agrupar operaciones y mejorar la legibilidad.
- Prefiere operadores compuestos para simplificar el código.
- Usa `??` en lugar de comprobaciones manuales de null.
- Evita el operador `!` (assertion) a menos que estés seguro de que el valor no es null.

## Errores comunes

- Confundir `/` (división real) con `~/` (división entera).
- Usar operadores lógicos con valores no booleanos.
- Usar `!` en valores que podrían ser null en producción.
