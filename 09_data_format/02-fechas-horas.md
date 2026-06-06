# 2. Fechas y horas en Dart

## 📚 Introducción

El manejo de fechas y horas es fundamental para muchas aplicaciones. Dart provee la clase `DateTime` y utilidades para manipular fechas y horas.

## 📝 Explicación

- `DateTime.now()` obtiene la fecha y hora actual.
- Se pueden crear fechas específicas y manipularlas.
- El paquete `intl` permite formatear fechas y horas.

## 💻 Ejemplo práctico básico

```dart
void main() {
  var ahora = DateTime.now();
  print(ahora);

  var cumple = DateTime(2025, 8, 11);
  print(cumple);

  var futuro = ahora.add(Duration(days: 10));
  print(futuro);
}
```

## Ejemplo avanzado: formateo con intl

```dart
import 'package:intl/intl.dart';

void main() {
  var ahora = DateTime.now();
  var formato = DateFormat('dd/MM/yyyy HH:mm');
  print(formato.format(ahora));
}
```

## Ejemplo avanzado: diferencias y zonas horarias

```dart
void main() {
  var inicio = DateTime(2025, 1, 1);
  var fin = DateTime(2025, 8, 11);
  var diferencia = fin.difference(inicio);
  print('Días: ${diferencia.inDays}');

  var utc = DateTime.now().toUtc();
  print('UTC: $utc');
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Calcula cuántos días faltan para el próximo año.
2. Formatea la fecha actual como `YYYY-MM-DD`.

### Soluciones

```dart
// Ejercicio 1
void main() {
  var hoy = DateTime.now();
  var proximo = DateTime(hoy.year + 1, 1, 1);
  print(proximo.difference(hoy).inDays);
}

// Ejercicio 2
import 'package:intl/intl.dart';
void main() {
  var hoy = DateTime.now();
  print(DateFormat('yyyy-MM-dd').format(hoy));
}
```

## ✅ Buenas prácticas

- Usa UTC para almacenar fechas en bases de datos.
- Usa el paquete `intl` para internacionalización.

## ⚠️ Errores comunes

- No considerar zonas horarias.
- Restar fechas sin usar `difference`.
