# 1. Creación y uso de cadenas en Dart

## Introducción

Las cadenas (strings) en Dart son objetos de la clase `String` y permiten almacenar y manipular texto de manera eficiente. Son inmutables: no pueden modificarse después de su creación; las operaciones de transformación siempre retornan una nueva cadena.

## Explicación

- Se crean usando comillas simples (`'`), dobles (`"`) o triples para cadenas multilínea.
- Las cadenas de triple comilla (`'''` o `"""`) preservan saltos de línea y espacios.
- Dart soporta caracteres Unicode completo (UTF-16 internamente).
- `String.fromCharCodes(iterable)` construye un string desde una lista de códigos Unicode.
- `String.fromCharCode(code)` construye un string de un solo carácter.

## Ejemplo práctico

```dart
void main() {
  String saludo = 'Hola, mundo';
  String conDobles = "Dart es 'genial'";
  String multilinea = '''Esto es
una cadena
multilinea.''';

  print(saludo);
  print(conDobles);
  print(multilinea);
}
```

## Ejemplo avanzado: construcción con fromCharCodes

```dart
void main() {
  // Construir string desde codigos Unicode
  var codigos = [72, 111, 108, 97]; // H, o, l, a
  var palabra = String.fromCharCodes(codigos);
  print(palabra); // Hola

  // Acceder a los codigos de una cadena
  var texto = 'Dart';
  print(texto.codeUnits);    // [68, 97, 114, 116]
  print(texto.runes.toList()); // [68, 97, 114, 116]
}
```

## Ejemplo avanzado: strings crudos (raw strings)

```dart
void main() {
  // Raw string: el caracter \ no se interpreta como escape
  var ruta = r'C:\Users\Ana\Documents';
  var patron = r'\d+\.\d+';

  print(ruta);   // C:\Users\Ana\Documents
  print(patron); // \d+\.\d+
}
```

## Ejemplo avanzado: concatenación eficiente con StringBuffer

```dart
void main() {
  // Para muchas concatenaciones, StringBuffer es mas eficiente que '+'
  var sb = StringBuffer();
  for (var i = 0; i < 5; i++) {
    sb.write('Linea $i\n');
  }
  print(sb.toString());
}
```

## Ejercicios propuestos

1. Crea una cadena multilínea con tres líneas de texto.
2. Construye un string a partir de una lista de códigos ASCII.
3. Usa un raw string para escribir una expresión regular sin escapes dobles.

### Soluciones

```dart
// Ejercicio 1
void main() {
  String texto = '''Primera linea
Segunda linea
Tercera linea''';
  print(texto);
}

// Ejercicio 2
void main() {
  var codigos = [65, 66, 67]; // A, B, C
  print(String.fromCharCodes(codigos)); // ABC
}

// Ejercicio 3
void main() {
  var regex = r'^\d{3}-\d{4}$'; // sin raw tendria que ser: '^\\d{3}-\\d{4}\$'
  print(regex);
}
```

## Buenas prácticas

- Usa comillas simples para cadenas simples (convención en proyectos Dart/Flutter).
- Usa comillas dobles si la cadena contiene comillas simples sin escapar.
- Prefiere cadenas multilínea de triple comilla para textos largos.
- Usa `StringBuffer` cuando construyas cadenas en un bucle con muchas concatenaciones.
- Usa raw strings (`r'...'`) para expresiones regulares y rutas de archivo.

## Errores comunes

- Olvidar cerrar las comillas o las triples comillas.
- Intentar modificar una cadena existente (son inmutables; las operaciones crean nuevas cadenas).
- Concatenar con `+` en bucles grandes, generando muchos objetos temporales.
