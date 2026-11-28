# Roadmap — Finmo Design System

## 1. Introducción

Este documento recoge la evolución prevista del sistema de diseño de Finmo.

El desarrollo será incremental y estará coordinado con las necesidades de la aplicación principal.

## 2. Estrategia de versionado

FinmoDesignSystem seguirá una estrategia de versionado semántico:

**MAJOR.MINOR.PATCH**

- MAJOR: cambios incompatibles en la API pública.
- MINOR: incorporación de funcionalidades compatibles.
- PATCH: correcciones compatibles.

Durante la fase inicial se utilizarán versiones 0.x, correspondientes a un paquete cuya API todavía puede evolucionar.

El versionado será independiente del utilizado por la aplicación Finmo.

## 3. Versiones previstas

### v0.1.0 — Foundations

Objetivo: establecer la base técnica y visual del sistema de diseño.

Alcance:

- Configuración del Swift Package.
- Estructura inicial de la librería.
- Tokens de colores.
- Tokens semánticos.
- Tipografías y estilos de texto.
- Espaciados y dimensiones.
- Formas y radios.
- Configuración de recursos.
- Integración continua.

Criterios de finalización:

- El paquete compila correctamente.
- Las Foundations están alineadas con Figma.
- Los elementos públicos pueden consumirse desde otro módulo.
- Las pruebas iniciales se ejecutan correctamente.
- El paquete dispone de una primera versión publicada.

### v0.2.0 — Componentes básicos

Objetivo: proporcionar los componentes reutilizables necesarios para comenzar el desarrollo de las pantallas de Finmo.

Los componentes podrán incluir:

- Botones.
- Campos de texto.
- Cards.
- Selectores.
- Estados vacíos.

El alcance definitivo dependerá de las necesidades de las primeras pantallas.

Criterios de finalización:

- Los componentes utilizan las Foundations.
- Sus variantes y estados están definidos.
- Los componentes pueden consumirse desde Finmo.
- Se dispone de previsualizaciones y pruebas cuando corresponda.

### v0.3.0+ — Evolución incremental

Objetivo: ampliar el sistema de diseño conforme evolucione la aplicación.

Podrá incluir:

- Componentes de visualización financiera.
- Barras de progreso.
- Componentes de navegación reutilizables.
- Mejoras de accesibilidad.
- Nuevas variantes y estados.
- Mejoras de personalización visual.

Las funcionalidades se distribuirán entre versiones según las necesidades del producto.

### v1.0.0 — API estable

Objetivo: disponer de una librería con una API pública suficientemente consolidada.

Su publicación dependerá de la estabilidad de los componentes, la documentación, las pruebas y la integración con la aplicación.

## 4. Desarrollo y publicación

Los cambios se desarrollarán mediante ramas temporales y Pull Requests hacia develop.

Las versiones estables se integrarán en main y se identificarán mediante etiquetas Git.

La aplicación actualizará su dependencia cuando necesite incorporar una nueva versión del paquete.

## 5. Seguimiento

Las Issues se gestionarán desde el GitHub Project compartido con Finmo.

Cada tarea se registrará en el repositorio responsable de su implementación.

El Design System dispondrá de sus propios Milestones, independientes de los de la aplicación.

Cuando exista una dependencia entre tareas de ambos repositorios, se establecerán referencias entre las Issues correspondientes.

## 6. Evolución del roadmap

Las versiones y sus funcionalidades podrán ajustarse conforme avance el desarrollo.

No se implementarán componentes únicamente para completar una planificación si todavía no existe una necesidad real en la aplicación.