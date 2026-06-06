# 4. Manejo seguro de contraseñas y datos sensibles

## 📚 Introducción

El manejo seguro de contraseñas y datos sensibles es clave para proteger la privacidad y la integridad de los usuarios.

## 📝 Explicación

- Nunca almacenes contraseñas en texto plano.
- Usa funciones hash seguras (ej. SHA-256, bcrypt).
- No muestres contraseñas en logs ni mensajes de error.
- Usa variables de entorno para datos sensibles.

## 💻 Ejemplo práctico

```dart
import 'dart:convert';
import 'package:crypto/crypto.dart';

String hashPassword(String password) {
  var bytes = utf8.encode(password);
  return sha256.convert(bytes).toString();
}

void main() {
  String pass = 'secreto123';
  print(hashPassword(pass));
}
```

## Ejemplo avanzado: uso de variables de entorno

```dart
import 'dart:io';
void main() {
  String? apiKey = Platform.environment['API_KEY'];
  if (apiKey == null) {
    print('API_KEY no definida');
  } else {
    print('API_KEY cargada');
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Hashea una contraseña usando SHA-256.
2. Lee una variable de entorno y muestra su valor.

### Soluciones

```dart
// Ejercicio 1
import 'dart:convert';
import 'package:crypto/crypto.dart';
String pass = 'clave';
print(sha256.convert(utf8.encode(pass)));

// Ejercicio 2
import 'dart:io';
print(Platform.environment['HOME']);
```

## ✅ Buenas prácticas

- Usa hash y salt para contraseñas.
- Protege las variables de entorno y archivos de configuración.

## ⚠️ Errores comunes

- Almacenar contraseñas en texto plano.
- Exponer datos sensibles en el código fuente.
