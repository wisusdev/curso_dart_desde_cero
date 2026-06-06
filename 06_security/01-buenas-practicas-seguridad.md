# 1. Buenas prácticas de seguridad en Dart

## 📚 Introducción

La seguridad es fundamental en cualquier aplicación. Dart ofrece herramientas y patrones para escribir código seguro y robusto.

## 📝 Explicación

- Mantén el código y dependencias actualizadas.
- Usa variables y métodos privados para limitar el acceso.
- Valida y sanitiza toda entrada de usuario.
- Usa HTTPS para todas las comunicaciones.
- Maneja errores y excepciones de forma controlada.

## 💻 Ejemplo práctico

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

## 🏋️‍♂️ Ejercicios propuestos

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

## ✅ Buenas prácticas

- Limita el acceso a datos sensibles.
- Usa logs para auditoría y monitoreo.

## ⚠️ Errores comunes

- Exponer información sensible en mensajes de error.
- No actualizar dependencias vulnerables.
