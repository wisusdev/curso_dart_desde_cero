# 2. Proyecto Full-Stack Dart: Jaspr + Shelf

## Introducción

La propuesta de valor de full-stack Dart es exactamente la misma que la de full-stack TypeScript: **mismo lenguaje en el servidor y en el navegador**. Pero aquí tienes una ventaja extra: al compartir código a través de un pub workspace, los modelos que el backend serializa a JSON son los mismos que el frontend deserializa. No hay interfaces duplicadas ni riesgo de desincronización de tipos.

Esta lección construye un gestor de tareas completo:

- **Backend**: la API del módulo 12, lección 13 (autenticación JWT + CRUD de tareas)
- **Frontend**: una app Jaspr que consume esa API con login, lista, creación, edición y eliminación

---

## Estructura del monorepo

```text
dart_fullstack/
  pubspec.yaml               ← workspace root (Dart 3.5+)
  packages/
    compartido/              ← modelos y DTOs compartidos
      lib/src/models/
        tarea.dart
        usuario.dart
        auth_dto.dart
        api_error.dart
      pubspec.yaml
    backend/                 ← la API Shelf (módulo 12, lección 13)
      bin/server.dart
      lib/...
      pubspec.yaml
    frontend/                ← la app Jaspr
      bin/server.dart        ← servidor SSR de Jaspr
      lib/...
      web/
      pubspec.yaml
```

```yaml
# dart_fullstack/pubspec.yaml — workspace root
name: dart_fullstack
environment:
  sdk: '>=3.12.0 <4.0.0'
workspace:
  - packages/compartido
  - packages/backend
  - packages/frontend
```

---

## El paquete compartido

Estos modelos los usa tanto el backend (al construir responses) como el frontend (al parsear responses).

```dart
// packages/compartido/lib/src/models/tarea.dart
class Tarea {
  const Tarea({
    required this.id,
    required this.titulo,
    required this.completada,
    required this.creadaEn,
  });

  final int id;
  final String titulo;
  final bool completada;
  final DateTime creadaEn;

  factory Tarea.fromJson(Map<String, dynamic> json) => Tarea(
        id: json['id'] as int,
        titulo: json['titulo'] as String,
        completada: json['completada'] as bool,
        creadaEn: DateTime.parse(json['creada_en'] as String),
      );

  Map<String, dynamic> toJson() => {
        'id': id,
        'titulo': titulo,
        'completada': completada,
        'creada_en': creadaEn.toUtc().toIso8601String(),
      };

  Tarea copyWith({String? titulo, bool? completada}) => Tarea(
        id: id,
        titulo: titulo ?? this.titulo,
        completada: completada ?? this.completada,
        creadaEn: creadaEn,
      );
}
```

```dart
// packages/compartido/lib/src/models/auth_dto.dart
class LoginRequest {
  const LoginRequest({required this.email, required this.contrasena});
  final String email;
  final String contrasena;
  Map<String, dynamic> toJson() => {'email': email, 'contrasena': contrasena};
}

class RegistroRequest {
  const RegistroRequest({
    required this.email,
    required this.nombre,
    required this.contrasena,
  });
  final String email;
  final String nombre;
  final String contrasena;
  Map<String, dynamic> toJson() =>
      {'email': email, 'nombre': nombre, 'contrasena': contrasena};
}

class AuthResponse {
  const AuthResponse({required this.token, required this.usuario});
  final String token;
  final Usuario usuario;

  factory AuthResponse.fromJson(Map<String, dynamic> json) => AuthResponse(
        token: json['token'] as String,
        usuario: Usuario.fromJson(json['usuario'] as Map<String, dynamic>),
      );
}
```

```dart
// packages/compartido/lib/src/models/usuario.dart
class Usuario {
  const Usuario({required this.id, required this.email, required this.nombre});
  final int id;
  final String email;
  final String nombre;

  factory Usuario.fromJson(Map<String, dynamic> json) => Usuario(
        id: json['id'] as int,
        email: json['email'] as String,
        nombre: json['nombre'] as String,
      );
}
```

```dart
// packages/compartido/lib/src/models/api_error.dart
class ApiError implements Exception {
  const ApiError({required this.mensaje, required this.codigo});
  final String mensaje;
  final int codigo;

  factory ApiError.fromJson(Map<String, dynamic> json) => ApiError(
        mensaje: json['error'] as String,
        codigo: json['codigo'] as int,
      );

  @override
  String toString() => 'ApiError($codigo): $mensaje';
}
```

```dart
// packages/compartido/lib/compartido.dart — barrel export
export 'src/models/tarea.dart';
export 'src/models/usuario.dart';
export 'src/models/auth_dto.dart';
export 'src/models/api_error.dart';
```

---

## Frontend Jaspr: configuración

```yaml
# packages/frontend/pubspec.yaml
name: frontend
environment:
  sdk: '>=3.12.0 <4.0.0'
  resolution: workspace

dependencies:
  jaspr: ^0.18.0
  jaspr_router: ^0.5.0
  http: ^1.2.0
  compartido:
    path: ../compartido

dev_dependencies:
  jaspr_cli: ^0.18.0
  build_runner: ^2.4.0
```

---

## Servicio HTTP: ApiService

```dart
// packages/frontend/lib/services/api_service.dart
import 'dart:convert';
import 'package:http/http.dart' as http;
import 'package:compartido/compartido.dart';

class ApiService {
  ApiService({required this.baseUrl, this.token});

  final String baseUrl;
  String? token;

  Map<String, String> get _headers => {
        'Content-Type': 'application/json',
        if (token != null) 'Authorization': 'Bearer $token',
      };

  // --- Auth ---

  Future<AuthResponse> registro(RegistroRequest req) async {
    final res = await http.post(
      Uri.parse('$baseUrl/api/auth/registro'),
      headers: _headers,
      body: jsonEncode(req.toJson()),
    );
    _verificar(res);
    return AuthResponse.fromJson(jsonDecode(res.body) as Map<String, dynamic>);
  }

  Future<AuthResponse> login(LoginRequest req) async {
    final res = await http.post(
      Uri.parse('$baseUrl/api/auth/login'),
      headers: _headers,
      body: jsonEncode(req.toJson()),
    );
    _verificar(res);
    return AuthResponse.fromJson(jsonDecode(res.body) as Map<String, dynamic>);
  }

  // --- Tareas ---

  Future<List<Tarea>> listarTareas() async {
    final res = await http.get(Uri.parse('$baseUrl/api/tareas'), headers: _headers);
    _verificar(res);
    return (jsonDecode(res.body) as List)
        .map((j) => Tarea.fromJson(j as Map<String, dynamic>))
        .toList();
  }

  Future<Tarea> crearTarea(String titulo) async {
    final res = await http.post(
      Uri.parse('$baseUrl/api/tareas'),
      headers: _headers,
      body: jsonEncode({'titulo': titulo}),
    );
    _verificar(res);
    return Tarea.fromJson(jsonDecode(res.body) as Map<String, dynamic>);
  }

  Future<Tarea> actualizarTarea(int id, {String? titulo, bool? completada}) async {
    final res = await http.put(
      Uri.parse('$baseUrl/api/tareas/$id'),
      headers: _headers,
      body: jsonEncode({
        if (titulo != null) 'titulo': titulo,
        if (completada != null) 'completada': completada,
      }),
    );
    _verificar(res);
    return Tarea.fromJson(jsonDecode(res.body) as Map<String, dynamic>);
  }

  Future<void> eliminarTarea(int id) async {
    final res = await http.delete(
      Uri.parse('$baseUrl/api/tareas/$id'),
      headers: _headers,
    );
    _verificar(res);
  }

  void _verificar(http.Response res) {
    if (res.statusCode >= 400) {
      throw ApiError.fromJson(jsonDecode(res.body) as Map<String, dynamic>);
    }
  }
}
```

---

## Gestión del token (localStorage)

```dart
// packages/frontend/lib/services/token_store.dart
import 'dart:js_interop';

@JS('localStorage.getItem')
external JSString? _getItem(String key);

@JS('localStorage.setItem')
external void _setItem(String key, String value);

@JS('localStorage.removeItem')
external void _removeItem(String key);

const _key = 'dart_token';

class TokenStore {
  static String? get() => _getItem(_key)?.toDart;
  static void set(String token) => _setItem(_key, token);
  static void clear() => _removeItem(_key);
}
```

---

## App root: routing y guard de autenticación

```dart
// packages/frontend/lib/app.dart
import 'package:jaspr/jaspr.dart';
import 'package:jaspr_router/jaspr_router.dart';
import 'pages/pagina_login.dart';
import 'pages/pagina_tareas.dart';
import 'services/token_store.dart';

class App extends StatelessComponent {
  const App({super.key});

  @override
  Iterable<Component> build(BuildContext context) sync* {
    yield Router(
      routes: [
        Route(path: '/login', builder: (ctx, _) => const PaginaLogin()),
        Route(
          path: '/tareas',
          builder: (ctx, state) {
            // Guard: si no hay token, redirigir al login
            if (TokenStore.get() == null) {
              WidgetsBinding.instance.addPostFrameCallback((_) => ctx.replace('/login'));
              return const _Redirigiendo();
            }
            return const PaginaTareas();
          },
        ),
        Route(path: '/', builder: (ctx, _) {
          WidgetsBinding.instance.addPostFrameCallback((_) {
            ctx.replace(TokenStore.get() != null ? '/tareas' : '/login');
          });
          return const _Redirigiendo();
        }),
      ],
    );
  }
}

class _Redirigiendo extends StatelessComponent {
  const _Redirigiendo();

  @override
  Iterable<Component> build(BuildContext context) sync* {
    yield p([text('Cargando...')]);
  }
}
```

---

## Página de Login

```dart
// packages/frontend/lib/pages/pagina_login.dart
import 'package:jaspr/jaspr.dart';
import 'package:jaspr_router/jaspr_router.dart';
import 'package:compartido/compartido.dart';
import '../services/api_service.dart';
import '../services/token_store.dart';

sealed class _Estado {}
final class _Inactivo extends _Estado {}
final class _Cargando extends _Estado {}
final class _Error extends _Estado {
  const _Error(this.mensaje);
  final String mensaje;
}

class PaginaLogin extends StatefulComponent {
  const PaginaLogin({super.key});

  @override
  State<PaginaLogin> createState() => _PaginaLoginState();
}

class _PaginaLoginState extends State<PaginaLogin> {
  final _api = ApiService(
    baseUrl: const String.fromEnvironment('API_URL', defaultValue: 'http://localhost:8181'),
  );

  String _email = '';
  String _contrasena = '';
  _Estado _estado = _Inactivo();

  Future<void> _login() async {
    if (_email.isEmpty || _contrasena.isEmpty) {
      setState(() => _estado = const _Error('Completa todos los campos'));
      return;
    }
    setState(() => _estado = _Cargando());
    try {
      final auth = await _api.login(LoginRequest(email: _email, contrasena: _contrasena));
      TokenStore.set(auth.token);
      context.go('/tareas');
    } on ApiError catch (e) {
      setState(() => _estado = _Error(e.mensaje));
    } catch (_) {
      setState(() => _estado = const _Error('Error de conexión'));
    }
  }

  @override
  Iterable<Component> build(BuildContext context) sync* {
    yield main_(classes: 'login-page', [
      div(classes: 'login-card', [
        h1([text('Tareas Dart')]),
        p(classes: 'subtitle', [text('Inicia sesión para continuar')]),
        form(
          events: events(onSubmit: (e) { e.preventDefault(); _login(); }),
          [
            div(classes: 'field', [
              label(htmlFor: 'email', [text('Email')]),
              input(
                id: 'email',
                type: InputType.email,
                value: _email,
                events: inputEvents(onInput: (v) => setState(() => _email = v)),
                attributes: {'placeholder': 'tu@email.com', 'autocomplete': 'email'},
                [],
              ),
            ]),
            div(classes: 'field', [
              label(htmlFor: 'pass', [text('Contraseña')]),
              input(
                id: 'pass',
                type: InputType.password,
                value: _contrasena,
                events: inputEvents(onInput: (v) => setState(() => _contrasena = v)),
                attributes: {'placeholder': '••••••', 'autocomplete': 'current-password'},
                [],
              ),
            ]),
            if (_estado is _Error)
              p(classes: 'error', [text((_estado as _Error).mensaje)]),
            button(
              type: ButtonType.submit,
              disabled: _estado is _Cargando,
              classes: 'btn-primary',
              [text(_estado is _Cargando ? 'Entrando...' : 'Iniciar sesión')],
            ),
            p(classes: 'registro-link', [
              text('¿Sin cuenta? '),
              a(href: '/registro', [text('Regístrate')]),
            ]),
          ],
        ),
      ]),
    ]);
  }
}
```

---

## Página de Tareas

```dart
// packages/frontend/lib/pages/pagina_tareas.dart
import 'package:jaspr/jaspr.dart';
import 'package:compartido/compartido.dart';
import '../services/api_service.dart';
import '../services/token_store.dart';
import '../components/tarea_item.dart';
import '../components/formulario_nueva_tarea.dart';

sealed class _EstadoTareas {}
final class _Cargando extends _EstadoTareas {}
final class _Cargadas extends _EstadoTareas {
  const _Cargadas(this.tareas);
  final List<Tarea> tareas;
}
final class _Error extends _EstadoTareas {
  const _Error(this.mensaje);
  final String mensaje;
}

class PaginaTareas extends StatefulComponent {
  const PaginaTareas({super.key});

  @override
  State<PaginaTareas> createState() => _PaginaTareasState();
}

class _PaginaTareasState extends State<PaginaTareas> {
  late final ApiService _api;

  @override
  void initState() {
    super.initState();
    _api = ApiService(
      baseUrl: const String.fromEnvironment('API_URL', defaultValue: 'http://localhost:8181'),
      token: TokenStore.get(),
    );
    _cargar();
  }

  _EstadoTareas _estado = _Cargando();

  Future<void> _cargar() async {
    try {
      final tareas = await _api.listarTareas();
      setState(() => _estado = _Cargadas(tareas));
    } on ApiError catch (e) {
      setState(() => _estado = _Error(e.mensaje));
    } catch (_) {
      setState(() => _estado = const _Error('No se pudo conectar al servidor'));
    }
  }

  Future<void> _crear(String titulo) async {
    final nueva = await _api.crearTarea(titulo);
    setState(() {
      final tareas = (_estado as _Cargadas).tareas;
      _estado = _Cargadas([nueva, ...tareas]);
    });
  }

  Future<void> _toggleCompletada(Tarea tarea) async {
    final actualizada = await _api.actualizarTarea(tarea.id, completada: !tarea.completada);
    _reemplazar(actualizada);
  }

  Future<void> _renombrar(Tarea tarea, String nuevoTitulo) async {
    final actualizada = await _api.actualizarTarea(tarea.id, titulo: nuevoTitulo);
    _reemplazar(actualizada);
  }

  Future<void> _eliminar(int id) async {
    await _api.eliminarTarea(id);
    setState(() {
      final tareas = (_estado as _Cargadas).tareas.where((t) => t.id != id).toList();
      _estado = _Cargadas(tareas);
    });
  }

  void _reemplazar(Tarea actualizada) {
    setState(() {
      final tareas = (_estado as _Cargadas).tareas
          .map((t) => t.id == actualizada.id ? actualizada : t)
          .toList();
      _estado = _Cargadas(tareas);
    });
  }

  void _cerrarSesion() {
    TokenStore.clear();
    context.go('/login');
  }

  @override
  Iterable<Component> build(BuildContext context) sync* {
    yield div(classes: 'tareas-page', [
      // Cabecera
      header(classes: 'topbar', [
        h1([text('Mis Tareas')]),
        button(
          events: events(onClick: (_) => _cerrarSesion()),
          classes: 'btn-link',
          [text('Cerrar sesión')],
        ),
      ]),

      main_(classes: 'contenido', [
        // Formulario para nueva tarea
        FormularioNuevaTarea(onCrear: _crear),

        // Lista
        switch (_estado) {
          _Cargando() => div(classes: 'loading', [text('Cargando tareas...')]),
          _Error(:final mensaje) => div(classes: 'error', [
              p([text(mensaje)]),
              button(
                events: events(onClick: (_) => _cargar()),
                [text('Reintentar')],
              ),
            ]),
          _Cargadas(:final tareas) when tareas.isEmpty =>
            p(classes: 'empty', [text('No tienes tareas. ¡Crea la primera!')]),
          _Cargadas(:final tareas) => ul(classes: 'lista-tareas', [
              for (final tarea in tareas)
                TareaItem(
                  key: ValueKey(tarea.id),
                  tarea: tarea,
                  onToggle: () => _toggleCompletada(tarea),
                  onRenombrar: (titulo) => _renombrar(tarea, titulo),
                  onEliminar: () => _eliminar(tarea.id),
                ),
            ]),
        },
      ]),
    ]);
  }
}
```

---

## Componentes de la lista

```dart
// packages/frontend/lib/components/tarea_item.dart
import 'package:jaspr/jaspr.dart';
import 'package:compartido/compartido.dart';

class TareaItem extends StatefulComponent {
  const TareaItem({
    required this.tarea,
    required this.onToggle,
    required this.onRenombrar,
    required this.onEliminar,
    super.key,
  });

  final Tarea tarea;
  final VoidCallback onToggle;
  final void Function(String) onRenombrar;
  final VoidCallback onEliminar;

  @override
  State<TareaItem> createState() => _TareaItemState();
}

class _TareaItemState extends State<TareaItem> {
  bool _editando = false;
  String _texto = '';

  @override
  void initState() {
    super.initState();
    _texto = component.tarea.titulo;
  }

  @override
  Iterable<Component> build(BuildContext context) sync* {
    final tarea = component.tarea;

    yield li(classes: 'tarea-item${tarea.completada ? ' completada' : ''}', [
      // Checkbox de completada
      input(
        type: InputType.checkbox,
        checked: tarea.completada,
        events: inputEvents(onChange: (_) => component.onToggle()),
        [],
      ),

      // Título o campo de edición
      if (_editando)
        input(
          type: InputType.text,
          value: _texto,
          events: inputEvents(
            onInput: (v) => setState(() => _texto = v),
            onKeyDown: (e) {
              if (e.key == 'Enter') {
                component.onRenombrar(_texto);
                setState(() => _editando = false);
              }
              if (e.key == 'Escape') setState(() { _editando = false; _texto = tarea.titulo; });
            },
          ),
          attributes: {'autofocus': ''},
          [],
        )
      else
        span(
          classes: 'tarea-titulo',
          events: events(onDblClick: (_) => setState(() { _editando = true; _texto = tarea.titulo; })),
          [text(tarea.titulo)],
        ),

      // Acciones
      div(classes: 'tarea-acciones', [
        button(
          events: events(onClick: (_) {
            if (_editando) {
              component.onRenombrar(_texto);
              setState(() => _editando = false);
            } else {
              setState(() { _editando = true; _texto = tarea.titulo; });
            }
          }),
          classes: 'btn-icon',
          [text(_editando ? 'Guardar' : 'Editar')],
        ),
        button(
          events: events(onClick: (_) => component.onEliminar()),
          classes: 'btn-icon btn-danger',
          [text('Eliminar')],
        ),
      ]),
    ]);
  }
}
```

```dart
// packages/frontend/lib/components/formulario_nueva_tarea.dart
import 'package:jaspr/jaspr.dart';

class FormularioNuevaTarea extends StatefulComponent {
  const FormularioNuevaTarea({required this.onCrear, super.key});
  final Future<void> Function(String titulo) onCrear;

  @override
  State<FormularioNuevaTarea> createState() => _FormularioNuevaTareaState();
}

class _FormularioNuevaTareaState extends State<FormularioNuevaTarea> {
  String _titulo = '';
  bool _enviando = false;

  Future<void> _enviar() async {
    final titulo = _titulo.trim();
    if (titulo.isEmpty) return;
    setState(() { _enviando = true; });
    try {
      await component.onCrear(titulo);
      setState(() { _titulo = ''; });
    } finally {
      setState(() { _enviando = false; });
    }
  }

  @override
  Iterable<Component> build(BuildContext context) sync* {
    yield form(
      classes: 'nueva-tarea-form',
      events: events(onSubmit: (e) { e.preventDefault(); _enviar(); }),
      [
        input(
          type: InputType.text,
          value: _titulo,
          events: inputEvents(onInput: (v) => setState(() => _titulo = v)),
          attributes: {'placeholder': 'Nueva tarea...'},
          [],
        ),
        button(
          type: ButtonType.submit,
          disabled: _enviando || _titulo.trim().isEmpty,
          classes: 'btn-primary',
          [text(_enviando ? 'Creando...' : 'Agregar')],
        ),
      ],
    );
  }
}
```

---

## Punto de entrada del frontend

```dart
// packages/frontend/web/main.dart
import 'package:jaspr/browser.dart';
import '../lib/app.dart';

void main() {
  runApp(const App());
}
```

```dart
// packages/frontend/bin/server.dart — SSR server
import 'package:jaspr/server.dart';
import '../lib/app.dart';

void main() {
  Jaspr.initializeApp();
  runApp(Document(
    title: 'Tareas Dart',
    head: [
      meta(charset: 'utf-8'),
      meta(name: 'viewport', content: 'width=device-width, initial-scale=1'),
      link(rel: 'stylesheet', href: '/styles.css'),
    ],
    body: const App(),
  ));
}
```

---

## Estilos CSS base

```css
/* packages/frontend/web/styles.css */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

body { font-family: system-ui, sans-serif; background: #f5f5f5; color: #1a1a1a; }

/* Login */
.login-page { display: flex; align-items: center; justify-content: center; min-height: 100vh; }
.login-card { background: white; padding: 2rem; border-radius: 12px; box-shadow: 0 4px 24px rgba(0,0,0,.08); width: 360px; }
.login-card h1 { font-size: 1.5rem; margin-bottom: .25rem; }
.subtitle { color: #6b7280; margin-bottom: 1.5rem; }

/* Tareas */
.topbar { background: white; border-bottom: 1px solid #e5e7eb; padding: .75rem 1.5rem;
          display: flex; align-items: center; justify-content: space-between; }
.contenido { max-width: 640px; margin: 2rem auto; padding: 0 1rem; }
.lista-tareas { list-style: none; display: flex; flex-direction: column; gap: .5rem; margin-top: 1.5rem; }

.tarea-item { background: white; border: 1px solid #e5e7eb; border-radius: 8px;
              padding: .75rem 1rem; display: flex; align-items: center; gap: .75rem; }
.tarea-item.completada .tarea-titulo { text-decoration: line-through; color: #9ca3af; }
.tarea-titulo { flex: 1; cursor: default; }
.tarea-acciones { display: flex; gap: .5rem; }

/* Formularios */
.field { display: flex; flex-direction: column; gap: .25rem; margin-bottom: 1rem; }
input[type=text], input[type=email], input[type=password] {
  border: 1px solid #d1d5db; border-radius: 6px; padding: .5rem .75rem; font-size: 1rem; }
input:focus { outline: 2px solid #3b82f6; outline-offset: -1px; border-color: transparent; }

/* Botones */
.btn-primary { background: #3b82f6; color: white; border: none; border-radius: 6px;
               padding: .5rem 1.25rem; font-size: 1rem; cursor: pointer; width: 100%; margin-top: .5rem; }
.btn-primary:hover { background: #2563eb; }
.btn-primary:disabled { opacity: .5; cursor: not-allowed; }
.btn-link { background: none; border: none; color: #6b7280; cursor: pointer; font-size: .9rem; }
.btn-link:hover { color: #ef4444; }
.btn-icon { background: #f3f4f6; border: none; border-radius: 4px;
            padding: .25rem .6rem; cursor: pointer; font-size: .8rem; }
.btn-danger { background: #fee2e2; color: #dc2626; }

/* Nueva tarea */
.nueva-tarea-form { display: flex; gap: .5rem; }
.nueva-tarea-form input { flex: 1; }
.nueva-tarea-form .btn-primary { width: auto; margin-top: 0; }

/* Estados */
.error { color: #dc2626; font-size: .9rem; margin: .5rem 0; }
.loading, .empty { color: #6b7280; text-align: center; padding: 2rem; }
.registro-link { text-align: center; margin-top: 1rem; font-size: .9rem; color: #6b7280; }
```

---

## Ejecutar el proyecto completo

```bash
# Terminal 1 — base de datos PostgreSQL
docker run --rm -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=tareas -p 5432:5432 postgres:16

# Terminal 2 — backend (módulo 12)
cd packages/backend
export DATABASE_URL=postgres://postgres:postgres@localhost:5432/tareas
export JWT_SECRET=dev-secret
export PORT=8181
export ALLOWED_ORIGINS=http://localhost:8080
dart run bin/server.dart

# Terminal 3 — frontend Jaspr
cd packages/frontend
dart pub global activate jaspr_cli
jaspr serve --define API_URL=http://localhost:8181
# Abre http://localhost:8080
```

---

## Flujo completo de usuario

```text
1. Usuario abre http://localhost:8080
   → App redirige a /login (no hay token)

2. Introduce email y contraseña → POST /api/auth/login
   → Backend devuelve { token, usuario }
   → Frontend guarda token en localStorage
   → Jaspr navega a /tareas

3. PaginaTareas.initState() → GET /api/tareas (con Bearer token)
   → Backend valida JWT, devuelve lista de tareas del usuario
   → Jaspr renderiza la lista

4. Crear tarea: escribe en el campo → POST /api/tareas
   → Frontend añade la nueva tarea al estado local (sin recargar)

5. Completar tarea: clic en checkbox → PUT /api/tareas/:id
   → Backend actualiza y devuelve la tarea actualizada
   → Frontend reemplaza el elemento en la lista

6. Eliminar tarea: clic en "Eliminar" → DELETE /api/tareas/:id
   → Backend soft-delete, devuelve 204
   → Frontend filtra la tarea de la lista local

7. Cerrar sesión: TokenStore.clear() → navegar a /login
```

---

## Buenas prácticas en full-stack Dart

- Mantén el paquete `compartido` sin dependencias de `dart:io` ni de `jaspr`: debe compilar en cualquier plataforma.
- En el frontend, nunca expongas el token en la URL; guárdalo solo en `localStorage` o en memoria.
- Valida los datos de entrada **en el backend** aunque también los valides en el frontend; el frontend es código que el usuario puede bypassear.
- Usa `const String.fromEnvironment('API_URL')` para configurar la URL de la API; permite cambiarla en build sin tocar código.
- Cuando una petición devuelva 401, borra el token y redirige al login; evita bucles infinitos de peticiones con token expirado.

## Errores comunes

- Olvidar pasar `ALLOWED_ORIGINS` al backend durante el desarrollo: el navegador bloqueará cada petición del frontend con un error de CORS.
- Leer el token en el servidor SSR de Jaspr (durante la generación del HTML inicial): `localStorage` no existe en el servidor; lee el token solo en el cliente.
- No reflejar en la UI local los cambios después de crear/actualizar/eliminar y depender de un refetch completo: actualiza el estado en memoria inmediatamente para que la UI se sienta instantánea.
