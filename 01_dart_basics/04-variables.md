# 4. Variables en Dart

## 📚 Introducción

Las variables almacenan datos en memoria. Dart es fuertemente tipado, pero permite inferencia de tipos.

## 📝 Explicación

- Declaración explícita: `int edad = 30;`
- Inferencia de tipo: `var nombre = 'Ana';`
- Variables finales: `final` (asignación única en tiempo de ejecución)
- Constantes: `const` (asignación única en tiempo de compilación)

## 💻 Ejemplo práctico

```dart
void main() {
  int edad = 25;
  var nombre = 'Luis';
  final double pi = 3.1416;
  const int diasSemana = 7;
  print('$nombre tiene $edad años');
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Declara una variable para tu ciudad y otra para tu país.
2. Usa `final` y `const` para definir el valor de pi y el número de meses del año.

### Soluciones

```dart
// Ejercicio 1
void main() {
  var ciudad = 'Madrid';
  var pais = 'España';
  print('Ciudad: $ciudad, País: $pais');
}

// Ejercicio 2
void main() {
  final double pi = 3.1416;
  const int meses = 12;
  print('Pi: $pi, Meses: $meses');
}
```

## ✅ Buenas prácticas

- Usa nombres descriptivos y en minúscula para variables.
- Prefiere `final` y `const` para valores que no cambian.

## ⚠️ Errores comunes

- Intentar modificar una variable `final` o `const`.
- Declarar variables sin inicializarlas.
