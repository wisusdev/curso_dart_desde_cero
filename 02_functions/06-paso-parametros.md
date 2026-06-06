# 6. Paso de parámetros por valor y por referencia

## 📚 Introducción

En Dart, los tipos primitivos se pasan por valor y los objetos por referencia. Es importante entender esto para evitar errores al modificar datos.

## 📝 Explicación

- Primitivos (`int`, `double`, `bool`, `String`) se copian al pasar como argumento.
- Objetos y colecciones se pasan por referencia (se comparte la dirección de memoria).

## 💻 Ejemplo práctico

```dart
void cambiarValor(int x) {
  x = 100;
}

void cambiarLista(List<int> l) {
  l[0] = 99;
}

void main() {
  int a = 5;
  cambiarValor(a);
  print(a); // 5

  var lista = [1,2,3];
  cambiarLista(lista);
  print(lista); // [99,2,3]
}
```

## Ejemplo avanzado: copiar listas para evitar efectos colaterales

```dart
void modificar(List<int> l) {
  var copia = List<int>.from(l);
  copia[0] = 100;
  print('Copia: $copia');
  print('Original: $l');
}

void main() {
  var datos = [10, 20, 30];
  modificar(datos);
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Escribe una función que intente cambiar el valor de una variable primitiva y otra que cambie una lista.
2. Escribe una función que reciba un mapa y modifique uno de sus valores.

### Soluciones

```dart
// Ejercicio 1
void cambiar(int x) { x = 0; }
void cambiarLista(List<int> l) { l[0] = 0; }

// Ejercicio 2
void modificarMapa(Map<String, int> m) { m['a'] = 100; }
```

## ✅ Buenas prácticas

- Documenta si una función modifica sus argumentos.
- Haz copias de colecciones si no quieres modificar el original.

## ⚠️ Errores comunes

- Esperar que los objetos no cambien tras pasar a una función.
- Modificar argumentos sin advertirlo.
