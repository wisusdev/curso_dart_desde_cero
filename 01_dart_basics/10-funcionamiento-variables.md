# 10. Funcionamiento interno de las variables en Dart

## Introducción

Comprender cómo maneja Dart las variables ayuda a escribir código más eficiente y seguro. Con null safety obligatorio desde Dart 3.0, el compilador puede hacer optimizaciones adicionales porque sabe que las variables no nulables nunca contendrán null.

## Explicación

- Dart es fuertemente tipado con inferencia de tipos.
- Las variables pueden ser de tipo primitivo (`int`, `double`, `bool`, `String`) o de objetos.
- En la VM de Dart, los enteros pequeños pueden almacenarse de forma optimizada (Smi — Small Integer).
- Las variables locales viven en el stack; los objetos se crean en el heap.
- El recolector de basura (GC) libera memoria de objetos sin referencias.
- Con null safety, el tipo de una variable no nulable es garantizado por el compilador: no hay checks en tiempo de ejecución para null.
- La promotion de tipos: si se comprueba que una variable nulable no es null, Dart la trata como no nulable dentro del bloque.

## Ejemplo práctico

```dart
void main() {
  int a = 10;
  var b = 'texto';        // inferido como String
  List<int> lista = [1, 2, 3];
  print(a);
  print(b);
  print(lista);
}
```

## Ejemplo avanzado: type promotion y null safety

```dart
void saludar(String? nombre) {
  // nombre es String? aqui
  if (nombre == null) return;
  // nombre es promovido a String no nulable
  print(nombre.toUpperCase());
}

void main() {
  saludar(null);
  saludar('Ana');
}
```

## Ejemplo avanzado: variables y referencias

```dart
void main() {
  // Las listas son objetos: se pasan por referencia
  var a = [1, 2, 3];
  var b = a;         // b apunta al mismo objeto
  b.add(4);
  print(a);          // [1, 2, 3, 4]

  // Para copiar, usa List.from o spread
  var c = [...a];
  c.add(5);
  print(a);          // [1, 2, 3, 4] — no afectado
  print(c);          // [1, 2, 3, 4, 5]
}
```

## Ejemplo avanzado: variables de tipo dynamic vs Object

```dart
void main() {
  // dynamic: sin verificacion de tipos en tiempo de compilacion
  dynamic x = 42;
  x = 'ahora soy string'; // valido pero peligroso

  // Object?: acepta cualquier tipo pero requiere cast para usar metodos
  Object? y = 42;
  if (y is int) {
    print(y + 1); // y promovido a int
  }
}
```

## Ejercicios propuestos

1. Declara variables de diferentes tipos y observa la inferencia del compilador.
2. Crea una función que reciba una lista y modifique sus elementos, luego demuestra el efecto por referencia.

### Soluciones

```dart
// Ejercicio 1
void main() {
  var n = 5;       // int
  var d = 2.5;     // double
  var b = true;    // bool
  var s = 'Hola';  // String
  print('$n, $d, $b, $s');
}

// Ejercicio 2
void duplicar(List<int> l) {
  for (int i = 0; i < l.length; i++) {
    l[i] *= 2;
  }
}

void main() {
  var lista = [1, 2, 3];
  duplicar(lista);
  print(lista); // [2, 4, 6]
}
```

## Buenas prácticas

- Declara variables con el tipo más específico posible para que el compilador ayude a detectar errores.
- Aprovecha la type promotion para evitar casts manuales innecesarios.
- Evita `dynamic` salvo en casos muy específicos como deserialización de JSON.
- Usa `final` para variables que no cambian después de su asignación inicial.

## Errores comunes

- Confundir variables locales con globales.
- Modificar listas u objetos pasados por referencia sin querer.
- Usar `dynamic` y perder las ventajas del sistema de tipos estático.
- No aprovechar la type promotion, haciendo casts manuales innecesarios.
