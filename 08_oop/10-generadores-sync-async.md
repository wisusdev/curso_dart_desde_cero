# 10. Generadores (sync* y async*)

## 📚 Introducción

Los generadores permiten crear funciones que producen una secuencia de valores usando `yield` o `yield*`. Dart soporta generadores síncronos (`sync*`) y asíncronos (`async*`).

## 📝 Explicación

- `sync*` retorna un `Iterable`, `async*` retorna un `Stream`.
- Usa `yield` para devolver valores uno a uno.

## 💻 Ejemplo práctico: generador síncrono

```dart
Iterable<int> contarHasta(int n) sync* {
  for (int i = 1; i <= n; i++) {
    yield i;
  }
}

void main() {
  for (var v in contarHasta(5)) {
    print(v);
  }
}
```

## Ejemplo avanzado: generador asíncrono

```dart
Stream<int> cuentaRegresiva(int n) async* {
  for (int i = n; i > 0; i--) {
    await Future.delayed(Duration(milliseconds: 500));
    yield i;
  }
}

void main() async {
  await for (var v in cuentaRegresiva(3)) {
    print(v);
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea un generador síncrono que devuelva los primeros n números pares.
2. Crea un generador asíncrono que emita letras de una palabra con retardo.

### Soluciones

```dart
// Ejercicio 1
Iterable<int> pares(int n) sync* {
  for (int i = 0; i < n; i++) {
    yield i * 2;
  }
}

// Ejercicio 2
Stream<String> letras(String palabra) async* {
  for (var l in palabra.split('')) {
    await Future.delayed(Duration(milliseconds: 300));
    yield l;
  }
}
```

## ✅ Buenas prácticas

- Usa generadores para secuencias grandes o indefinidas.
- Prefiere `async*` para flujos asíncronos.

## ⚠️ Errores comunes

- No cerrar streams generados por `async*`.
- Usar generadores para colecciones pequeñas innecesariamente.
