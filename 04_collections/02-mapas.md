# 2. Mapas en Dart

## Introducción

Los mapas son colecciones de pares clave-valor. En Dart, los mapas son objetos de la clase `Map` y permiten acceder a los valores mediante sus claves. Dart 3.x permite usar spread y collection if/for en literales de mapa.

## Explicación

- Se crean con llaves `{}` o usando el constructor `Map()`.
- Las claves son únicas; si se asigna el mismo key, sobrescribe el valor anterior.
- Métodos útiles: `addAll`, `addEntries`, `remove`, `containsKey`, `containsValue`, `forEach`, `map`, `update`, `putIfAbsent`.
- El spread operator `...` funciona también con mapas.

## Ejemplo práctico

```dart
void main() {
  Map<String, int> edades = {'Ana': 30, 'Luis': 25};
  edades['Sara'] = 28;
  edades.remove('Luis');
  print(edades); // {Ana: 30, Sara: 28}

  // Acceso seguro con null
  print(edades['Carlos'] ?? 'No encontrado');
}
```

## Ejemplo avanzado: spread y collection if en mapas

```dart
void main() {
  var base = {'a': 1, 'b': 2};
  var extra = {'c': 3};
  bool incluirDebug = true;

  var combinado = {
    ...base,
    ...extra,
    if (incluirDebug) 'debug': 99,
  };
  print(combinado); // {a: 1, b: 2, c: 3, debug: 99}
}
```

## Ejemplo avanzado: mapas anidados y acceso seguro

```dart
void main() {
  var config = {
    'db': {
      'host': 'localhost',
      'port': 5432,
    },
    'cache': {
      'ttl': 300,
    },
  };

  // Acceso encadenado seguro
  var host = (config['db'] as Map)['host'];
  print(host); // localhost

  // putIfAbsent: inserta solo si la clave no existe
  config.putIfAbsent('log', () => {'level': 'info'});
  print(config['log']); // {level: info}
}
```

## Ejemplo avanzado: transformaciones de mapa

```dart
void main() {
  var precios = {'manzana': 1.5, 'pera': 2.0, 'uva': 3.5};

  // Aplicar descuento a todos los valores
  var conDescuento = precios.map((k, v) => MapEntry(k, v * 0.9));
  print(conDescuento);

  // Filtrar entradas
  var baratos = Map.fromEntries(
    precios.entries.where((e) => e.value < 2.5),
  );
  print(baratos); // {manzana: 1.5, pera: 2.0}
}
```

## Ejercicios propuestos

1. Crea un mapa de configuración con valores por defecto usando `putIfAbsent`.
2. A partir de una lista de strings, crea un mapa donde la clave sea la palabra y el valor sea su longitud.

### Soluciones

```dart
// Ejercicio 1
void main() {
  var config = <String, dynamic>{};
  config.putIfAbsent('host', () => 'localhost');
  config.putIfAbsent('puerto', () => 8080);
  print(config); // {host: localhost, puerto: 8080}
}

// Ejercicio 2
void main() {
  var palabras = ['Dart', 'Flutter', 'Pub'];
  var mapa = {for (var p in palabras) p: p.length};
  print(mapa); // {Dart: 4, Flutter: 7, Pub: 3}
}
```

## Buenas prácticas

- Tipar los mapas para mayor seguridad: `Map<String, int>`.
- Usa acceso seguro (`?.` o `??`) para manejar claves inexistentes.
- Usa `putIfAbsent` en lugar de comprobar manualmente si la clave existe antes de insertar.
- Prefiere `Map.fromEntries` para construir mapas desde iterables de `MapEntry`.

## Errores comunes

- Acceder a claves que no existen sin manejar null (retorna null, no lanza excepción).
- Modificar el mapa mientras se itera sobre él con `forEach`.
- Olvidar que las claves son únicas: asignar el mismo key sobrescribe el valor anterior.
