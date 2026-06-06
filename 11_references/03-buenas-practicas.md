# 3. Buenas prácticas generales

## 📚 Introducción

Adoptar buenas prácticas mejora la calidad, mantenibilidad y escalabilidad de tus proyectos en Dart.

## 📝 Recomendaciones clave

- Usa nombres descriptivos y consistentes para variables, funciones y clases.
- Aplica el principio DRY (Don't Repeat Yourself).
- Escribe pruebas unitarias para tu código.
- Documenta tus funciones y clases.
- Maneja errores y excepciones de forma explícita.
- Prefiere la composición sobre la herencia excesiva.
- Usa el formateador automático (`dart format`).
- Mantén tus dependencias actualizadas y revisa las licencias.

## Ejemplo de documentación y pruebas

```dart
/// Suma dos números enteros.
int sumar(int a, int b) => a + b;

void main() {
  assert(sumar(2, 3) == 5);
}
```

## 🏋️‍♂️ Ejercicio propuesto

1. Refactoriza una función para mejorar su legibilidad y agrega documentación.

## ✅ Buenas prácticas

- Haz revisiones de código en equipo.
- Automatiza pruebas y análisis estático.

## ⚠️ Errores comunes

- No documentar el código.
- Ignorar advertencias del compilador o linter.
