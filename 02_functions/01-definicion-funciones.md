# 1. Definición de funciones en Dart

## Introducción

Las funciones son bloques de código reutilizables que realizan una tarea específica. En Dart, toda función pertenece a una clase o es una función de nivel superior. Las funciones son objetos de primera clase: pueden asignarse a variables, pasarse como argumentos y retornarse desde otras funciones.

## Explicación

- Sintaxis básica:
  ```dart
  TipoRetorno nombreFuncion([parametros]) {
    // cuerpo
    return valor;
  }
  ```
- El tipo de retorno puede ser explícito o `void` si no retorna nada.
- Funciones de una sola expresión usan la sintaxis de flecha `=>`.
- Se pueden definir funciones dentro de otras funciones (funciones anidadas/locales).
- Tear-off: referenciar un método sin invocarlo, obteniendo una función que lo llama.

## Ejemplo práctico

```dart
void saludar() {
  print('Hola!');
}

int sumar(int a, int b) {
  return a + b;
}

// Sintaxis de flecha para expresion unica
int cuadrado(int n) => n * n;

void main() {
  saludar();
  print(sumar(3, 4));
  print(cuadrado(5));
}
```

## Ejemplo avanzado: funciones locales

```dart
void procesarDatos(List<int> datos) {
  // Funcion local: solo visible dentro de procesarDatos
  bool esPositivo(int n) => n > 0;

  var positivos = datos.where(esPositivo).toList();
  print(positivos);
}

void main() {
  procesarDatos([-1, 2, -3, 4, 5]);
}
```

## Ejemplo avanzado: tear-off de métodos

```dart
class Conversor {
  String aTexto(int n) => 'Numero: $n';
}

void main() {
  var lista = [1, 2, 3];

  // Tear-off de funcion de nivel superior
  var dobles = lista.map((n) => n * 2).toList();

  // Tear-off de metodo de instancia
  var c = Conversor();
  var textos = lista.map(c.aTexto).toList(); // equivale a lista.map((n) => c.aTexto(n))
  print(textos);

  // Tear-off de metodo estatico / constructor
  var strings = lista.map(String.fromCharCode).toList();
  print(strings);
}
```

## Ejemplo avanzado: typedef para alias de tipo de función

```dart
// typedef moderno (Dart 2.13+)
typedef Transformador<T> = T Function(T valor);
typedef Predicado<T> = bool Function(T valor);

T aplicar<T>(T valor, Transformador<T> f) => f(valor);

void main() {
  Transformador<int> doble = (n) => n * 2;
  Predicado<int> esPositivo = (n) => n > 0;

  print(aplicar(5, doble));            // 10
  print(esPositivo(-3));               // false
}
```

## Ejemplo avanzado: funciones genéricas

```dart
T primero<T>(List<T> lista) {
  if (lista.isEmpty) throw StateError('Lista vacia');
  return lista.first;
}

List<T> tomar<T>(List<T> lista, int n) => lista.take(n).toList();

void main() {
  print(primero([10, 20, 30]));        // 10
  print(tomar(['a', 'b', 'c'], 2));   // [a, b]
}
```

## Ejercicios propuestos

1. Escribe una función que reciba un nombre y lo imprima en mayúsculas.
2. Escribe una función genérica que retorne el último elemento de una lista.
3. Crea un typedef para una función que reciba dos `int` y retorne `bool`, úsalo en una función de filtrado.

### Soluciones

```dart
// Ejercicio 1
void imprimirMayusculas(String nombre) => print(nombre.toUpperCase());

// Ejercicio 2
T ultimo<T>(List<T> lista) {
  if (lista.isEmpty) throw StateError('Lista vacia');
  return lista.last;
}

// Ejercicio 3
typedef Comparador = bool Function(int a, int b);

List<int> filtrar(List<int> lista, Comparador comp, int referencia) =>
    lista.where((n) => comp(n, referencia)).toList();

void main() {
  imprimirMayusculas('hola');
  print(ultimo([1, 2, 3]));
  print(filtrar([1, 5, 3, 8, 2], (a, b) => a > b, 4)); // [5, 8]
}
```

## Buenas prácticas

- Usa nombres descriptivos en forma de verbos para funciones.
- Declara el tipo de retorno explícitamente.
- Usa la sintaxis de flecha `=>` solo para expresiones de una línea sencillas.
- Usa `typedef` para nombrar tipos de función complejos y mejorar la legibilidad.
- Aprovecha los tear-offs en lugar de lambdas cuando el método ya tiene la firma correcta.

## Errores comunes

- Olvidar el tipo de retorno (inferido como `dynamic` en algunos casos).
- No retornar un valor cuando se espera uno.
- Crear funciones anónimas largas donde sería más claro una función nombrada.
