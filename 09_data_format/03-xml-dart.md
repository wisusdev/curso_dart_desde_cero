# 3. XML en Dart (lectura y escritura)

## 📚 Introducción

Aunque JSON es más común, XML sigue siendo importante en integración de sistemas. Dart permite leer y escribir XML usando paquetes externos como `xml`.

## 📝 Explicación

- El paquete `xml` permite parsear, crear y modificar XML.
- Se pueden navegar nodos, atributos y valores.

## 💻 Ejemplo práctico básico

```dart
import 'package:xml/xml.dart';

void main() {
  final raw = '<libro><titulo>1984</titulo><autor>Orwell</autor></libro>';
  final doc = XmlDocument.parse(raw);
  print(doc.findAllElements('titulo').single.text); // 1984
}
```

## Ejemplo avanzado: crear y modificar XML

```dart
void main() {
  final builder = XmlBuilder();
  builder.element('catalogo', nest: () {
    builder.element('libro', nest: () {
      builder.element('titulo', nest: 'Dune');
      builder.element('autor', nest: 'Frank Herbert');
    });
  });
  final doc = builder.buildDocument();
  print(doc.toXmlString(pretty: true));
}
```

## Ejemplo avanzado: atributos y múltiples nodos

```dart
void main() {
  final raw = '''<personas>
    <persona id="1" nombre="Ana" />
    <persona id="2" nombre="Luis" />
  </personas>''';
  final doc = XmlDocument.parse(raw);
  for (var p in doc.findAllElements('persona')) {
    print('${p.getAttribute('nombre')}');
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Lee un XML con varios libros y muestra sus títulos.
2. Crea un XML con una lista de productos.

### Soluciones

```dart
// Ejercicio 1
import 'package:xml/xml.dart';
void main() {
  final raw = '<libros><libro><titulo>A</titulo></libro><libro><titulo>B</titulo></libro></libros>';
  final doc = XmlDocument.parse(raw);
  for (var l in doc.findAllElements('titulo')) {
    print(l.text);
  }
}

// Ejercicio 2
import 'package:xml/xml.dart';
void main() {
  final builder = XmlBuilder();
  builder.element('productos', nest: () {
    builder.element('producto', nest: () {
      builder.element('nombre', nest: 'Camiseta');
    });
    builder.element('producto', nest: () {
      builder.element('nombre', nest: 'Pantalón');
    });
  });
  print(builder.buildDocument().toXmlString(pretty: true));
}
```

## ✅ Buenas prácticas

- Usa el paquete `xml` para manipular XML.
- Valida la estructura antes de procesar.

## ⚠️ Errores comunes

- No manejar excepciones de parseo.
- Asumir que los nodos siempre existen.
