# 5. Retorno de valores

## 📚 Introducción

Las funciones pueden retornar valores de cualquier tipo. El uso correcto del retorno es clave para la reutilización y claridad del código.

## 📝 Explicación

- Usa `return` para devolver un valor.
- Si no se especifica, la función retorna `null` por defecto.
- El tipo de retorno puede ser explícito o inferido.

## 💻 Ejemplo práctico

```dart
int doble(int n) {
  return n * 2;
}

String saludar(String nombre) => 'Hola, $nombre!';

void main() {
  print(doble(5));
  print(saludar('Ana'));
}
```

## Ejemplo avanzado: retorno de colecciones y objetos

```dart
List<int> paresHasta(int n) {
  var lista = <int>[];
  for (int i = 0; i <= n; i++) {
    if (i % 2 == 0) lista.add(i);
  }
  return lista;
}

class Persona {
  String nombre;
  Persona(this.nombre);
}

Persona crearPersona(String nombre) => Persona(nombre);

void main() {
  print(paresHasta(10));
  var p = crearPersona('Luis');
  print(p.nombre);
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Escribe una función que retorne el mayor de dos números.
2. Escribe una función que retorne la suma de una lista de enteros.

### Soluciones

```dart
// Ejercicio 1
int mayor(int a, int b) => a > b ? a : b;

// Ejercicio 2
int sumaLista(List<int> l) => l.reduce((a, b) => a + b);
```

## ✅ Buenas prácticas

- Declara el tipo de retorno siempre que sea posible.
- Usa funciones puras para facilitar pruebas y depuración.

## ⚠️ Errores comunes

- No retornar valor cuando se espera uno.
- Retornar un tipo diferente al declarado.
