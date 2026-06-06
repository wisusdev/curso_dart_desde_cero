# 2. Modificadores de acceso

## 📚 Introducción

Dart no tiene modificadores de acceso tradicionales (`public`, `private`, `protected`), pero usa el guion bajo `_` para indicar miembros privados a la librería.

## 📝 Explicación

- Un miembro que comienza con `_` solo es accesible dentro de la misma librería.
- No existe el concepto de `protected`.

## 💻 Ejemplo práctico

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

## 🏋️‍♂️ Ejercicios propuestos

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

## ✅ Buenas prácticas

- Usa el guion bajo para proteger datos sensibles.
- Expón solo lo necesario mediante getters/setters.

## ⚠️ Errores comunes

- Acceder a miembros privados desde fuera de la librería.
- No documentar el acceso restringido.
