# 2. Argumentos y parámetros en funciones

## 📚 Introducción

Dart permite definir funciones con parámetros posicionales, nombrados y opcionales, lo que da gran flexibilidad al invocarlas.

## 📝 Explicación

- **Posicionales:** Se pasan en orden.
- **Nombrados:** Se pasan por nombre, entre llaves `{}`.
- **Opcionales:** Pueden tener un valor por defecto.

### Ejemplo de todos los tipos

```dart
void mostrarDatos(String nombre, int edad, {String? ciudad, String pais = 'México'}) {
  print('Nombre: $nombre, Edad: $edad, Ciudad: $ciudad, País: $pais');
}

void main() {
  mostrarDatos('Ana', 30);
  mostrarDatos('Luis', 25, ciudad: 'Madrid');
  mostrarDatos('Sara', 22, pais: 'España');
}
```

## 💻 Ejemplo avanzado

```dart
// Parámetros opcionales posicionales
void imprimirLista(List<int> numeros, [String? mensaje]) {
  print(mensaje ?? 'Lista:');
  for (var n in numeros) {
    print(n);
  }
}

void main() {
  imprimirLista([1,2,3]);
  imprimirLista([4,5,6], 'Números:');
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea una función que reciba nombre, edad y un parámetro opcional de ciudad.
2. Crea una función que reciba una lista y un mensaje opcional, e imprima ambos.

### Soluciones

```dart
// Ejercicio 1
void datos(String nombre, int edad, {String ciudad = 'Desconocida'}) {
  print('$nombre, $edad, $ciudad');
}

// Ejercicio 2
void mostrar(List<int> lista, [String? mensaje]) {
  print(mensaje ?? 'Lista:');
  print(lista);
}
```

## ✅ Buenas prácticas

- Usa parámetros nombrados para funciones con muchos argumentos.
- Da valores por defecto a los parámetros opcionales.

## ⚠️ Errores comunes

- Olvidar pasar argumentos obligatorios.
- Confundir el orden de los parámetros posicionales.
