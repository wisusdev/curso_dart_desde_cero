# 2. Operadores en Dart

## 📚 Introducción

Dart ofrece una amplia variedad de operadores para realizar operaciones matemáticas, lógicas y de comparación.

## 📝 Explicación

### Operadores aritméticos

- `+` Suma
- `-` Resta
- `*` Multiplicación
- `/` División (retorna double)
- `~/` División entera
- `%` Módulo (resto)

### Operadores de asignación

- `=` Asignación
- `+=`, `-=`, `*=`, `/=`, `~/=`, `%=`

### Operadores de comparación

- `==` Igualdad
- `!=` Diferente
- `>` Mayor que
- `<` Menor que
- `>=` Mayor o igual
- `<=` Menor o igual

### Operadores lógicos

- `&&` AND lógico
- `||` OR lógico
- `!` NOT lógico

## 💻 Ejemplo práctico

```dart
void main() {
  int x = 10;
  int y = 3;
  print(x + y); // 13
  print(x ~/ y); // 3
  print(x > y); // true
  print(!(x == y)); // true
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Calcula el área de un triángulo dados su base y altura.
2. Determina si un número es par o impar.

### Soluciones

```dart
// Ejercicio 1
void main() {
  double base = 5;
  double altura = 3;
  double area = (base * altura) / 2;
  print('Área: $area');
}

// Ejercicio 2
void main() {
  int n = 8;
  print(n % 2 == 0 ? 'Par' : 'Impar');
}
```

## ✅ Buenas prácticas

- Usa paréntesis para agrupar operaciones y mejorar la legibilidad.
- Prefiere operadores compuestos para simplificar el código.

## ⚠️ Errores comunes

- Confundir `/` (división real) con `~/` (división entera).
- Usar operadores lógicos con valores no booleanos.
