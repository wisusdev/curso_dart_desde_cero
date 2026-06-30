# 4. Variables en Dart

## Introducción

Las variables almacenan datos en memoria. Dart es fuertemente tipado y desde Dart 3.0 el null safety es obligatorio: todas las variables son no nulables por defecto. El lenguaje también introduce el modificador `late` para inicialización diferida.

## Explicación

- Declaración explícita: `int edad = 30;`
- Inferencia de tipo: `var nombre = 'Ana';` (el tipo se infiere como `String`)
- Variables nulables: `String? ciudad;` (pueden ser null)
- Variables finales: `final` (asignación única en tiempo de ejecución)
- Constantes: `const` (asignación única en tiempo de compilación)
- Variables tardías: `late` (inicialización diferida, garantizas que tendrá valor antes de usarse)
- Variables `dynamic`: sin tipo estático (evitar su uso)

### Tipos primitivos

| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| `int` | Entero | `int x = 42;` |
| `double` | Flotante | `double pi = 3.14;` |
| `bool` | Booleano | `bool activo = true;` |
| `String` | Cadena de texto | `String s = 'hola';` |
| `num` | Entero o flotante | `num n = 5;` |

## Ejemplo práctico

```dart
void main() {
  int edad = 25;
  var nombre = 'Luis'; // inferido como String
  final double pi = 3.1416;
  const int diasSemana = 7;
  String? apodo; // puede ser null

  print('$nombre tiene $edad anos');
  print('Pi: $pi, Dias: $diasSemana, Apodo: ${apodo ?? 'sin apodo'}');
}
```

## Ejemplo avanzado: late y null safety

```dart
class Config {
  // late indica que se inicializara antes de usarse
  late String apiUrl;

  void init(String url) {
    apiUrl = url;
  }
}

void main() {
  var config = Config();
  config.init('https://api.ejemplo.com');
  print(config.apiUrl);
}
```

## Ejemplo avanzado: records como variables (Dart 3.0)

```dart
void main() {
  // Record posicional
  var punto = (10, 20);
  print('x=${punto.$1}, y=${punto.$2}');

  // Record nombrado
  var persona = (nombre: 'Ana', edad: 30);
  print('${persona.nombre} tiene ${persona.edad} anos');

  // Desestructuracion con pattern
  var (x, y) = (3, 4);
  print('x=$x, y=$y');
}
```

## Digit separators (Dart 3.6)

El guion bajo `_` puede usarse como separador visual en literales numéricos para mejorar la legibilidad. No afecta el valor:

```dart
void main() {
  // Enteros
  var millon = 1_000_000;
  var millones = 1_500_000_000;

  // Hexadecimal
  var colorRojo = 0xFF_00_00;

  // Binario
  var mascara = 0b1111_0000;

  // Flotantes
  var gravedad = 9.807_000;

  print(millon);   // 1000000
  print(colorRojo); // 16711680
  print(mascara);  // 240
}
```

## Wildcard variables `_` (Dart 3.7)

A partir de Dart 3.7, `_` es una variable especial de descarte: puede aparecer múltiples veces en el mismo ámbito sin conflicto de nombres, y su valor no es accesible. Es útil para ignorar partes de un patrón o un valor de retorno:

```dart
void main() {
  // Descartar un elemento de un record (pattern)
  var (_, segundo, _) = (1, 2, 3);
  print(segundo); // 2

  // Descartar el resultado de una expresión
  var _ = calcularAlgo(); // indica intención explícita de ignorar el resultado

  // Iterar sin usar el valor
  for (var _ in List.generate(3, (i) => i)) {
    print('tick');
  }
}

int calcularAlgo() => 42;
```

> Antes de Dart 3.7, declarar `_` dos veces en el mismo ámbito era un error de compilación. Ahora es un patrón válido y semánticamente claro.

## Ejercicios propuestos

1. Declara una variable para tu ciudad y otra para tu país.
2. Usa `final` y `const` para definir el valor de pi y el número de meses del año.
3. Declara una variable `late` en una clase y asígnala en un método.

### Soluciones

```dart
// Ejercicio 1
void main() {
  var ciudad = 'Madrid';
  var pais = 'Espana';
  print('Ciudad: $ciudad, Pais: $pais');
}

// Ejercicio 2
void main() {
  final double pi = 3.1416;
  const int meses = 12;
  print('Pi: $pi, Meses: $meses');
}

// Ejercicio 3
class Servicio {
  late String token;
  void autenticar(String t) => token = t;
}
void main() {
  var s = Servicio();
  s.autenticar('abc123');
  print(s.token);
}
```

## Buenas prácticas

- Usa nombres descriptivos y en camelCase para variables.
- Prefiere `final` y `const` para valores que no cambian.
- Usa tipos nulables (`?`) solo cuando el valor realmente puede ser null.
- Evita `dynamic` porque elimina las ventajas del sistema de tipos.
- Usa `late` con cuidado: lanzará `LateInitializationError` si se accede antes de inicializar.

## Errores comunes

- Intentar modificar una variable `final` o `const`.
- Acceder a una variable `late` antes de asignarle un valor.
- Usar `dynamic` de forma innecesaria perdiendo seguridad de tipos.
- Asumir que `var` en Dart es como `var` en JavaScript: una vez inferido el tipo, no puede cambiar.
