# 7. Namespaces y organización del código en Dart

## Introducción

Dart permite organizar el código en librerías y partes, facilitando la reutilización y el mantenimiento. A partir de Dart 3.x se recomienda el uso de `package:` imports sobre `part`/`part of` para proyectos medianos y grandes.

## Explicación

### Librerías

- Cada archivo Dart es una librería.
- Se pueden importar librerías con `import`.
- Alias de librería con `as`.
- Exportar solo lo necesario con `show` y `hide`.
- Las librerías del SDK se importan con el prefijo `dart:`.
- Los paquetes externos y propios usan el prefijo `package:`.

### Partes

- Permiten dividir una librería en varios archivos.
- Se usa `part` y `part of`.
- Útil principalmente en code generation (por ejemplo, con `drift` o `json_serializable`).

### Exports

- Un archivo puede reexportar otros con `export 'archivo.dart';`.
- Permite crear una API pública limpia para el paquete.

## Ejemplo práctico

**main.dart**
```dart
import 'utilidades.dart' as util;
import 'dart:math' show Random;

void main() {
  util.saludar('Mundo');
  var r = Random();
  print(r.nextInt(10));
}
```

**utilidades.dart**
```dart
void saludar(String nombre) {
  print('Hola, $nombre!');
}
```

## Ejemplo avanzado: show, hide y alias

```dart
// Solo importa lo que necesitas
import 'dart:convert' show jsonEncode, jsonDecode;

// Oculta lo que no necesitas
import 'dart:math' hide Random;

void main() {
  print(jsonEncode({'clave': 'valor'}));
  print(pi); // de dart:math
}
```

## Ejemplo avanzado: export para API publica

**src/modelos.dart**
```dart
class Usuario {
  final String nombre;
  Usuario(this.nombre);
}
```

**mi_paquete.dart** (barrel file)
```dart
export 'src/modelos.dart';
export 'src/servicios.dart';
```

**uso_externo.dart**
```dart
import 'package:mi_paquete/mi_paquete.dart';

void main() {
  var u = Usuario('Ana');
  print(u.nombre);
}
```

## Ejemplo avanzado: part (uso en code generation)

**mi_db.dart**
```dart
part 'mi_db.g.dart'; // generado automáticamente por drift/build_runner
```

**secundaria.dart** (uso manual, menos frecuente hoy)
```dart
part of 'principal.dart';
void mensaje() => print('Parte secundaria');
```

## Ejercicios propuestos

1. Crea una librería con una función que calcule el área de un círculo e impórtala usando alias.
2. Crea un barrel file que exporte dos archivos de modelos.

### Soluciones

**area.dart**
```dart
double areaCirculo(double radio) => 3.1416 * radio * radio;
```

**main.dart**
```dart
import 'area.dart' as geo;
void main() {
  print(geo.areaCirculo(2));
}
```

**modelos.dart** (barrel)
```dart
export 'src/usuario.dart';
export 'src/producto.dart';
```

## Buenas prácticas

- Usa alias (`as`) para evitar conflictos de nombres entre librerías.
- Exporta solo lo que forma parte de la API pública.
- Prefiere barrel files (`export`) sobre `part`/`part of` para organizar librerías propias.
- Reserva `part`/`part of` para archivos generados automáticamente.

## Errores comunes

- Olvidar actualizar las rutas de importación al mover archivos.
- Usar `part` entre librerías completamente independientes.
- Importar librerías internas (`src/`) desde fuera del paquete.
