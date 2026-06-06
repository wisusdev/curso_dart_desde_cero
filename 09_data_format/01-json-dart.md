# 1. Manejo de JSON en Dart

## 📚 Introducción

JSON es el formato de intercambio de datos más común en aplicaciones modernas. Dart provee soporte nativo para codificar y decodificar JSON.

## 📝 Explicación

- Usa `dart:convert` para trabajar con JSON.
- `jsonEncode` convierte objetos Dart a JSON.
- `jsonDecode` convierte cadenas JSON a objetos Dart (Mapas/Listas).

## 💻 Ejemplo práctico básico

```dart
import 'dart:convert';

void main() {
  var persona = {'nombre': 'Ana', 'edad': 30};
  String jsonStr = jsonEncode(persona);
  print(jsonStr); // {"nombre":"Ana","edad":30}

  var decodificado = jsonDecode(jsonStr);
  print(decodificado['nombre']); // Ana
}
```

## Ejemplo avanzado: listas y objetos anidados

```dart
void main() {
  var datos = {
    'usuarios': [
      {'id': 1, 'nombre': 'Ana'},
      {'id': 2, 'nombre': 'Luis'}
    ],
    'activo': true
  };
  String jsonStr = jsonEncode(datos);
  print(jsonStr);

  var decodificado = jsonDecode(jsonStr);
  for (var u in decodificado['usuarios']) {
    print(u['nombre']);
  }
}
```

## Ejemplo avanzado: modelado con clases

```dart
class Usuario {
  String nombre;
  int edad;
  Usuario(this.nombre, this.edad);
  factory Usuario.fromJson(Map<String, dynamic> json) =>
      Usuario(json['nombre'], json['edad']);
  Map<String, dynamic> toJson() => {'nombre': nombre, 'edad': edad};
}

void main() {
  var u = Usuario('Ana', 30);
  String jsonStr = jsonEncode(u.toJson());
  print(jsonStr);
  var u2 = Usuario.fromJson(jsonDecode(jsonStr));
  print(u2.nombre);
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Decodifica un JSON con una lista de productos y muestra sus nombres.
2. Crea una clase `Libro` con métodos `fromJson` y `toJson`.

### Soluciones

```dart
// Ejercicio 1
void main() {
  String jsonStr = '[{"nombre":"Libro A"},{"nombre":"Libro B"}]';
  var lista = jsonDecode(jsonStr);
  for (var p in lista) {
    print(p['nombre']);
  }
}

// Ejercicio 2
class Libro {
  String titulo;
  Libro(this.titulo);
  factory Libro.fromJson(Map<String, dynamic> json) => Libro(json['titulo']);
  Map<String, dynamic> toJson() => {'titulo': titulo};
}
```

## ✅ Buenas prácticas

- Valida los datos antes de decodificar.
- Usa clases para modelar datos complejos.

## ⚠️ Errores comunes

- Asumir que el JSON siempre tiene la estructura esperada.
- No manejar excepciones de decodificación.
