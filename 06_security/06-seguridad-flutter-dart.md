# 6. Seguridad en aplicaciones con Flutter/Dart

## 📚 Introducción

La seguridad en aplicaciones móviles y web con Flutter/Dart requiere medidas adicionales para proteger datos y usuarios.

## 📝 Explicación

- Usa almacenamiento seguro para credenciales (ej. flutter_secure_storage).
- Implementa autenticación y autorización robustas.
- Protege la comunicación con HTTPS y certificados válidos.
- Minimiza los permisos solicitados en apps móviles.

## 💻 Ejemplo práctico

```dart
// Uso de flutter_secure_storage
import 'package:flutter_secure_storage/flutter_secure_storage.dart';
final storage = FlutterSecureStorage();
await storage.write(key: 'token', value: 'abc123');
String? token = await storage.read(key: 'token');
```

## Ejemplo avanzado: autenticación con tokens

```dart
// Ejemplo conceptual
Future<bool> autenticar(String usuario, String pass) async {
  // Lógica de autenticación
  return usuario == 'admin' && pass == '1234';
}

void main() async {
  bool ok = await autenticar('admin', '1234');
  print(ok ? 'Acceso permitido' : 'Acceso denegado');
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Guarda y recupera un dato sensible usando flutter_secure_storage.
2. Implementa una función de autenticación básica.

### Soluciones

```dart
// Ejercicio 1
import 'package:flutter_secure_storage/flutter_secure_storage.dart';
final storage = FlutterSecureStorage();
await storage.write(key: 'clave', value: 'secreta');
String? clave = await storage.read(key: 'clave');

// Ejercicio 2
Future<bool> login(String user, String pass) async => user == 'user' && pass == 'pass';
```

## ✅ Buenas prácticas

- Usa almacenamiento seguro para datos sensibles.
- Limita los permisos y expón solo lo necesario.

## ⚠️ Errores comunes

- Almacenar tokens o contraseñas en texto plano.
- No validar la autenticidad del backend.
