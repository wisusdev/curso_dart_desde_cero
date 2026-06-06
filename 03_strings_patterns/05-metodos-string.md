# 5. Métodos útiles de la clase String

## 📚 Introducción

La clase `String` en Dart ofrece numerosos métodos para trabajar con texto de forma eficiente y expresiva.

## 📝 Explicación

- `length`: longitud de la cadena
- `contains(subcadena)`: verifica si contiene una subcadena
- `startsWith`, `endsWith`: verifica el inicio o fin
- `indexOf`, `lastIndexOf`: posición de una subcadena
- `toUpperCase`, `toLowerCase`: cambia el caso
- `padLeft`, `padRight`: rellena la cadena

## 💻 Ejemplo práctico

```dart
void main() {
  String texto = 'Dart es genial';
  print(texto.length);
  print(texto.contains('genial'));
  print(texto.startsWith('Dart'));
  print(texto.endsWith('genial'));
  print(texto.indexOf('e'));
  print(texto.toUpperCase());
  print(texto.padLeft(20, '*'));
}
```

## Ejemplo avanzado

```dart
void main() {
  String codigo = '123'.padLeft(5, '0');
  print(codigo); // 00123
  String frase = 'Hola mundo mundo';
  print(frase.replaceFirst('mundo', 'Dart'));
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Verifica si una cadena empieza y termina con la misma letra.
2. Rellena una cadena con ceros a la izquierda hasta tener 8 caracteres.

### Soluciones

```dart
// Ejercicio 1
String palabra = 'arenera';
print(palabra.startsWith(palabra[0]) && palabra.endsWith(palabra[0]));

// Ejercicio 2
String numero = '123';
print(numero.padLeft(8, '0'));
```

## ✅ Buenas prácticas

- Consulta la documentación oficial para descubrir más métodos.
- Usa métodos encadenados para operaciones complejas.

## ⚠️ Errores comunes

- No validar la existencia de subcadenas antes de operar.
- Usar métodos incorrectos para el propósito deseado.
