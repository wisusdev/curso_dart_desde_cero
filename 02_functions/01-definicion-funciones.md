# 1. Definición de funciones en Dart

## 📚 Introducción

Las funciones son bloques de código reutilizables que realizan una tarea específica. En Dart, toda función pertenece a una clase o es una función de nivel superior.

## 📝 Explicación

- Sintaxis básica:
  ```dart
  tipo nombreFuncion([parámetros]) {
    // cuerpo
    return valor;
  }
  ```
- El tipo de retorno puede ser explícito o `void` si no retorna nada.
- Se pueden definir funciones dentro de otras funciones (funciones anidadas).

## 💻 Ejemplo práctico

```dart
void saludar() {
  print('¡Hola!');
}

int sumar(int a, int b) {
  return a + b;
}

void main() {
  saludar();
  print(sumar(3, 4));
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Escribe una función que reciba un nombre y lo imprima en mayúsculas.
2. Escribe una función que calcule el cuadrado de un número.

### Soluciones

```dart
// Ejercicio 1
void imprimirMayusculas(String nombre) {
  print(nombre.toUpperCase());
}

// Ejercicio 2
int cuadrado(int n) => n * n;
```

## ✅ Buenas prácticas

- Usa nombres descriptivos y verbos para funciones.
- Declara el tipo de retorno explícitamente.

## ⚠️ Errores comunes

- Olvidar el tipo de retorno.
- No retornar un valor cuando se espera uno.
