# Módulo 13: Dart en la Web con Jaspr

## Introducción

Este módulo es la continuación natural del módulo 12 (Dart en el backend): construirás la otra mitad del stack full-stack Dart. Con el mismo lenguaje en el servidor y en el navegador, los modelos que el backend serializa son los que el frontend deserializa, sin duplicar interfaces ni arriesgarse a desincronizar tipos.

**Jaspr** es el framework web nativo de Dart: genera HTML real (no un canvas), aplica CSS nativo del navegador y comparte código a través de un pub workspace con la API Shelf que ya construiste.

## Objetivos de Aprendizaje

- Entender cómo Jaspr genera HTML real con SSR, hidratación y generación estática
- Construir componentes con estado: `StatelessComponent`, `StatefulComponent`, `BuildContext`
- Implementar routing declarativo con `jaspr_router`
- Manejar datos asíncronos, formularios y estilos CSS en Jaspr
- Compartir modelos Dart entre el backend Shelf y el frontend Jaspr mediante un pub workspace
- Construir una app full-stack completa: autenticación JWT + CRUD de tareas

## Contenido del Módulo

1. [Jaspr: fundamentos del framework web Dart](./01-jaspr-fundamentos.md)
2. [Proyecto full-stack: Jaspr + Shelf](./02-proyecto-fullstack-dart.md)

## Paquetes clave

| Paquete | Uso |
| --- | --- |
| `jaspr: ^0.18.0` | Framework web con SSR e hidratación |
| `jaspr_router: ^0.5.0` | Routing declarativo |
| `jaspr_tailwind: ^0.3.0` | Integración con Tailwind CSS |
| `http: ^1.2.0` | Cliente HTTP para consumir la API |
| `dart:js_interop` | Acceder a `localStorage` y APIs del navegador |

---

**Módulo anterior:** [Dart en el Backend](../12_dart_backend/README.md)
