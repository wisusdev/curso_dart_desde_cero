# 2. Interpolación de strings

## Introducción

La interpolación permite insertar valores de variables o expresiones dentro de una cadena, facilitando la construcción de mensajes dinámicos sin necesidad de concatenación explícita.

## Explicación

- Se usa el símbolo `$variable` para variables simples.
- Se usa `${expresion}` para expresiones, accesos a propiedades o llamadas a métodos.
- Las llaves son obligatorias cuando la variable va seguida inmediatamente de caracteres alfanuméricos.
- La interpolación llama implícitamente a `.toString()` del valor.

## Ejemplo práctico

```dart
void main() {
  String nombre = 'Luis';
  int edad = 28;
  print('Hola, $nombre. Tienes $edad anos.');
  print('El anio proximo tendras ${edad + 1} anos.');
  print('Nombre en mayusculas: ${nombre.toUpperCase()}');
}
```

## Ejemplo avanzado: interpolación con objetos

```dart
class Producto {
  final String nombre;
  final double precio;
  Producto(this.nombre, this.precio);

  @override
  String toString() => '$nombre (\$${precio.toStringAsFixed(2)})';
}

void main() {
  var p = Producto('Libro', 29.99);
  print('Producto: $p');          // llama a toString()
  print('Precio: ${p.precio}');   // acceso a propiedad
}
```

## Ejemplo avanzado: interpolación en cadenas multilínea

```dart
void main() {
  var usuario = 'Ana';
  var puntos = 1500;
  var nivel = puntos >= 1000 ? 'Oro' : 'Plata';

  var mensaje = '''
Bienvenida, $usuario!
Puntos acumulados: $puntos
Nivel actual: $nivel
Siguiente nivel en: ${nivel == 'Oro' ? 'Maximo alcanzado' : '${1000 - puntos} puntos'}
''';
  print(mensaje);
}
```

## Ejemplo avanzado: pattern matching con switch en strings

```dart
void clasificarComando(String cmd) {
  switch (cmd.toLowerCase().trim()) {
    case 'salir' || 'exit' || 'quit':
      print('Cerrando aplicacion...');
    case 'ayuda' || 'help':
      print('Mostrando ayuda...');
    case String s when s.startsWith('buscar '):
      print('Buscando: ${s.substring(7)}');
    default:
      print('Comando desconocido: $cmd');
  }
}

void main() {
  clasificarComando('Exit');
  clasificarComando('buscar Dart');
  clasificarComando('foo');
}
```

## Ejercicios propuestos

1. Crea un mensaje que incluya tu nombre y tu comida favorita usando interpolación.
2. Muestra el resultado de una operación matemática y el tipo del resultado dentro de una cadena.

### Soluciones

```dart
// Ejercicio 1
void main() {
  String nombre = 'Ana';
  String comida = 'pizza';
  print('Me llamo $nombre y me gusta la $comida.');
}

// Ejercicio 2
void main() {
  int a = 5, b = 7;
  var resultado = a + b;
  print('La suma de $a y $b es $resultado (tipo: ${resultado.runtimeType})');
}
```

## Buenas prácticas

- Usa interpolación en vez de concatenación (`+`) para mayor claridad y eficiencia.
- Utiliza `${}` para expresiones complejas, incluso si no es estrictamente necesario, para mayor legibilidad.
- Llama a `.toStringAsFixed(n)` dentro de la interpolación para formatear doubles con decimales fijos.

## Errores comunes

- Olvidar las llaves en expresiones: `$n.toString()` interpola `$n` y luego añade `.toString()` como texto literal.
- Usar concatenación innecesaria cuando la interpolación es más clara.
- Anidar demasiada lógica dentro de `${}`: extrae a una variable local si es complejo.
