# 5. Uso de HTTPS y certificados SSL en Dart

## 📚 Introducción

El uso de HTTPS y certificados SSL es esencial para proteger la comunicación entre cliente y servidor.

## 📝 Explicación

- Usa el paquete `http` para realizar peticiones seguras.
- Los certificados SSL validan la identidad del servidor.
- Puedes validar certificados personalizados usando `SecurityContext`.

## 💻 Ejemplo práctico

```dart
import 'package:http/http.dart' as http;
void main() async {
  var respuesta = await http.get(Uri.parse('https://api.github.com'));
  print(respuesta.statusCode);
}
```

## Ejemplo avanzado: uso de SecurityContext

```dart
import 'dart:io';
void main() {
  var contexto = SecurityContext();
  contexto.setTrustedCertificates('certificado.pem');
  // Usar contexto en un HttpClient personalizado
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Realiza una petición HTTPS a una API pública y muestra el código de estado.
2. Carga un certificado personalizado y úsalo en un cliente HTTP.

### Soluciones

```dart
// Ejercicio 1
import 'package:http/http.dart' as http;
void main() async {
  var r = await http.get(Uri.parse('https://jsonplaceholder.typicode.com/posts/1'));
  print(r.statusCode);
}

// Ejercicio 2
import 'dart:io';
var ctx = SecurityContext();
ctx.setTrustedCertificates('mi_cert.pem');
```

## ✅ Buenas prácticas

- Usa siempre HTTPS para proteger datos.
- Valida los certificados de los servidores.

## ⚠️ Errores comunes

- Aceptar certificados no válidos sin validación.
- Enviar datos sensibles por HTTP.
