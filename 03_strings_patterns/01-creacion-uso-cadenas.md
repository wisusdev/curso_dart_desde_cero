# 1. Creación y uso de cadenas en Dart

## 📚 Introducción

Las cadenas (strings) en Dart son objetos de la clase `String` y permiten almacenar y manipular texto de manera eficiente. Son inmutables, lo que significa que no pueden ser modificadas después de su creación.

## 📝 Explicación

- Se pueden crear usando comillas simples (' '), dobles (" "), triples simples o dobles para cadenas multilínea.
- Dart soporta caracteres Unicode y emojis.

## 💻 Ejemplo práctico

```dart
void main() {
  String saludo = 'Hola, mundo';
  String multilinea = '''Esto es
una cadena
multilínea.''';
  String emoji = "😀";
  print(saludo);
  print(multilinea);
  print('Emoji: $emoji');
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea una cadena con tu nombre y otra con tu ciudad.
2. Crea una cadena multilínea que describa tus hobbies.

### Soluciones

```dart
// Ejercicio 1
String nombre = 'Ana';
String ciudad = 'Madrid';

// Ejercicio 2
String hobbies = '''
Leer
Programar
Viajar
''';
```

## ✅ Buenas prácticas

- Usa comillas simples para cadenas simples y dobles para cadenas con comillas simples internas.
- Prefiere cadenas multilínea para textos largos.

## ⚠️ Errores comunes

- Olvidar cerrar las comillas.
- Intentar modificar una cadena existente (son inmutables).
