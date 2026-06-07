# 4. Manipulación y extracción de cadenas

## Introducción

Dart ofrece múltiples métodos para manipular y extraer partes de una cadena, como `substring`, `split`, `replaceAll`, entre otros. Los strings son inmutables, por lo que todos estos métodos retornan nuevas cadenas.

## Explicación

- `substring(inicio, [fin])`: extrae una subcadena.
- `split(separador)`: divide la cadena en una lista.
- `replaceAll(viejo, nuevo)`: reemplaza todas las ocurrencias.
- `trim()`, `trimLeft()`, `trimRight()`: eliminan espacios en los extremos.
- `characters` (paquete `characters`): para iterar correctamente sobre grafemas Unicode complejos.

## Ejemplo práctico

```dart
void main() {
  String texto = '  Hola, mundo  ';
  print(texto.trim());            // 'Hola, mundo'
  print(texto.trim().substring(0, 4)); // 'Hola'
  print('Hola, mundo'.split(', ')); // ['Hola', 'mundo']
  print('Hola, mundo'.replaceAll('o', '0')); // 'H0la, mund0'
}
```

## Ejemplo avanzado: extracción y parsing

```dart
void main() {
  String datos = 'nombre:Ana;edad:30;ciudad:Madrid';
  var partes = datos.split(';');
  var mapa = <String, String>{};
  for (var parte in partes) {
    var kv = parte.split(':');
    mapa[kv[0]] = kv[1];
  }
  print(mapa); // {nombre: Ana, edad: 30, ciudad: Madrid}
}
```

## Ejemplo avanzado: pattern matching para extracción

```dart
void procesarLinea(String linea) {
  if (linea case String s when s.startsWith('ERROR:')) {
    print('Error detectado: ${s.substring(6).trim()}');
  } else if (linea case String s when s.startsWith('INFO:')) {
    print('Info: ${s.substring(5).trim()}');
  } else {
    print('Linea: $linea');
  }
}

void main() {
  procesarLinea('ERROR: conexion rechazada');
  procesarLinea('INFO: servidor iniciado');
  procesarLinea('Otro mensaje');
}
```

## Ejemplo avanzado: manipulación con índices

```dart
void main() {
  String url = 'https://www.ejemplo.com/ruta?param=valor';

  // Extraer dominio
  var sinProtocolo = url.substring(url.indexOf('//') + 2);
  var dominio = sinProtocolo.substring(0, sinProtocolo.indexOf('/'));
  print(dominio); // www.ejemplo.com

  // Extraer query string
  var queryIndex = url.indexOf('?');
  var query = queryIndex >= 0 ? url.substring(queryIndex + 1) : '';
  print(query); // param=valor
}
```

## Ejercicios propuestos

1. Extrae el dominio de un correo electrónico usando `split`.
2. Convierte un string con palabras separadas por guiones bajos a camelCase.

### Soluciones

```dart
// Ejercicio 1
void main() {
  String correo = 'ana@mail.com';
  print(correo.split('@')[1]); // mail.com
}

// Ejercicio 2
String aCamelCase(String snake) {
  var partes = snake.split('_');
  return partes[0] + partes.skip(1)
      .map((p) => p.isEmpty ? '' : '${p[0].toUpperCase()}${p.substring(1)}')
      .join();
}

void main() {
  print(aCamelCase('nombre_de_usuario')); // nombreDeUsuario
  print(aCamelCase('mi_variable'));       // miVariable
}
```

## Buenas prácticas

- Usa los métodos de `String` en vez de manipulación manual con índices cuando sea posible.
- Valida los índices antes de usar `substring` para evitar `RangeError`.
- Para parsing complejo, considera usar expresiones regulares o un parser dedicado.

## Errores comunes

- Índices fuera de rango en `substring` (lanza `RangeError`).
- No eliminar espacios innecesarios con `trim()` antes de comparar o procesar cadenas.
- Asumir que `split` siempre retorna al menos dos elementos.
