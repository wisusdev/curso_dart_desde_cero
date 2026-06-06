# 8. Paquetes y dependencias en Dart (pubspec.yaml)

## 📚 Introducción

Dart gestiona dependencias y paquetes mediante el archivo `pubspec.yaml` y la herramienta `pub`.

## 📝 Explicación

- `pubspec.yaml` define el nombre, versión y dependencias del proyecto.
- Se instalan dependencias con `dart pub get`.
- Los paquetes se importan en el código con `import`.

## 💻 Ejemplo práctico

**pubspec.yaml**
```yaml
name: ejemplo_paquete
version: 1.0.0
dependencies:
  http: ^1.0.0
```

**main.dart**
```dart
import 'package:http/http.dart' as http;

void main() async {
  var respuesta = await http.get(Uri.parse('https://api.github.com'));
  print(respuesta.statusCode);
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Agrega la dependencia `path` a tu proyecto y úsala para unir dos rutas.
2. Instala y usa el paquete `intl` para formatear una fecha.

### Soluciones

**pubspec.yaml**
```yaml
dependencies:
  path: ^1.8.0
  intl: ^0.18.0
```

**main.dart**
```dart
import 'package:path/path.dart' as p;
import 'package:intl/intl.dart';

void main() {
  print(p.join('carpeta', 'archivo.txt'));
  var ahora = DateTime.now();
  var formato = DateFormat('dd/MM/yyyy');
  print(formato.format(ahora));
}
```

## ✅ Buenas prácticas

- Mantén actualizado el archivo `pubspec.yaml`.
- Usa versiones fijas para evitar incompatibilidades.

## ⚠️ Errores comunes

- Olvidar ejecutar `dart pub get` tras modificar dependencias.
- Importar paquetes no instalados.
