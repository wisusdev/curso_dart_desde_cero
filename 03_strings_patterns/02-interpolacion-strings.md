# 2. Interpolación de strings

## 📚 Introducción

La interpolación permite insertar valores de variables o expresiones dentro de una cadena, facilitando la construcción de mensajes dinámicos.

## 📝 Explicación

- Se usa el símbolo `$` para variables y `${}` para expresiones.
- Permite combinar texto y valores de manera legible.

## 💻 Ejemplo práctico

```dart
void main() {
  String nombre = 'Luis';
  int edad = 28;
  print('Hola, $nombre. Tienes $edad años.');
  print('El año próximo tendrás ${edad + 1} años.');
}
```

## Ejemplo avanzado

```dart
void main() {
  double precio = 19.99;
  int cantidad = 3;
  print('Total: ${precio * cantidad} €');
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea un mensaje que incluya tu nombre y tu comida favorita.
2. Muestra el resultado de una operación matemática dentro de una cadena.

### Soluciones

```dart
// Ejercicio 1
String nombre = 'Ana';
String comida = 'pizza';
print('Me llamo $nombre y me gusta la $comida.');

// Ejercicio 2
int a = 5, b = 7;
print('La suma de $a y $b es ${a + b}.');
```

## ✅ Buenas prácticas

- Usa interpolación en vez de concatenación para mayor claridad.
- Utiliza `${}` para expresiones complejas.

## ⚠️ Errores comunes

- Olvidar el símbolo `$` o las llaves en expresiones.
- Usar concatenación innecesaria.
