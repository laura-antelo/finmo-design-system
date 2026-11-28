# Arquitectura — Finmo Design System

## 1. Introducción

FinmoDesignSystem es una librería de componentes visuales desarrollada con SwiftUI.

Su objetivo es centralizar las decisiones de diseño de Finmo y proporcionar elementos reutilizables que permitan construir interfaces consistentes, accesibles y mantenibles.

## 2. Principios

- **Consistencia:** mantener una identidad visual común.
- **Reutilización:** evitar duplicar estilos y componentes.
- **Independencia:** no depender de la aplicación principal.
- **Composición:** construir componentes complejos a partir de elementos más sencillos.
- **Accesibilidad:** considerar las necesidades de distintos usuarios.
- **Encapsulación:** exponer únicamente los elementos necesarios para consumir la librería.
- **Desarrollo incremental:** incorporar componentes conforme sean necesarios.

## 3. Stack tecnológico

| Área | Tecnología |
|---|---|
| Lenguaje | Swift |
| Interfaz | SwiftUI |
| Distribución | Swift Package Manager |
| Diseño | Figma |
| Pruebas | XCTest |
| Calidad | SwiftLint |
| Integración continua | GitHub Actions |

## 4. Estructura del paquete

La estructura inicial prevista será:

```text
finmo-design-system/
├── Package.swift
├── Sources/
│   └── FinmoDesignSystem/
│       ├── Foundations/
│       │   ├── Colors/
│       │   ├── Typography/
│       │   ├── Spacing/
│       │   └── Shapes/
│       ├── Components/
│       ├── Resources/
│       └── Utilities/
├── Tests/
│   └── FinmoDesignSystemTests/
└── docs/
```

La estructura evolucionará conforme se incorporen nuevas necesidades.

## 5. Foundations

Las Foundations representan los elementos fundamentales del sistema de diseño.

### 5.1. Colors

Centralizará la definición de colores.

Se distinguirá entre:

- Tokens primitivos: valores base de la paleta.
- Tokens semánticos: colores asociados a una finalidad dentro de la interfaz.

Los componentes deberán utilizar preferentemente tokens semánticos.

### 5.2. Typography

Centralizará:

- Familias tipográficas.
- Tamaños de texto.
- Pesos.
- Estilos tipográficos.
- Adaptación a Dynamic Type cuando corresponda.

Se utilizarán las familias tipográficas definidas en la identidad visual de Finmo.

### 5.3. Spacing

Definirá los valores reutilizables de:

- Espaciados.
- Márgenes.
- Paddings.
- Separaciones.
- Dimensiones comunes.

Se evitará utilizar valores arbitrarios cuando exista un token adecuado.

### 5.4. Shapes

Centralizará:

- Radios de esquina.
- Formas.
- Bordes.
- Sombras y estilos visuales asociados.

## 6. Components

Contendrá componentes SwiftUI reutilizables construidos a partir de las Foundations.

Podrá incluir:

- Botones.
- Campos de texto.
- Cards.
- Badges.
- Selectores.
- Barras de progreso.
- Estados vacíos.
- Otros elementos reutilizables.

Cada componente deberá definir una API clara, configurable y coherente con el resto de la librería.

Los componentes se desarrollarán conforme surjan necesidades reales en la aplicación.

## 7. Resources

Contendrá los recursos compartidos del sistema de diseño:

- Fuentes.
- Catálogos de colores.
- Iconos.
- Imágenes y otros recursos visuales.

Los recursos se gestionarán mediante los mecanismos proporcionados por Swift Package Manager.

Se utilizará el bundle del paquete para acceder a sus recursos.

## 8. Utilities

Contendrá utilidades internas necesarias para el funcionamiento de la librería.

No se incorporarán utilidades ajenas a las responsabilidades del sistema de diseño.

## 9. API pública

Los elementos destinados a ser utilizados desde la aplicación deberán disponer de los modificadores de acceso correspondientes.

Se utilizarán:

- `public` para la API expuesta.
- `internal` para elementos internos del módulo.
- `private` para detalles de implementación.

Se evitará exponer innecesariamente los detalles internos de los componentes.

## 10. Dependencias

FinmoDesignSystem no dependerá de `finmo-ios`.

No contendrá:

- Modelos de dominio financiero.
- Lógica de negocio.
- ViewModels de la aplicación.
- Repositorios de datos.
- Persistencia.
- Servicios de autenticación o sincronización.

Los componentes recibirán los datos y acciones necesarios mediante sus parámetros.

## 11. Relación con Figma

Figma será la referencia visual para la implementación del sistema de diseño.

Las Foundations deberán mantener la coherencia con los tokens y estilos definidos en el diseño.

Los componentes deberán respetar sus variantes, estados y comportamientos previstos.

Las decisiones que requieran adaptaciones específicas de iOS se documentarán cuando corresponda.

## 12. Accesibilidad

Durante el desarrollo se tendrán en cuenta:

- Dynamic Type.
- VoiceOver.
- Contraste de colores.
- Tamaños adecuados de interacción.
- Estados visuales comprensibles.

Los componentes no deberán depender exclusivamente del color para transmitir información relevante.

## 13. Pruebas y previsualizaciones

Se utilizarán pruebas automatizadas para verificar comportamientos y utilidades cuando sea posible.

Los componentes podrán disponer de previsualizaciones SwiftUI que permitan comprobar:

- Variantes.
- Estados.
- Diferentes tamaños de contenido.
- Adaptación visual.
- Comportamiento ante distintas configuraciones.

Las previsualizaciones complementarán las pruebas automatizadas, pero no las sustituirán.

## 14. Evolución

La arquitectura se revisará conforme aumente el número de componentes.

Se priorizará la simplicidad y se evitará introducir dependencias o abstracciones innecesarias.

Los cambios incompatibles en la API pública deberán reflejarse en la estrategia de versionado del paquete.