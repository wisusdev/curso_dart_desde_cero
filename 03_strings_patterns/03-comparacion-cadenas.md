# 3. Comparación de cadenas

## 📚 Introducción

Comparar cadenas es fundamental para validar datos, buscar coincidencias o implementar lógica condicional.

## 📝 Explicación

- Se usa `==` para comparar el contenido de dos cadenas.
- El método `.compareTo()` retorna 0 si son iguales, <0 si la primera es menor, >0 si es mayor.
- El método `.toLowerCase()` o `.toUpperCase()` ayuda a comparar ignorando mayúsculas/minúsculas.

## 💻 Ejemplo práctico

```dart
void main() {
  String a = 'Dart';
  String b = 'dart';
  print(a == b); // false
  print(a.toLowerCase() == b.toLowerCase()); // true
  print(a.compareTo(b)); // -1
}
```

## Ejemplo avanzado

```dart
void main() {
  String clave = 'Secreta';
  String entrada = 'secreta';
  if (clave.toLowerCase() == entrada.toLowerCase()) {
    print('¡Acceso permitido!');
  } else {
    print('Acceso denegado.');
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Compara dos cadenas y muestra si son iguales, ignorando mayúsculas/minúsculas.
2. Ordena alfabéticamente dos cadenas usando `.compareTo()`.

### Soluciones

```dart
// Ejercicio 1
String a = 'Hola';
String b = 'hola';
print(a.toLowerCase() == b.toLowerCase());

// Ejercicio 2
String x = 'manzana';
String y = 'pera';
print(x.compareTo(y) < 0 ? '$x va antes' : '$y va antes');
```

## ✅ Buenas prácticas

- Normaliza las cadenas antes de comparar.
- Usa `==` para comparar contenido, no referencias.

## ⚠️ Errores comunes

- Comparar referencias en vez de contenido.
- No considerar mayúsculas/minúsculas.
