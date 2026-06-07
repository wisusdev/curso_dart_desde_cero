# 1. Buenas prácticas de seguridad en Dart

## Introducción

La seguridad es fundamental en cualquier aplicación. Dart ofrece herramientas y patrones para escribir código seguro y robusto.

## Explicación

- Mantén el código y dependencias actualizadas.
- Usa variables y métodos privados para limitar el acceso.
- Valida y sanitiza toda entrada de usuario.
- Usa HTTPS para todas las comunicaciones.
- Maneja errores y excepciones de forma controlada.

## Ejemplo práctico

```dart
// Ejemplo de encapsulamiento
class Usuario {
  String _password;
  Usuario(this._password);
  bool verificarPassword(String pass) => pass == _password;
}

void main() {
  var user = Usuario('secreto123');
  print(user.verificarPassword('secreto123'));
}
```

## Ejemplo avanzado: control de acceso y logs

```dart
class Logger {
  void log(String mensaje) {
    // Aquí se podría escribir a un archivo seguro
    print('[LOG] $mensaje');
  }
}

void main() {
  var logger = Logger();
  logger.log('Intento de acceso fallido');
}
```

## ‍ Ejercicios propuestos

1. Implementa una clase que solo permita modificar una propiedad si se pasa una clave correcta.
2. Crea un sistema de logs que registre solo eventos críticos.

### Soluciones

```dart
// Ejercicio 1
class Seguro {
  String _clave = '1234';
  int _valor = 0;
  void setValor(int v, String clave) {
    if (clave == _clave) _valor = v;
  }
  int get valor => _valor;
}

// Ejercicio 2
class Log {
  void log(String msg, {bool critico = false}) {
    if (critico) print('[CRITICO] $msg');
  }
}
```

## Análisis estático de seguridad

Dart incluye herramientas integradas para detectar problemas antes de ejecutar:

```bash
# Analiza el código en busca de errores y advertencias
dart analyze

# Aplica correcciones automáticas sugeridas por el analizador
dart fix --apply

# Audita las dependencias del proyecto en busca de vulnerabilidades conocidas
dart pub audit
```

## Gestión segura de dependencias

```yaml
# pubspec.yaml: usa rangos de versión acotados
dependencies:
  http: ^1.2.0          # acepta parches y menores compatibles
  crypto: ^3.0.3

dev_dependencies:
  lints: ^4.0.0         # reglas de lint oficiales de Dart
```

- Ejecuta `dart pub outdated` regularmente para detectar versiones desactualizadas.
- Revisa el `CHANGELOG` de cada dependencia antes de actualizar versiones mayores.

## Principio de mínimo privilegio en código

```dart
// Mal: exponer la lista interna directamente
class Repositorio {
  final List<String> datos = [];
}

// Bien: exponer solo una vista de solo lectura
class Repositorio {
  final _datos = <String>[];
  List<String> get datos => List.unmodifiable(_datos);
  void agregar(String item) => _datos.add(item);
}
```

## Buenas prácticas

- Limita el acceso a datos sensibles; nunca los expongas en logs ni mensajes de error.
- Usa `dart analyze` y `dart fix` como parte del proceso de CI/CD.
- Ejecuta `dart pub audit` en cada release para detectar vulnerabilidades en dependencias.
- Aplica el principio de mínimo privilegio: expón la interfaz mínima necesaria.
- Prefiere `List.unmodifiable`, `Map.unmodifiable` para colecciones compartidas.

## Errores comunes

- Exponer información sensible (tokens, contraseñas, stack traces) en mensajes de error públicos.
- No actualizar dependencias vulnerables.
- Confiar en datos del entorno sin validarlos (variables de entorno, argumentos de línea de comandos).
