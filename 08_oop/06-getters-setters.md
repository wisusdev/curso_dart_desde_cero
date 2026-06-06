# 6. Getters y setters

## 📚 Introducción

Los getters y setters permiten controlar el acceso y la modificación de los atributos de una clase.

## 📝 Explicación

- Un getter es un método que retorna el valor de un atributo.
- Un setter es un método que asigna un valor, permitiendo validación o lógica adicional.

## 💻 Ejemplo práctico

```dart
class Rectangulo {
  double _ancho, _alto;
  Rectangulo(this._ancho, this._alto);
  double get area => _ancho * _alto;
  set ancho(double v) => _ancho = v > 0 ? v : 1;
}

void main() {
  var r = Rectangulo(2, 3);
  print(r.area);
  r.ancho = -5;
  print(r.area);
}
```

## Ejemplo avanzado: getter calculado y setter con validación

```dart
class Persona {
  String _nombre = '';
  String get nombre => _nombre.toUpperCase();
  set nombre(String n) {
    if (n.length > 2) _nombre = n;
  }
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Crea una clase con un getter que retorne el doble de un valor.
2. Implementa un setter que solo acepte valores positivos.

### Soluciones

```dart
// Ejercicio 1
class Doble {
  int _valor;
  Doble(this._valor);
  int get doble => _valor * 2;
}

// Ejercicio 2
class Positivo {
  int _n = 0;
  set n(int v) {
    if (v > 0) _n = v;
  }
  int get n => _n;
}
```

## ✅ Buenas prácticas

- Usa getters/setters para encapsular lógica de acceso.
- Valida los datos en los setters.

## ⚠️ Errores comunes

- No validar los valores en los setters.
- Hacer públicos los atributos que deberían ser privados.
