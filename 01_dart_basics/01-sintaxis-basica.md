# 1. Sintaxis básica de Dart

## 📚 Introducción

Dart es un lenguaje moderno, orientado a objetos y fuertemente tipado, diseñado para ser fácil de aprender y eficiente para el desarrollo de aplicaciones multiplataforma. Su sintaxis es clara y concisa, similar a otros lenguajes como Java, JavaScript o C#.

## 📝 Explicación

- Cada instrucción termina con punto y coma `;`.
- Los bloques de código se delimitan con llaves `{}`.
- Los comentarios pueden ser de una línea (`//`) o multilínea (`/* ... */`).
- Dart es case-sensitive: distingue entre mayúsculas y minúsculas.

## 💻 Ejemplo básico

```dart
void main() {
  print('¡Hola, Dart!'); // Imprime en consola
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Escribe un programa que imprima tu nombre y tu edad.
2. Escribe un programa que sume dos números y muestre el resultado.

### Soluciones

```dart
// Ejercicio 1
void main() {
  print('Nombre: Ana');
  print('Edad: 25');
}

// Ejercicio 2
void main() {
  int a = 5;
  int b = 7;
  print('La suma es: ${a + b}');
}
```

## ✅ Buenas prácticas

- Usa nombres descriptivos para variables y funciones.
- Indenta correctamente tu código.
- Comenta solo lo necesario.

## ⚠️ Errores comunes

- Olvidar el punto y coma al final de una instrucción.
- No cerrar correctamente las llaves de un bloque.
- Usar variables sin inicializarlas.
