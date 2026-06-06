# 3. Escapado de datos para prevenir inyecciones

## 📚 Introducción

El escapado de datos es fundamental para prevenir ataques de inyección, como SQL Injection o XSS.

## 📝 Explicación

- Escapa caracteres especiales antes de insertar datos en consultas o HTML.
- Usa funciones de las librerías estándar o paquetes externos.

## 💻 Ejemplo práctico

```dart
String escaparHtml(String texto) {
  return texto.replaceAll('<', '&lt;').replaceAll('>', '&gt;');
}

void main() {
  String entrada = '<script>alert(1)</script>';
  print(escaparHtml(entrada));
}
```

## Ejemplo avanzado: escapado para SQL

```dart
String escaparSql(String valor) {
  return valor.replaceAll("'", "''");
}

void main() {
  String nombre = "O'Hara";
  print(escaparSql(nombre)); // O''Hara
}
```

## 🏋️‍♂️ Ejercicios propuestos

1. Escapa las comillas dobles en una cadena.
2. Escapa los caracteres `&` y `"` en un texto HTML.

### Soluciones

```dart
// Ejercicio 1
String texto = 'Ella dijo: "Hola"';
print(texto.replaceAll('"', '\\"'));

// Ejercicio 2
String html = 'A & B "C"';
print(html.replaceAll('&', '&amp;').replaceAll('"', '&quot;'));
```

## ✅ Buenas prácticas

- Usa funciones de escapado específicas para cada contexto.
- Prefiere librerías probadas para tareas críticas.

## ⚠️ Errores comunes

- No escapar todos los caracteres peligrosos.
- Reutilizar funciones de escapado en contextos distintos.
