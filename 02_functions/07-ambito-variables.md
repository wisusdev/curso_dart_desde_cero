# 7. Ámbito de variables

## Introducción

El ámbito (scope) determina dónde es visible y accesible una variable. En Dart, el ámbito es léxico: una variable es visible en el bloque donde se declara y en los bloques anidados dentro de él.

## Explicación

- **Global (nivel de librería):** declarada fuera de cualquier función o clase; accesible desde cualquier punto de la librería.
- **De función:** declarada dentro de una función; existe desde su declaración hasta el final del bloque de la función.
- **De bloque:** declarada dentro de un bloque `{}`; no accesible fuera de ese bloque.
- **Shadowing:** declarar una variable con el mismo nombre en un ámbito anidado oculta la del ámbito exterior.
- Las clausuras capturan variables de su ámbito léxico, no del ámbito de llamada.

## Ejemplo práctico

```dart
int global = 10;

void main() {
  int local = 20;
  if (true) {
    int bloque = 30;
    print(global + local + bloque); // 60
  }
  // print(bloque); // Error: no visible aqui
}
```

## Ejemplo avanzado: shadowing de variables

```dart
int valor = 1;

void main() {
  int valor = 2; // oculta la variable global
  print(valor);  // 2
  {
    int valor = 3; // oculta la local
    print(valor);  // 3
  }
  print(valor);  // 2
}
```

## Ejemplo avanzado: ámbito en clausuras

```dart
List<int Function()> crearFunciones() {
  var funciones = <int Function()>[];
  for (var i = 0; i < 3; i++) {
    // Cada iteracion del for crea una nueva variable i
    funciones.add(() => i);
  }
  return funciones;
}

void main() {
  var fs = crearFunciones();
  print(fs[0]()); // 0
  print(fs[1]()); // 1
  print(fs[2]()); // 2
}
```

## Ejemplo avanzado: variables estáticas y de instancia

```dart
class Contador {
  static int totalInstancias = 0;  // ambito de clase, compartido
  int valor = 0;                   // ambito de instancia, por objeto

  Contador() { totalInstancias++; }

  void incrementar() { valor++; }
}

void main() {
  var a = Contador();
  var b = Contador();
  a.incrementar();
  a.incrementar();
  b.incrementar();

  print('Total instancias: ${Contador.totalInstancias}'); // 2
  print('a.valor: ${a.valor}');  // 2
  print('b.valor: ${b.valor}');  // 1
}
```

## Ejercicios propuestos

1. Declara una variable global, una local y una de bloque, e imprime sus valores desde diferentes ámbitos.
2. Demuestra el shadowing de variables en diferentes ámbitos.

### Soluciones

```dart
// Ejercicio 1
int g = 1;
void main() {
  int l = 2;
  {
    int b = 3;
    print('g=$g, l=$l, b=$b'); // g=1, l=2, b=3
  }
  // b no es accesible aqui
  print('g=$g, l=$l');
}

// Ejercicio 2
void main() {
  int x = 5;
  print(x); // 5
  {
    int x = 10; // shadowing
    print(x);   // 10
  }
  print(x); // 5 — la original sigue igual
}
```

## Buenas prácticas

- Limita el ámbito de las variables lo máximo posible: declara cerca del uso.
- Evita variables globales innecesarias; dificultan el testing y la mantenibilidad.
- Evita el shadowing deliberado: puede confundir a quien lee el código.
- Prefiere `final` para variables de ámbito local que no cambian.

## Errores comunes

- Acceder a variables fuera de su ámbito (el compilador lo detecta).
- Declarar variables con el mismo nombre en ámbitos anidados sin necesidad, confundiendo cuál se usa.
- Usar variables globales mutables que diferentes funciones modifican de forma impredecible.
