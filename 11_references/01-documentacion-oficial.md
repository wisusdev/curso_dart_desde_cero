# 1. Documentación oficial de Dart

## 📚 Introducción

La documentación oficial es el recurso más confiable y actualizado para aprender y consultar sobre Dart.

## 🔗 Enlaces principales

- [Sitio oficial de Dart](https://dart.dev/)
- [API Docs](https://api.dart.dev/)
- [Guía de lenguaje](https://dart.dev/guides/language/language-tour)
- [Paquetes y pub.dev](https://pub.dev/)
- [Ejemplos oficiales](https://dart.dev/samples)

## 💡 Consejos de uso

- Consulta la documentación antes de buscar soluciones en foros.
- Usa la búsqueda para encontrar clases, métodos y ejemplos.
- Revisa las secciones de migración y novedades para estar actualizado.

## 🏋️‍♂️ Ejercicio propuesto

1. Busca en la documentación oficial cómo usar `Future` y escribe un ejemplo simple.

### Solución

```dart
Future<String> obtenerMensaje() async {
  await Future.delayed(Duration(seconds: 1));
  return '¡Hola desde el futuro!';
}

void main() async {
  print(await obtenerMensaje());
}
```

## ✅ Buenas prácticas

- Siempre verifica la versión de Dart de la documentación.
- Lee los ejemplos completos y prueba el código.

## ⚠️ Errores comunes

- Usar documentación desactualizada.
- No consultar las notas de migración al actualizar Dart.
