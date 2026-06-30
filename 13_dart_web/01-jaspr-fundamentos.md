# 1. Jaspr: Dart en el navegador

## Introducción

Dart compila a JavaScript y a WebAssembly, lo que lo convierte en una opción real para el desarrollo web. **Jaspr** es el framework web nativo de Dart: genera HTML real (no un canvas), aplica CSS nativo del navegador, es indexable por motores de búsqueda y comparte el mismo lenguaje y los mismos modelos que el servidor Shelf que construiste en el módulo 12. Esta lección cubre Jaspr de arriba a abajo. En la lección 2 conectarás este frontend con la API backend para completar el stack full-stack Dart.

---

## Jaspr: framework web Dart con SSR

### ¿Qué es Jaspr?

Jaspr es un framework web escrito íntegramente en Dart cuyo modelo de componentes está inspirado en Flutter: el mismo patrón `StatelessComponent`/`StatefulComponent`, el mismo `BuildContext`, el mismo ciclo `setState`. La diferencia fundamental es que Jaspr **genera HTML real** en lugar de dibujar en un canvas, lo cual significa:

- Los bots de búsqueda leen el contenido directamente.
- El navegador aplica estilos CSS nativos.
- Lectores de pantalla y tecnologías de accesibilidad funcionan sin adaptadores.
- El bundle inicial puede ser mucho más pequeño que el de Flutter Web.

Jaspr soporta tres modos de renderizado:

| Modo | Cómo funciona | Mejor para |
| --- | --- | --- |
| **SSR + hidratación** | Servidor genera HTML; cliente lo reactiva | SEO + interactividad |
| **CSR** | Solo cliente, bundle JS | Apps internas sin SEO |
| **Generación estática** | HTML pre-generado en build | Blogs, docs, landing pages |

---

### Instalación y estructura del proyecto

```bash
dart pub global activate jaspr_cli

jaspr create mi_web          # asistente interactivo (elige SSR)
cd mi_web
jaspr serve                  # dev server con hot reload en http://localhost:8080
```

El proyecto generado tiene esta estructura:

```text
mi_web/
  bin/
    server.dart              # punto de entrada del servidor SSR
  lib/
    app.dart                 # componente raíz
    components/              # componentes reutilizables
    pages/                   # páginas (una por ruta)
  web/
    main.dart                # punto de entrada del cliente (hidratación)
    styles.css               # estilos globales
  pubspec.yaml
```

```yaml
# pubspec.yaml
name: mi_web
environment:
  sdk: '>=3.12.0 <4.0.0'

dependencies:
  jaspr: ^0.18.0
  jaspr_router: ^0.5.0       # routing declarativo

dev_dependencies:
  jaspr_cli: ^0.18.0
  build_runner: ^2.4.0
```

---

### HTML DSL: cómo Jaspr representa el DOM

En lugar de escribir HTML en strings, Jaspr usa funciones de Dart que mapean 1:1 con los elementos HTML. Esto te da autocompletado, null safety y refactoring seguro:

```dart
import 'package:jaspr/jaspr.dart';

// Elementos HTML → funciones de Dart
div(
  id: 'contenedor',
  classes: 'card destacada',  // class de CSS
  styles: Styles.raw({'border': '1px solid #ccc', 'padding': '16px'}),
  [
    h2([text('Título de la tarjeta')]),
    p(classes: 'descripcion', [text('Texto de ejemplo')]),
    img(src: '/imagen.png', alt: 'descripción'),
    a(href: '/detalle', [text('Ver más')]),
  ],
)

// Atributos HTML adicionales: usa el parámetro `attributes`
input(
  type: InputType.text,
  attributes: {'placeholder': 'Escribe algo...', 'maxlength': '100'},
  [],
)
```

Referencia rápida de elementos disponibles:

```dart
// Estructura
div, section, article, header, footer, nav, main, aside, span

// Texto
h1, h2, h3, h4, h5, h6, p, strong, em, code, pre, blockquote

// Listas
ul, ol, li, dl, dt, dd

// Formulario
form, input, textarea, select, option, button, label, fieldset

// Media
img, video, audio, source, figure, figcaption

// Tabla
table, thead, tbody, tr, th, td

// Misceláneos
a, br, hr, meta, link, script, style
```

---

### Componentes sin estado

```dart
// lib/components/tarjeta_producto.dart
import 'package:jaspr/jaspr.dart';

class TarjetaProducto extends StatelessComponent {
  const TarjetaProducto({
    required this.nombre,
    required this.precio,
    this.imagenUrl,
    super.key,
  });

  final String nombre;
  final double precio;
  final String? imagenUrl;

  @override
  Iterable<Component> build(BuildContext context) sync* {
    yield article(classes: 'producto-card', [
      if (imagenUrl != null)
        img(src: imagenUrl!, alt: nombre, classes: 'producto-img'),
      div(classes: 'producto-info', [
        h3([text(nombre)]),
        p(classes: 'precio', [text('\$${precio.toStringAsFixed(2)}')]),
      ]),
    ]);
  }
}
```

### Componentes con estado

```dart
// lib/components/buscador.dart
import 'package:jaspr/jaspr.dart';

class Buscador extends StatefulComponent {
  const Buscador({required this.onBuscar, super.key});
  final void Function(String termino) onBuscar;

  @override
  State<Buscador> createState() => _BuscadorState();
}

class _BuscadorState extends State<Buscador> {
  String _termino = '';

  @override
  Iterable<Component> build(BuildContext context) sync* {
    yield form(
      events: events(onSubmit: (e) {
        e.preventDefault();
        component.onBuscar(_termino);
      }),
      [
        input(
          type: InputType.text,
          value: _termino,
          events: inputEvents(onInput: (valor) => setState(() => _termino = valor)),
          attributes: {'placeholder': 'Buscar productos...'},
          [],
        ),
        button(type: ButtonType.submit, [text('Buscar')]),
      ],
    );
  }
}
```

---

### Routing con `jaspr_router`

`jaspr_router` es el paquete oficial de routing para Jaspr. Define rutas declarativamente y soporta rutas anidadas, parámetros y redirecciones:

```dart
// lib/app.dart
import 'package:jaspr/jaspr.dart';
import 'package:jaspr_router/jaspr_router.dart';
import 'pages/inicio.dart';
import 'pages/productos.dart';
import 'pages/detalle_producto.dart';
import 'pages/no_encontrado.dart';

class App extends StatelessComponent {
  const App({super.key});

  @override
  Iterable<Component> build(BuildContext context) sync* {
    yield Router(routes: [
      Route(path: '/', builder: (context, state) => const PaginaInicio()),
      Route(path: '/productos', builder: (context, state) => const PaginaProductos()),
      Route(
        path: '/productos/:id',  // parámetro dinámico
        builder: (context, state) {
          final id = int.parse(state.pathParameters['id']!);
          return PaginaDetalleProducto(id: id);
        },
      ),
      Route(path: '/acerca', builder: (context, state) => const PaginaAcerca()),
    ], errorBuilder: (context, state) => const PaginaNoEncontrado());
  }
}
```

```dart
// Navegar desde cualquier componente
import 'package:jaspr_router/jaspr_router.dart';

// Navegar con push
context.push('/productos/42');

// Reemplazar la ruta actual (sin volver atrás)
context.replace('/inicio');

// Leer parámetros en la página de destino
class PaginaDetalleProducto extends StatelessComponent {
  const PaginaDetalleProducto({required this.id, super.key});
  final int id;

  @override
  Iterable<Component> build(BuildContext context) sync* {
    yield div([h1([text('Producto #$id')])]);
  }
}
```

**Barra de navegación reutilizable con `Link`:**

```dart
class NavBar extends StatelessComponent {
  const NavBar({super.key});

  @override
  Iterable<Component> build(BuildContext context) sync* {
    yield nav(classes: 'navbar', [
      Link(to: '/', child: span([text('Inicio')])),
      Link(to: '/productos', child: span([text('Productos')])),
      Link(to: '/acerca', child: span([text('Acerca')])),
    ]);
  }
}
```

---

### Datos asíncronos: cargar desde una API

El patrón estándar en Jaspr para datos remotos es `AsyncStatefulComponent` o manejar el estado de carga manualmente con `StatefulComponent`:

```dart
// lib/pages/pagina_productos.dart
import 'package:jaspr/jaspr.dart';
import '../models/producto.dart';
import '../services/producto_service.dart';

class PaginaProductos extends StatefulComponent {
  const PaginaProductos({super.key});

  @override
  State<PaginaProductos> createState() => _PaginaProductosState();
}

class _PaginaProductosState extends State<PaginaProductos> {
  List<Producto>? _productos;
  String? _error;

  @override
  Future<void> initState() async {
    super.initState();
    try {
      final lista = await ProductoService().listar();
      setState(() => _productos = lista);
    } catch (e) {
      setState(() => _error = e.toString());
    }
  }

  @override
  Iterable<Component> build(BuildContext context) sync* {
    if (_error != null) {
      yield div(classes: 'error', [text('Error: $_error')]);
      return;
    }

    if (_productos == null) {
      yield div(classes: 'loading', [text('Cargando...')]);
      return;
    }

    yield section(classes: 'productos-grid', [
      for (final p in _productos!)
        TarjetaProducto(nombre: p.nombre, precio: p.precio, imagenUrl: p.imagenUrl),
    ]);
  }
}
```

```dart
// lib/services/producto_service.dart
import 'dart:convert';
import 'package:http/http.dart' as http;
import '../models/producto.dart';

class ProductoService {
  final String _base = const String.fromEnvironment(
    'API_URL',
    defaultValue: 'http://localhost:8080',
  );

  Future<List<Producto>> listar() async {
    final response = await http.get(Uri.parse('$_base/productos'));
    if (response.statusCode != 200) throw Exception('Error ${response.statusCode}');
    final lista = jsonDecode(response.body) as List;
    return lista.map((j) => Producto.fromJson(j as Map<String, dynamic>)).toList();
  }
}
```

---

### Compartir modelos entre Jaspr y el backend

Una de las ventajas clave de full-stack Dart es que el mismo modelo puede usarse en el servidor (Shelf/Dart Frog) y en el cliente (Jaspr) sin duplicar código. Usa un paquete compartido en un pub workspace:

```text
monorepo/
  pubspec.yaml               # workspace root
  packages/
    compartido/              # modelos, DTOs, validaciones
      lib/
        src/models/producto.dart
        src/models/usuario.dart
      pubspec.yaml
    backend/                 # Shelf API
      pubspec.yaml           # depende de compartido
    frontend/                # Jaspr app
      pubspec.yaml           # depende de compartido
```

```yaml
# monorepo/pubspec.yaml
name: monorepo
environment:
  sdk: '>=3.12.0 <4.0.0'
workspace:
  - packages/compartido
  - packages/backend
  - packages/frontend
```

```dart
// packages/compartido/lib/src/models/producto.dart
// Este archivo lo usan tanto el backend como el frontend

class Producto {
  const Producto({
    required this.id,
    required this.nombre,
    required this.precio,
    this.imagenUrl,
  });

  final int id;
  final String nombre;
  final double precio;
  final String? imagenUrl;

  factory Producto.fromJson(Map<String, dynamic> json) => Producto(
        id: json['id'] as int,
        nombre: json['nombre'] as String,
        precio: (json['precio'] as num).toDouble(),
        imagenUrl: json['imagen_url'] as String?,
      );

  Map<String, dynamic> toJson() => {
        'id': id,
        'nombre': nombre,
        'precio': precio,
        if (imagenUrl != null) 'imagen_url': imagenUrl,
      };
}
```

---

### Formularios y validación

```dart
// lib/components/formulario_contacto.dart
import 'package:jaspr/jaspr.dart';

sealed class EstadoEnvio {}
final class Inactivo extends EstadoEnvio {}
final class Enviando extends EstadoEnvio {}
final class Exito extends EstadoEnvio {}
final class Fallo extends EstadoEnvio {
  const Fallo(this.mensaje);
  final String mensaje;
}

class FormularioContacto extends StatefulComponent {
  const FormularioContacto({super.key});

  @override
  State<FormularioContacto> createState() => _FormularioContactoState();
}

class _FormularioContactoState extends State<FormularioContacto> {
  String _nombre = '';
  String _email = '';
  String _mensaje = '';
  String? _errores;
  EstadoEnvio _estado = Inactivo();

  String? _validar() {
    if (_nombre.isEmpty) return 'El nombre es obligatorio.';
    if (!_email.contains('@')) return 'Email inválido.';
    if (_mensaje.length < 10) return 'El mensaje es demasiado corto.';
    return null;
  }

  Future<void> _enviar() async {
    final error = _validar();
    if (error != null) {
      setState(() => _errores = error);
      return;
    }
    setState(() {
      _errores = null;
      _estado = Enviando();
    });
    try {
      // Simula llamada a la API
      await Future.delayed(const Duration(seconds: 1));
      setState(() => _estado = Exito());
    } catch (e) {
      setState(() => _estado = Fallo(e.toString()));
    }
  }

  @override
  Iterable<Component> build(BuildContext context) sync* {
    if (_estado is Exito) {
      yield p(classes: 'success', [text('Mensaje enviado. Gracias!')]);
      return;
    }

    yield form(
      events: events(onSubmit: (e) { e.preventDefault(); _enviar(); }),
      [
        div(classes: 'field', [
          label(htmlFor: 'nombre', [text('Nombre')]),
          input(
            id: 'nombre',
            type: InputType.text,
            value: _nombre,
            events: inputEvents(onInput: (v) => setState(() => _nombre = v)),
            [],
          ),
        ]),
        div(classes: 'field', [
          label(htmlFor: 'email', [text('Email')]),
          input(
            id: 'email',
            type: InputType.email,
            value: _email,
            events: inputEvents(onInput: (v) => setState(() => _email = v)),
            [],
          ),
        ]),
        div(classes: 'field', [
          label(htmlFor: 'msg', [text('Mensaje')]),
          textarea(
            id: 'msg',
            rows: 4,
            events: inputEvents(onInput: (v) => setState(() => _mensaje = v)),
            [text(_mensaje)],
          ),
        ]),
        if (_errores != null)
          p(classes: 'error', [text(_errores!)]),
        button(
          type: ButtonType.submit,
          disabled: _estado is Enviando,
          [text(_estado is Enviando ? 'Enviando...' : 'Enviar')],
        ),
        if (_estado is Fallo)
          p(classes: 'error', [text((_estado as Fallo).mensaje)]),
      ],
    );
  }
}
```

---

### Estilos CSS en Jaspr

Jaspr no impone ningún sistema de estilos. Puedes usar cualquier combinación:

**1. Hoja de estilos global en `web/styles.css`:**

```css
/* web/styles.css */
.producto-card {
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 16px;
}

.precio {
  color: #2563eb;
  font-weight: bold;
}
```

**2. Estilos inline desde Dart con `Styles.raw`:**

```dart
div(
  styles: Styles.raw({
    'display': 'grid',
    'grid-template-columns': 'repeat(3, 1fr)',
    'gap': '16px',
  }),
  [...],
)
```

**3. CSS Modules (con `jaspr_tailwind` o clases de Tailwind):**

```yaml
# pubspec.yaml
dev_dependencies:
  jaspr_tailwind: ^0.3.0
```

```dart
// Las clases de Tailwind se aplican directamente con classes:
div(classes: 'grid grid-cols-3 gap-4 p-8', [
  div(classes: 'rounded-lg border p-4 shadow-sm', [
    h3(classes: 'text-lg font-semibold', [text('Producto')]),
  ]),
])
```

---

### Compilar y desplegar

```bash
# Build de producción (genera carpeta build/)
jaspr build

# El output incluye:
#   build/bin/server   -> ejecutable AOT del servidor SSR
#   build/web/         -> assets estáticos (JS, CSS, imágenes)
```

**Dockerfile para Jaspr SSR:**

```dockerfile
# Etapa 1: compilar
FROM dart:3.12 AS builder
WORKDIR /app
COPY pubspec.* ./
RUN dart pub get
COPY . .
RUN dart pub global activate jaspr_cli && jaspr build

# Etapa 2: imagen mínima de runtime
FROM debian:bookworm-slim
WORKDIR /app
COPY --from=builder /app/build/bin/server ./server
COPY --from=builder /app/build/web ./web
EXPOSE 8080
CMD ["./server"]
```

**Generación estática (para sitios sin interactividad de servidor):**

```bash
jaspr build --mode static   # genera HTML puro en build/web/
# Se puede subir directamente a Netlify, Vercel, GitHub Pages
```

---

## `dart:js_interop` en Jaspr: acceder al navegador

Dentro de un componente Jaspr puedes llamar a APIs del navegador usando `dart:js_interop`. El caso más útil es `localStorage` para persistir el token JWT entre recargas:

```dart
import 'dart:js_interop';

@JS('localStorage.getItem')
external JSString? _getItem(String key);

@JS('localStorage.setItem')
external void _setItem(String key, String value);

@JS('localStorage.removeItem')
external void _removeItem(String key);

class LocalStorage {
  static String? get(String key) => _getItem(key)?.toDart;
  static void set(String key, String value) => _setItem(key, value);
  static void remove(String key) => _removeItem(key);
}
```

Esto reemplaza el antiguo `dart:html` (en proceso de deprecación) y funciona tanto en compilación JS como WASM. En la lección 2 usarás `LocalStorage` para guardar el token de autenticación.

---

## Recursos

| Recurso | Descripción |
| --- | --- |
| jaspr.dev | Documentación oficial de Jaspr |
| pub.dev/packages/jaspr | Paquete en pub.dev |
| pub.dev/packages/jaspr_router | Routing para Jaspr |
| dart.dev/interop/js-interop | Guía de `dart:js_interop` |

## Buenas prácticas

- Extrae la carga de datos al `initState()` de cada componente; nunca hagas peticiones HTTP dentro de `build()`.
- Modela los estados de carga con `sealed class` (Cargando / Exito / Error): el switch exhaustivo garantiza que no olvidas ningún caso.
- Organiza la lógica de negocio en un paquete `compartido` dentro de un pub workspace; el backend y el frontend Jaspr lo comparten sin duplicar código.
- Usa `dart:js_interop` (no `dart:html`) en cualquier interop con el navegador; es el estándar actual y compatible con WASM.
- Configura la URL del backend con `String.fromEnvironment('API_URL')` para que sea diferente en dev y en producción sin tocar el código.

## Errores comunes

- Hacer peticiones HTTP sin configurar CORS en el servidor: el navegador las bloqueará aunque el endpoint responda correctamente.
- Olvidar `e.preventDefault()` en el evento `onSubmit` de un formulario: el navegador recargará la página y perderás el estado.
- Usar `dart:html` en código nuevo: está deprecated; usa `dart:js_interop` en su lugar.

---

**Siguiente lección:** [Proyecto full-stack: Jaspr + Shelf](./02-proyecto-fullstack-dart.md)
