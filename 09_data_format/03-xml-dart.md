# 3. XML en Dart (lectura y escritura)

## Introduccion

Aunque JSON es mas comun en APIs modernas, XML sigue siendo relevante en integracion de sistemas, archivos de configuracion y servicios SOAP. Dart no incluye soporte nativo para XML, pero el paquete `xml` de pub.dev cubre todas las necesidades: parseo, navegacion, creacion y modificacion de documentos.

## Explicacion

- No existe soporte nativo de XML en `dart:core` ni en `dart:convert`; usa el paquete `xml`.
- `XmlDocument.parse(String)` parsea una cadena XML y devuelve un arbol de nodos.
- `findAllElements(nombre)` navega el arbol y retorna todos los elementos con ese tag.
- `getAttribute(nombre)` lee atributos de un elemento.
- `XmlBuilder` construye documentos XML de forma programatica.
- `.toXmlString(pretty: true)` serializa el documento con indentacion.

Agrega la dependencia en `pubspec.yaml`:

```yaml
dependencies:
  xml: ^6.5.0
```

## Ejemplo practico basico

```dart
import 'package:xml/xml.dart';

void main() {
  const raw = '<libro><titulo>1984</titulo><autor>Orwell</autor></libro>';
  final doc = XmlDocument.parse(raw);
  final titulo = doc.findAllElements('titulo').single.innerText;
  print(titulo); // 1984
}
```

## Ejemplo: crear y serializar XML con XmlBuilder

```dart
import 'package:xml/xml.dart';

void main() {
  final builder = XmlBuilder();
  builder.element('catalogo', nest: () {
    builder.element('libro', nest: () {
      builder.element('titulo', nest: 'Dune');
      builder.element('autor', nest: 'Frank Herbert');
      builder.element('anio', nest: '1965');
    });
    builder.element('libro', nest: () {
      builder.element('titulo', nest: '1984');
      builder.element('autor', nest: 'George Orwell');
      builder.element('anio', nest: '1949');
    });
  });
  final doc = builder.buildDocument();
  print(doc.toXmlString(pretty: true));
}
```

## Ejemplo: atributos y multiples nodos

```dart
import 'package:xml/xml.dart';

void main() {
  const raw = '''<personas>
    <persona id="1" nombre="Ana" activo="true" />
    <persona id="2" nombre="Luis" activo="false" />
  </personas>''';

  final doc = XmlDocument.parse(raw);
  for (final p in doc.findAllElements('persona')) {
    final nombre = p.getAttribute('nombre') ?? 'desconocido';
    final activo = p.getAttribute('activo') == 'true';
    print('$nombre - activo: $activo');
  }
}
```

## Ejemplo: modificar un documento XML existente

```dart
import 'package:xml/xml.dart';

void main() {
  const raw = '<config><version>1.0</version><debug>false</debug></config>';
  final doc = XmlDocument.parse(raw);

  // Cambiar el valor de un elemento
  final debugEl = doc.findAllElements('debug').single;
  debugEl.children
    ..clear()
    ..add(XmlText('true'));

  print(doc.toXmlString(pretty: true));
}
```

## Ejercicios propuestos

1. Lee un XML con varios libros y muestra sus titulos.
2. Crea un XML con una lista de productos que incluya atributos de precio.
3. Parsea el XML de ejercicio 2, filtra los productos con precio mayor a 10 y muestra sus nombres.

### Soluciones

```dart
// Ejercicio 1
import 'package:xml/xml.dart';
void main() {
  const raw = '<libros>'
      '<libro><titulo>A</titulo></libro>'
      '<libro><titulo>B</titulo></libro>'
      '</libros>';
  final doc = XmlDocument.parse(raw);
  for (final l in doc.findAllElements('titulo')) {
    print(l.innerText);
  }
}

// Ejercicio 2
import 'package:xml/xml.dart';
void main() {
  final builder = XmlBuilder();
  builder.element('productos', nest: () {
    builder.element('producto', attributes: {'precio': '15.00'}, nest: () {
      builder.element('nombre', nest: 'Camiseta');
    });
    builder.element('producto', attributes: {'precio': '8.50'}, nest: () {
      builder.element('nombre', nest: 'Calcetines');
    });
  });
  print(builder.buildDocument().toXmlString(pretty: true));
}

// Ejercicio 3
import 'package:xml/xml.dart';
void main() {
  const raw = '<productos>'
      '<producto precio="15.00"><nombre>Camiseta</nombre></producto>'
      '<producto precio="8.50"><nombre>Calcetines</nombre></producto>'
      '</productos>';
  final doc = XmlDocument.parse(raw);
  for (final p in doc.findAllElements('producto')) {
    final precio = double.parse(p.getAttribute('precio') ?? '0');
    if (precio > 10) {
      print(p.findElements('nombre').single.innerText);
    }
  }
}
```

## Buenas practicas

- Usa `xml` 6.x; evita versiones anteriores que tienen APIs distintas.
- Envuelve `XmlDocument.parse` en un `try/catch` para capturar `XmlParserException`.
- Usa `getAttribute` con un valor por defecto (`?? ''`) para evitar nulls inesperados.
- Prefiere `innerText` sobre `.text` en versiones modernas del paquete `xml`.
- Para documentos grandes, considera procesar el XML como stream en lugar de cargarlo completo en memoria.

## Errores comunes

- No capturar `XmlParserException` cuando el XML esta malformado.
- Asumir que `findAllElements` retorna al menos un elemento sin verificar.
- Usar `.text` en lugar de `.innerText` en versiones actuales del paquete.
- Olvidar agregar la dependencia `xml` al `pubspec.yaml`.
