# 1. Introducción a SQL desde Dart

## 📚 Introducción

SQL (Structured Query Language) es el lenguaje estándar para gestionar bases de datos relacionales. Dart puede interactuar con bases de datos SQL usando paquetes externos.

## 📝 Explicación

- SQL permite crear, leer, actualizar y eliminar datos (CRUD).
- Las sentencias más comunes son: `SELECT`, `INSERT`, `UPDATE`, `DELETE`.
- Dart no incluye soporte SQL nativo, pero existen paquetes como `postgres`, `mysql1`, `sqlite3`.

## 💻 Ejemplo práctico

```sql
-- Crear una tabla
CREATE TABLE usuarios (
  id SERIAL PRIMARY KEY,
  nombre VARCHAR(50),
  edad INT
);

-- Insertar datos
INSERT INTO usuarios (nombre, edad) VALUES ('Ana', 30);

-- Consultar datos
SELECT * FROM usuarios;
```

## Ejemplo avanzado: consulta con condiciones

```sql
SELECT nombre FROM usuarios WHERE edad > 25 ORDER BY edad DESC;
```

## 🏋️‍♂️ Ejercicios propuestos

1. Escribe una sentencia SQL para actualizar la edad de un usuario.
2. Escribe una sentencia para eliminar un usuario por su nombre.

### Soluciones

```sql
-- Ejercicio 1
UPDATE usuarios SET edad = 31 WHERE nombre = 'Ana';

-- Ejercicio 2
DELETE FROM usuarios WHERE nombre = 'Ana';
```

## ✅ Buenas prácticas

- Usa sentencias preparadas para evitar inyecciones SQL.
- Normaliza los datos antes de almacenarlos.

## ⚠️ Errores comunes

- Olvidar el `WHERE` en sentencias `UPDATE` o `DELETE`.
- No validar los datos antes de insertarlos.
