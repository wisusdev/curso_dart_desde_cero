# 10. Funcionamiento interno de las variables en Dart

## 📚 Introducción

Comprender cómo maneja Dart las variables ayuda a escribir código más eficiente y seguro.

## 📝 Explicación

- Dart es fuertemente tipado, pero permite inferencia de tipos.
- Las variables pueden ser de tipo primitivo (int, double, bool, String) o de objetos.
- Las variables locales viven en la pila (stack), los objetos en el heap.
- El recolector de basura (GC) libera memoria automáticamente.

## 💻 Ejemplo práctico

```dart
void main() {
  int a = 10;
  var b = 'texto';
  List<int> lista = [1, 2, 3];
  print(a);
  print(b);
  print(lista);
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Declara variables de diferentes tipos y observa su comportamiento.
2. Crea una función que reciba una lista y modifique sus elementos.

### Soluciones

```dart
// Ejercicio 1
void main() {
  int n = 5;
  double d = 2.5;
  bool b = true;
  String s = 'Hola';
  print('$n, $d, $b, $s');
}

// Ejercicio 2
void modificar(List<int> l) {
  for (int i = 0; i < l.length; i++) {
    l[i] *= 2;
  }
}

void main() {
  var lista = [1, 2, 3];
  modificar(lista);
  print(lista); // [2, 4, 6]
}
```

## ✅ Buenas prácticas

- Declara variables con el tipo más específico posible.
- Libera referencias a objetos grandes cuando no se necesiten.

## ⚠️ Errores comunes

- Confundir variables locales con globales.
- Modificar listas u objetos pasados por referencia sin querer.
