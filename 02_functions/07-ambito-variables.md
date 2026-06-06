# 7. Ámbito de variables

## 📚 Introducción

El ámbito determina dónde es visible una variable. En Dart, existen ámbitos global, de función y de bloque.

## 📝 Explicación

- **Global:** Declarada fuera de cualquier función o clase.
- **De función:** Declarada dentro de una función.
- **De bloque:** Declarada dentro de un bloque `{}`.

## 💻 Ejemplo práctico

```dart
int global = 10;

void main() {
  int local = 20;
  if (true) {
    int bloque = 30;
    print(global + local + bloque);
  }
  // print(bloque); // Error: no visible aquí
}
```

## Ejemplo avanzado: variables shadowing

```dart
int valor = 1;

void main() {
  int valor = 2;
  print(valor); // 2
  {
    int valor = 3;
    print(valor); // 3
  }
  print(valor); // 2
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Declara una variable global, una local y una de bloque, e imprime sus valores.
2. Demuestra el shadowing de variables en diferentes ámbitos.

### Soluciones

```dart
// Ejercicio 1
int g = 1;
void main() {
  int l = 2;
  {
    int b = 3;
    print('$g, $l, $b');
  }
}

// Ejercicio 2
void main() {
  int x = 5;
  {
    int x = 10;
    print(x); // 10
  }
  print(x); // 5
}
```

## ✅ Buenas prácticas

- Limita el ámbito de las variables lo máximo posible.
- Evita variables globales innecesarias.

## ⚠️ Errores comunes

- Acceder a variables fuera de su ámbito.
- Declarar variables con el mismo nombre en ámbitos anidados sin necesidad.
