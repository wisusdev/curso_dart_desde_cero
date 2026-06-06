# 9. Configuración y entornos de ejecución en Dart

## 📚 Introducción

Dart puede ejecutarse en diferentes entornos: consola, web, móvil (Flutter) y servidores. Es importante configurar correctamente el entorno de desarrollo.

## 📝 Explicación

- Instala Dart SDK desde https://dart.dev/get-dart
- Usa editores como VS Code o IntelliJ con soporte para Dart.
- Ejecuta programas con `dart run archivo.dart`.
- Usa `dart create` para iniciar nuevos proyectos.
- Configura entornos virtuales y dependencias en `pubspec.yaml`.

## 💻 Ejemplo práctico

```bash
# Instalar Dart SDK (macOS)
brew tap dart-lang/dart
brew install dart

dart --version

dart create mi_app
cd mi_app
dart run
```

## 🏋️‍♂️ Ejercicios propuestos

1. Instala Dart en tu sistema y ejecuta un programa de ejemplo.
2. Crea un nuevo proyecto y agrega una dependencia.

### Soluciones

```bash
# Ejercicio 1
dart --version
echo "void main() => print('Hola Dart');" > hola.dart
dart run hola.dart

# Ejercicio 2
dart create demo
cd demo
echo "intl: ^0.18.0" >> pubspec.yaml
dart pub get
```

## ✅ Buenas prácticas

- Usa entornos separados para cada proyecto.
- Mantén el SDK y las dependencias actualizadas.

## ⚠️ Errores comunes

- No instalar el SDK correctamente.
- Olvidar actualizar dependencias tras cambios en `pubspec.yaml`.
