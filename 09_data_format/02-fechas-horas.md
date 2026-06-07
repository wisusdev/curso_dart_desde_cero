# 2. Fechas y horas en Dart

## Introduccion

El manejo de fechas y horas es fundamental para muchas aplicaciones. Dart provee la clase `DateTime` y la clase `Duration` para crear, manipular y comparar fechas y tiempos. Para formateo con localizacion, el paquete `intl` es la solucion estandar.

## Explicacion

- `DateTime.now()` obtiene la fecha y hora actual en la zona horaria local.
- `DateTime.now().toUtc()` devuelve la fecha en UTC.
- `DateTime.parse(String)` convierte una cadena ISO 8601 a `DateTime`.
- `.toIso8601String()` serializa una fecha al formato ISO 8601, util para APIs y bases de datos.
- `Duration` representa intervalos de tiempo y se usa con `.add()`, `.subtract()` y `.difference()`.
- El paquete `intl` provee `DateFormat` para formatear fechas con soporte de multiples idiomas y regiones.

## Ejemplo practico basico

```dart
void main() {
  final ahora = DateTime.now();
  print(ahora); // 2025-08-11 10:30:00.000

  final cumple = DateTime(2025, 8, 11);
  print(cumple); // 2025-08-11 00:00:00.000

  final futuro = ahora.add(const Duration(days: 10));
  print(futuro);

  // Serializar y parsear ISO 8601
  final iso = ahora.toIso8601String();
  print(iso); // 2025-08-11T10:30:00.000
  final parseada = DateTime.parse(iso);
  print(parseada);
}
```

## Ejemplo: formateo con intl

Agrega `intl` en `pubspec.yaml`:

```yaml
dependencies:
  intl: ^0.19.0
```

```dart
import 'package:intl/intl.dart';

void main() {
  final ahora = DateTime.now();

  // Formato personalizado
  final formato = DateFormat('dd/MM/yyyy HH:mm');
  print(formato.format(ahora)); // 11/08/2025 10:30

  // Formato ISO 8601 (equivale a toIso8601String)
  print(DateFormat('yyyy-MM-dd').format(ahora)); // 2025-08-11

  // Formato con localizacion en espanol
  Intl.defaultLocale = 'es_MX';
  final formatoLocal = DateFormat.yMMMMd('es_MX');
  print(formatoLocal.format(ahora)); // 11 de agosto de 2025
}
```

## Ejemplo: diferencias, comparaciones y zonas horarias

```dart
void main() {
  final inicio = DateTime(2025, 1, 1);
  final fin = DateTime(2025, 8, 11);
  final diferencia = fin.difference(inicio);
  print('Dias: ${diferencia.inDays}'); // 222

  // Comparaciones
  print(fin.isAfter(inicio));  // true
  print(inicio.isBefore(fin)); // true

  // Zonas horarias
  final local = DateTime.now();
  final utc = local.toUtc();
  print('Local: $local');
  print('UTC:   $utc');

  // Convertir de UTC a local
  final deVuelta = utc.toLocal();
  print('De vuelta a local: $deVuelta');
}
```

## Ejemplo: Duration en detalle

```dart
void main() {
  const duracion = Duration(hours: 2, minutes: 30, seconds: 15);
  print(duracion.inMinutes);  // 150
  print(duracion.inSeconds);  // 9015

  final ahora = DateTime.now();
  final limite = ahora.add(const Duration(hours: 1));
  print(DateTime.now().isBefore(limite)); // true

  // Calcular dias hasta fin de anio
  final hoy = DateTime.now();
  final finAnio = DateTime(hoy.year + 1, 1, 1);
  final diasRestantes = finAnio.difference(hoy).inDays;
  print('Dias restantes del anio: $diasRestantes');
}
```

## Ejercicios propuestos

1. Calcula cuantos dias faltan para el primero de enero del proximo anio.
2. Formatea la fecha actual como `yyyy-MM-dd` y como texto legible en espanol.
3. Parsea la cadena `"2025-03-15T08:00:00Z"` y conviertela a hora local.

### Soluciones

```dart
// Ejercicio 1
void main() {
  final hoy = DateTime.now();
  final proximo = DateTime(hoy.year + 1, 1, 1);
  print('Dias restantes: ${proximo.difference(hoy).inDays}');
}

// Ejercicio 2
import 'package:intl/intl.dart';
void main() {
  final hoy = DateTime.now();
  print(DateFormat('yyyy-MM-dd').format(hoy));
  Intl.defaultLocale = 'es_MX';
  print(DateFormat.yMMMMd('es_MX').format(hoy));
}

// Ejercicio 3
void main() {
  final utc = DateTime.parse('2025-03-15T08:00:00Z');
  final local = utc.toLocal();
  print('UTC:   $utc');
  print('Local: $local');
}
```

## Buenas practicas

- Almacena fechas siempre en UTC en bases de datos y APIs; convierte a hora local solo en la capa de presentacion.
- Usa `.toIso8601String()` para serializar fechas; es el formato estandar para APIs REST.
- Usa `Duration` para calcular diferencias en lugar de restar campos individuales como dias o meses.
- Usa `intl` con la configuracion de locale correcta para formatear fechas destinadas a usuarios finales.
- No compares fechas con `==` a menos que ambas tengan la misma zona horaria y precision.

## Errores comunes

- No considerar zonas horarias y mezclar fechas UTC con fechas locales.
- Restar campos individuales (p. ej., `fin.day - inicio.day`) en lugar de usar `.difference()`.
- Parsear fechas con un formato fijo sin manejar `FormatException`.
- Mostrar fechas en formato ISO directamente al usuario sin pasar por `DateFormat`.
