# 11. Extension Types

## Introducción

Los extension types (Dart 3.3+) permiten crear un wrapper de costo cero sobre un tipo existente, exponiendo una interfaz diferente sin ningún overhead en tiempo de ejecución. A diferencia de una clase envolvente normal, el valor representado no se almacena en un objeto extra: el compilador lo trata como el tipo subyacente.

## Explicación

- Se declaran con `extension type NombreTipo(TipoBase valorRepresentado)`.
- Solo los miembros declarados en el extension type son visibles; los del tipo base quedan ocultos a menos que se implementen explícitamente.
- Son útiles para añadir semántica de dominio a primitivos (`int`, `double`, `String`) o a tipos de terceros.
- El parámetro entre paréntesis es la **representación** y su nombre determina el getter de acceso.
- Se puede declarar `implements TipoBase` para exponer también la interfaz del tipo subyacente.

## Ejemplo básico: unidades de medida

```dart
extension type Metros(double value) {
  Metros operator +(Metros other) => Metros(value + other.value);
  Metros operator *(double factor) => Metros(value * factor);

  @override
  String toString() => '${value}m';
}

extension type Kilos(double value) {
  @override
  String toString() => '${value}kg';
}

void main() {
  var distancia = Metros(5.0) + Metros(3.0);
  print(distancia); // 8.0m

  // El compilador impide mezclar tipos sin relación
  // var mal = Metros(1.0) + Kilos(2.0); // Error de tipo
}
```

## Ejemplo avanzado: ID tipado

Sin extension types, los identificadores suelen ser `int` o `String` genéricos y es fácil pasarlos en el orden equivocado:

```dart
// Sin extension types: ambos son int -> error silencioso posible
void registrar(int usuarioId, int productoId) { /* ... */ }

// Con extension types: el compilador distingue los tipos
extension type UsuarioId(int value) {}
extension type ProductoId(int value) {}

void registrarSeguro(UsuarioId uid, ProductoId pid) { /* ... */ }

void main() {
  var uid = UsuarioId(42);
  var pid = ProductoId(7);

  registrarSeguro(uid, pid); // OK
  // registrarSeguro(pid, uid); // Error de compilación: tipos distintos
}
```

## Ejemplo avanzado: envolver un tipo de terceros

```dart
// Expone solo la interfaz que queremos de List<int>
extension type ByteBuffer(List<int> _bytes) {
  int get length => _bytes.length;
  int operator [](int i) => _bytes[i];

  ByteBuffer subBuffer(int inicio, int fin) =>
      ByteBuffer(_bytes.sublist(inicio, fin));

  @override
  String toString() => 'ByteBuffer(${_bytes.length} bytes)';
}

void main() {
  var buf = ByteBuffer([0x48, 0x65, 0x6C, 0x6C, 0x6F]);
  print(buf.length);        // 5
  print(buf[0]);            // 72
  print(buf.subBuffer(0, 3)); // ByteBuffer(3 bytes)
}
```

## Implementar la interfaz del tipo base

Con `implements` el extension type también cumple el contrato del tipo subyacente:

```dart
extension type Celsius(double value) implements double {
  Celsius operator +(Celsius otro) => Celsius(value + otro.value);

  double toFahrenheit() => value * 9 / 5 + 32;
}

void main() {
  var temp = Celsius(100.0);
  print(temp.toFahrenheit()); // 212.0
  // Al implementar double, se puede pasar donde se espera un double
  double d = temp;
  print(d); // 100.0
}
```

## Extension types vs extensiones normales

| Característica | Extension method | Extension type |
| --- | --- | --- |
| Añade métodos al tipo existente | Si | Si |
| Oculta la interfaz original | No | Si (por defecto) |
| Crea un tipo nuevo para el compilador | No | Si |
| Costo en tiempo de ejecución | Cero | Cero |
| Puede usarse como tipo en firmas | No | Si |

## Ejercicios propuestos

1. Crea un extension type `Email(String value)` que valide el formato con una expresión regular en el constructor y exponga un getter `domain`.
2. Crea extension types `Euros(double value)` y `Dolares(double value)`. Agrega un método `toEuros()` en `Dolares` que convierta usando una tasa fija.

### Soluciones

```dart
// Ejercicio 1
extension type Email(String value) {
  Email.parse(String raw)
      : this(
          RegExp(r'^[\w.]+@[\w.]+\.[a-z]{2,}$').hasMatch(raw)
              ? raw
              : (throw ArgumentError('Email invalido: $raw')),
        );

  String get domain => value.split('@').last;
}

void main() {
  var mail = Email.parse('ana@ejemplo.com');
  print(mail.domain); // ejemplo.com
}

// Ejercicio 2
extension type Euros(double value) {
  @override
  String toString() => '${value.toStringAsFixed(2)} EUR';
}

extension type Dolares(double value) {
  static const _tasa = 0.92; // 1 USD = 0.92 EUR (tasa fija de ejemplo)

  Euros toEuros() => Euros(value * _tasa);

  @override
  String toString() => '${value.toStringAsFixed(2)} USD';
}

void main() {
  var precio = Dolares(100.0);
  print(precio);           // 100.00 USD
  print(precio.toEuros()); // 92.00 EUR
}
```

## Buenas prácticas

- Usa extension types para dar semántica de dominio a primitivos (`int`, `String`, `double`) en lugar de usar `typedef`.
- Prefiere extension types sobre clases envolventes cuando no necesitas herencia ni identidad de objeto.
- Declara `implements TipoBase` solo cuando realmente quieras que el extension type sea sustituible por el tipo original.
- Nombra el parámetro de representación descriptivamente (`value`, `raw`, `inner`) para que el getter de acceso sea legible.

## Errores comunes

- Intentar acceder a miembros del tipo base que no se han expuesto (el compilador los oculta por defecto).
- Confundir extension types con extension methods: los extension types crean un nuevo tipo; los extension methods solo añaden métodos.
- Olvidar que el tipo base sigue siendo el mismo en tiempo de ejecución: `(Metros(5.0) as double)` funciona, lo que puede sorprender.

---

[Anterior: Generadores](./10-generadores-sync-async.md) | [Volver al índice](./README.md)
