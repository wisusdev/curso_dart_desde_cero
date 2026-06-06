# 5. Excepciones y manejo de errores

## 📚 Introducción

El manejo de errores es esencial para aplicaciones robustas. Dart usa excepciones para señalar errores y permite capturarlas y gestionarlas.

## 📝 Explicación

- Usa `try`, `catch`, `finally` para manejar errores.
- Puedes lanzar excepciones con `throw`.
- Se pueden definir excepciones personalizadas.

## 💻 Ejemplo práctico

```dart
void main() {
  try {
    int x = int.parse('abc');
  } catch (e) {
    print('Error: $e');
  } finally {
    print('Fin del intento');
  }
}
```

## Ejemplo avanzado: excepción personalizada

```dart
class MiExcepcion implements Exception {
  final String mensaje;
  MiExcepcion(this.mensaje);
  @override
  String toString() => 'MiExcepcion: $mensaje';
}

void main() {
  try {
    throw MiExcepcion('Ocurrió un error grave');
  } catch (e) {
    print(e);
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Lanza una excepción si un número es negativo.
2. Crea una excepción personalizada para un error de validación.

### Soluciones

```dart
// Ejercicio 1
void verificar(int n) {
  if (n < 0) throw Exception('Negativo');
}

// Ejercicio 2
class ErrorValidacion implements Exception {
  final String msg;
  ErrorValidacion(this.msg);
  @override
  String toString() => 'ErrorValidacion: $msg';
}
```

## ✅ Buenas prácticas

- Captura solo las excepciones que puedas manejar.
- Usa excepciones personalizadas para casos específicos.

## ⚠️ Errores comunes

- No manejar excepciones críticas.
- Capturar todas las excepciones sin procesarlas.
