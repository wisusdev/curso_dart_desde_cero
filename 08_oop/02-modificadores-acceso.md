# 2. Modificadores de acceso

## Introducción

Dart no tiene modificadores de acceso tradicionales (`public`, `private`, `protected`), pero usa el guion bajo `_` para indicar miembros privados a la librería.

## Explicación

- Un miembro que comienza con `_` solo es accesible dentro de la misma librería.
- No existe el concepto de `protected`.

## Ejemplo práctico

```dart
class Cuenta {
  double _saldo = 0;
  void depositar(double monto) => _saldo += monto;
  double get saldo => _saldo;
}

void main() {
  var c = Cuenta();
  c.depositar(100);
  print(c.saldo);
}
```

## Ejemplo avanzado: encapsulamiento y acceso controlado

```dart
class Usuario {
  String _password;
  Usuario(this._password);
  bool verificar(String pass) => pass == _password;
}
```

## ‍ Ejercicios propuestos

1. Crea una clase con un atributo privado y un getter público.
2. Implementa un método que solo permita modificar un atributo si se cumple una condición.

### Soluciones

```dart
// Ejercicio 1
class Secreto {
  String _valor = 'clave';
  String get valor => _valor;
}

// Ejercicio 2
class Caja {
  int _contenido = 0;
  void setContenido(int v, String clave) {
    if (clave == '1234') _contenido = v;
  }
  int get contenido => _contenido;
}
```

## Modificadores de clase (Dart 3.0+)

Dart 3 introduce modificadores de clase que controlan cómo una clase puede ser extendida, implementada o instanciada desde fuera de su librería.

| Modificador   | Descripción                                                               |
|---------------|---------------------------------------------------------------------------|
| `base`        | Solo puede extenderse, no implementarse directamente fuera de la librería |
| `final`       | No puede extenderse ni implementarse fuera de la librería                 |
| `interface`   | Solo puede implementarse, no extenderse fuera de la librería              |
| `sealed`      | No puede extenderse ni implementarse; habilita exhaustividad en `switch`  |
| `mixin class` | Puede usarse como mixin o como clase base                                 |

```dart
// base: se puede extender pero no implementar externamente
base class Forma {
  double area() => 0;
}

// final: no se puede extender ni implementar externamente
final class Inmutable {
  final int valor;
  const Inmutable(this.valor);
}

// interface: solo se puede implementar, no extender
interface class Servicio {
  void procesar();
}

// sealed: para union types / ADTs exhaustivos
sealed class Resultado {}
class Exito extends Resultado { final String datos; Exito(this.datos); }
class Error extends Resultado { final String mensaje; Error(this.mensaje); }

void manejar(Resultado r) {
  switch (r) {
    case Exito(:var datos):
      print('Datos: $datos');
    case Error(:var mensaje):
      print('Error: $mensaje');
    // No hace falta default: el compilador sabe que son todos los casos
  }
}
```

## Buenas prácticas

- Usa el guion bajo para proteger datos sensibles.
- Expón solo lo necesario mediante getters/setters.
- Usa `final` o `sealed` en clases que no deben ser extendidas externamente.
- Prefiere `interface` sobre clases abstractas cuando solo defines contratos.

## Errores comunes

- Acceder a miembros privados desde fuera de la librería.
- No documentar el acceso restringido.
- Olvidar que `sealed` requiere que todas las subclases estén en la misma librería.
