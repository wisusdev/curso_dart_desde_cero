# 5. Trabajo con rutas y el paquete path

## 📚 Introducción

El paquete `path` facilita la manipulación de rutas de archivos y directorios de forma multiplataforma.

## 📝 Explicación

- Importa el paquete: `import 'package:path/path.dart' as p;`
- Métodos útiles: `join`, `basename`, `dirname`, `extension`, `normalize`.

## 💻 Ejemplo práctico

```dart
import 'package:path/path.dart' as p;
void main() {
  var ruta = p.join('carpeta', 'archivo.txt');
  print(ruta); // carpeta/archivo.txt
  print(p.basename(ruta)); // archivo.txt
  print(p.dirname(ruta)); // carpeta
  print(p.extension(ruta)); // .txt
}
```

## Ejemplo avanzado: normalización y comparación de rutas

```dart
import 'package:path/path.dart' as p;
void main() {
  var ruta1 = 'carpeta/../archivo.txt';
  var ruta2 = 'archivo.txt';
  print(p.equals(p.normalize(ruta1), ruta2)); // true
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Une varias carpetas y un archivo en una sola ruta.
2. Obtén la extensión de un archivo dado su nombre.

### Soluciones

```dart
// Ejercicio 1
import 'package:path/path.dart' as p;
var ruta = p.join('a', 'b', 'c.txt');

// Ejercicio 2
var archivo = 'foto.png';
print(p.extension(archivo));
```

## ✅ Buenas prácticas

- Usa el paquete `path` para compatibilidad multiplataforma.
- Normaliza rutas antes de compararlas.

## ⚠️ Errores comunes

- Concatenar rutas manualmente usando `+`.
- No instalar el paquete `path` antes de usarlo.
