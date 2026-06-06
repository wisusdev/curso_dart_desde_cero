# 3. Sets en Dart

## 📚 Introducción

Los sets son colecciones no ordenadas de elementos únicos. Son útiles para eliminar duplicados y realizar operaciones de conjuntos.

## 📝 Explicación

- Se crean con llaves `{}` o usando el constructor `Set()`.
- No permiten elementos repetidos.
- Métodos útiles: `add`, `remove`, `contains`, `union`, `intersection`, etc.

## 💻 Ejemplo práctico

```dart
void main() {
  Set<int> numeros = {1, 2, 3};
  numeros.add(2); // No se agrega porque ya existe
  print(numeros); // {1, 2, 3}
  numeros.remove(1);
  print(numeros);
}
```

## Ejemplo avanzado: operaciones de conjuntos

```dart
void main() {
  var a = {1, 2, 3};
  var b = {3, 4, 5};
  print(a.union(b)); // {1, 2, 3, 4, 5}
  print(a.intersection(b)); // {3}
  print(a.difference(b)); // {1, 2}
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea un set con tus colores favoritos y agrega uno nuevo.
2. Elimina un elemento de un set y verifica si existe un valor.

### Soluciones

```dart
// Ejercicio 1
var colores = {'azul', 'rojo'};
colores.add('verde');

// Ejercicio 2
colores.remove('rojo');
print(colores.contains('azul'));
```

## ✅ Buenas prácticas

- Usa sets para eliminar duplicados de una lista.
- Prefiere sets tipados para evitar errores.

## ⚠️ Errores comunes

- Intentar acceder por índice (no están ordenados).
- Agregar elementos repetidos.
