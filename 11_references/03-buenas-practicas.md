# 3. Buenas practicas generales

## Introduccion

Adoptar buenas practicas mejora la calidad, mantenibilidad y escalabilidad de los proyectos en Dart. Esta seccion sintetiza las recomendaciones de Effective Dart, Very Good Ventures y patrones comunes en proyectos Dart 3.x.

## Estilo y formato

- Usa `dart format` antes de cada commit; configuralo como hook de pre-commit o en el CI.
- Usa `dart analyze` continuamente; resuelve todos los warnings, no solo los errores.
- Usa `dart fix --apply` para aplicar correcciones automaticas sugeridas por el analizador.
- Sigue las convenciones de nombres de Effective Dart:
  - `lowerCamelCase` para variables, funciones y parametros.
  - `UpperCamelCase` para clases, enums, typedefs y extension names.
  - `snake_case` para nombres de archivos y directorios.
  - `SCREAMING_SNAKE_CASE` para constantes de nivel superior (opc. `lowerCamelCase` tambien es valido).

```bash
# Configurar dart format como hook de git
dart format --output=none --set-exit-if-changed .
```

## Diseno de codigo

- Aplica el principio DRY (Don't Repeat Yourself): extrae logica repetida en funciones o clases.
- Prefiere la inmutabilidad: usa `final` para campos de clase y `const` cuando el valor es conocido en compilacion.
- Usa `sealed class` para modelar dominios cerrados y obtener exhaustividad en pattern matching.
- Prefiere composicion sobre herencia profunda; usa mixins para compartir comportamiento.
- Usa records para datos estructurados simples que no necesitan metodos ni identidad de objeto.

```dart
// Inmutabilidad con final y const
final class Punto {
  const Punto(this.x, this.y);
  final double x;
  final double y;
}

// Record para dato simple
typedef RangoFecha = ({DateTime inicio, DateTime fin});
```

## Manejo de errores

- Usa tipos de excepcion especificos en lugar de capturar `Exception` genericamente.
- Define excepciones propias del dominio para errores esperados.
- Usa `sealed class` + pattern matching para resultados que pueden ser exito o error.
- Nunca silencies excepciones con un `catch` vacio.

```dart
// Resultado tipado sin excepciones
sealed class Resultado<T> {}

final class Exito<T> extends Resultado<T> {
  const Exito(this.valor);
  final T valor;
}

final class Fallo<T> extends Resultado<T> {
  const Fallo(this.mensaje);
  final String mensaje;
}

Resultado<String> parsearEmail(String input) {
  if (input.contains('@')) return Exito(input.toLowerCase());
  return Fallo('Email invalido: $input');
}

void main() {
  switch (parsearEmail('ana@ejemplo.com')) {
    case Exito(:final valor):
      print('Email valido: $valor');
    case Fallo(:final mensaje):
      print('Error: $mensaje');
  }
}
```

## Documentacion

- Documenta con `///` (triple slash) todas las clases, metodos publicos y constantes exportadas.
- Escribe el proposito en la primera linea; usa parrafos adicionales para detalles.
- Incluye ejemplos en la documentacion cuando el uso no es obvio.

```dart
/// Calcula el factorial de [n].
///
/// Lanza [ArgumentError] si [n] es negativo.
/// Ejemplo:
/// ```dart
/// print(factorial(5)); // 120
/// ```
int factorial(int n) {
  if (n < 0) throw ArgumentError.value(n, 'n', 'Debe ser no negativo');
  return n == 0 ? 1 : n * factorial(n - 1);
}
```

## Pruebas

- Escribe pruebas unitarias para toda la logica de negocio.
- Usa el paquete `test` de Dart para pruebas unitarias.
- Usa `mocktail` o `mockito` para simular dependencias externas.
- Sigue el patron AAA: Arrange (preparar), Act (ejecutar), Assert (verificar).

```dart
import 'package:test/test.dart';

int sumar(int a, int b) => a + b;

void main() {
  group('sumar', () {
    test('suma dos positivos', () {
      expect(sumar(2, 3), equals(5));
    });

    test('suma con negativo', () {
      expect(sumar(-1, 4), equals(3));
    });

    test('suma dos ceros', () {
      expect(sumar(0, 0), isZero);
    });
  });
}
```

```bash
# Ejecutar pruebas
dart test

# Con cobertura
dart test --coverage=coverage
dart pub global run coverage:format_coverage --lcov --in=coverage --out=coverage/lcov.info
```

## Dependencias y pubspec

- Especifica rangos de version en lugar de versiones exactas: `^1.2.0`.
- Separa claramente `dependencies` de `dev_dependencies`.
- Ejecuta `dart pub outdated` periodicamente y actualiza con cuidado.
- Revisa las licencias de las dependencias antes de incluirlas en proyectos comerciales.

```yaml
environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  http: ^1.2.0
  intl: ^0.19.0

dev_dependencies:
  test: ^1.25.0
  very_good_analysis: ^6.0.0
```

## Ejercicio propuesto

1. Refactoriza una funcion que hace una llamada HTTP y devuelve `dynamic` para que use un `sealed class Resultado<T>` y maneje correctamente los casos de exito y error.

## Buenas practicas de revision

- Haz revisiones de codigo en equipo (code review) antes de mergear cambios.
- Automatiza linting, formateo y pruebas en el pipeline de CI.
- Usa `dart analyze --fatal-infos` en CI para mantener el codigo limpio.

## Errores comunes

- No documentar el codigo con la excusa de que "es obvio".
- Ignorar warnings del analizador hasta que se acumulan decenas.
- No escribir pruebas por falta de tiempo; la deuda tecnica crece rapidamente.
- Copiar dependencias sin verificar su mantenimiento o licencia.
