# 7. Métodos estáticos y variables estáticas

## 📚 Introducción

Los métodos y variables estáticas pertenecen a la clase y no a las instancias. Son útiles para utilidades y valores compartidos.

## 📝 Explicación

- Se declaran con la palabra clave `static`.
- Se accede a ellos usando el nombre de la clase.

## 💻 Ejemplo práctico

```dart
class Matematica {
  static const double pi = 3.1416;
  static int sumar(int a, int b) => a + b;
}

void main() {
  print(Matematica.pi);
  print(Matematica.sumar(2, 3));
}
```

## Ejemplo avanzado: contador de instancias

```dart
class Contador {
  static int total = 0;
  Contador() {
    total++;
  }
}

void main() {
  var a = Contador();
  var b = Contador();
  print(Contador.total); // 2
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea una clase con una variable estática que cuente cuántas instancias se han creado.
2. Implementa un método estático que convierta grados a radianes.

### Soluciones

```dart
// Ejercicio 1
class Instancias {
  static int total = 0;
  Instancias() { total++; }
}

// Ejercicio 2
class Angulo {
  static double aRadianes(double grados) => grados * 3.1416 / 180;
}
```

## ✅ Buenas prácticas

- Usa métodos estáticos para utilidades generales.
- Limita el uso de variables estáticas para evitar dependencias globales.

## ⚠️ Errores comunes

- Acceder a variables estáticas desde instancias.
- Abusar de lo estático en vez de usar instancias.
