# 6. Reemplazo y formateo de strings

## Introducción

El reemplazo y formateo de cadenas es esencial para limpiar, transformar y mostrar información textual de manera flexible. Dart provee métodos integrados y el paquete `intl` para formateo internacionalizado.

## Explicación

- `replaceAll(Pattern, String)`: reemplaza todas las ocurrencias.
- `replaceFirst(Pattern, String)`: reemplaza solo la primera ocurrencia.
- `replaceRange(start, end, replacement)`: reemplaza un rango de índices.
- `replaceAllMapped(Pattern, Function)`: reemplaza usando el match para generar el reemplazo.
- El paquete `intl` provee `NumberFormat`, `DateFormat` y `Bidi` para formateo avanzado.

## Ejemplo práctico

```dart
void main() {
  String texto = 'Dart es divertido';
  print(texto.replaceAll(' ', '-'));              // Dart-es-divertido
  print(texto.replaceFirst('divertido', 'potente')); // Dart es potente
  print(texto.replaceRange(0, 4, 'Flutter'));    // Flutter es divertido
}
```

## Ejemplo avanzado: replaceAllMapped

```dart
void main() {
  // Censurar numeros en un texto
  var texto = 'Llama al 123-456 o al 789-000 para mas info';
  var censurado = texto.replaceAllMapped(
    RegExp(r'\d{3}-\d{3}'),
    (_) => 'XXX-XXX',
  );
  print(censurado); // Llama al XXX-XXX o al XXX-XXX para mas info

  // Formatear camelCase a snake_case
  var camel = 'nombreDeUsuario';
  var snake = camel.replaceAllMapped(
    RegExp(r'[A-Z]'),
    (m) => '_${m.group(0)!.toLowerCase()}',
  );
  print(snake); // nombre_de_usuario
}
```

## Ejemplo avanzado: formateo con intl

```dart
import 'package:intl/intl.dart';

void main() {
  // Formateo de fechas
  var ahora = DateTime.now();
  print(DateFormat('dd/MM/yyyy').format(ahora));
  print(DateFormat('EEEE, d MMMM y', 'es').format(ahora));

  // Formateo de numeros
  var precio = 12345.678;
  print(NumberFormat('#,##0.00', 'es_MX').format(precio)); // 12,345.68
  print(NumberFormat.currency(locale: 'es_MX', symbol: '\$').format(precio));
}
```

## Ejemplo avanzado: formateo sin paquetes externos

```dart
void main() {
  // Padding de numeros
  String formatearEntero(int n, int ancho) => n.toString().padLeft(ancho, '0');
  print(formatearEntero(7, 3));   // 007
  print(formatearEntero(42, 5));  // 00042

  // Truncar y alinear texto
  String truncar(String s, int max) =>
      s.length > max ? '${s.substring(0, max - 3)}...' : s;
  print(truncar('Una cadena muy larga para mostrar', 20)); // Una cadena muy l...
}
```

## Ejercicios propuestos

1. Reemplaza todas las vocales de una cadena por asteriscos usando `replaceAllMapped`.
2. Formatea un número con dos decimales y separadores de miles.

### Soluciones

```dart
// Ejercicio 1
void main() {
  String texto = 'Dart es genial';
  var sinVocales = texto.replaceAll(RegExp(r'[aeiouAEIOU]'), '*');
  print(sinVocales); // D*rt *s g*n**l
}

// Ejercicio 2
import 'package:intl/intl.dart';
void main() {
  var n = 1234567.89;
  print(NumberFormat('#,##0.00').format(n)); // 1,234,567.89
}
```

## Buenas prácticas

- Usa expresiones regulares para reemplazos complejos con patrones.
- Prefiere el paquete `intl` para formateo de fechas y números orientado al usuario final.
- Usa interpolación para formateo simple en lugar de concatenación.

## Errores comunes

- No escapar caracteres especiales en expresiones regulares (usa raw strings `r'...'`).
- Usar formateo manual en lugar del paquete `intl` para fechas con locales.
- Confundir `replaceFirst` con `replaceAll` cuando se necesitan reemplazar todas las ocurrencias.
