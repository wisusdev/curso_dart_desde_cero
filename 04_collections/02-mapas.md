# 2. Mapas en Dart

## 📚 Introducción

Los mapas son colecciones de pares clave-valor. En Dart, los mapas son objetos de la clase `Map` y permiten acceder a los valores mediante sus claves.

## 📝 Explicación

- Se crean con llaves `{}` o usando el constructor `Map()`.
- Las claves pueden ser de cualquier tipo, pero normalmente se usan `String` o `int`.
- Métodos útiles: `addAll`, `remove`, `containsKey`, `forEach`, etc.

## 💻 Ejemplo práctico

```dart
void main() {
  Map<String, int> edades = {'Ana': 30, 'Luis': 25};
  edades['Sara'] = 28;
  print(edades);
  edades.remove('Luis');
  print(edades);
}
```

## Ejemplo avanzado: mapas anidados y acceso seguro

```dart
void main() {
  var persona = {
    'nombre': 'Ana',
    'direccion': {'ciudad': 'Madrid', 'pais': 'España'}
  };
  print(persona['direccion']?['ciudad']); // Madrid
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea un mapa con tus datos personales (nombre, edad, ciudad).
2. Verifica si una clave existe en un mapa y muestra su valor.

### Soluciones

```dart
// Ejercicio 1
var datos = {'nombre': 'Ana', 'edad': 30, 'ciudad': 'Madrid'};

// Ejercicio 2
if (datos.containsKey('edad')) {
  print(datos['edad']);
}
```

## ✅ Buenas prácticas

- Tipar los mapas para mayor seguridad.
- Usar acceso seguro (`?`) para evitar errores con claves inexistentes.

## ⚠️ Errores comunes

- Acceder a claves que no existen.
- Modificar el mapa mientras se itera sobre él.
