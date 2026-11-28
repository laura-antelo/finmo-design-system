# Configuración del proyecto — Finmo Design System

## 1. Introducción

Este documento describe la configuración del entorno de desarrollo y del repositorio FinmoDesignSystem.

El proyecto se desarrollará como un Swift Package independiente, consumido por la aplicación Finmo mediante Swift Package Manager.

## 2. Requisitos

- macOS.
- Xcode.
- Swift.
- Git.
- SwiftLint.

Las versiones mínimas de Swift, Xcode e iOS se establecerán durante la configuración inicial del paquete y deberán ser compatibles con la aplicación principal.

## 3. Organización local

Se recomienda mantener ambos repositorios dentro de un directorio común:

```text
FinmoDevelopment/
├── finmo-ios/
└── finmo-design-system/
```

Cada directorio corresponderá a un repositorio Git independiente.

Opcionalmente se podrá utilizar un Workspace local de Xcode para facilitar el desarrollo conjunto.

## 4. Configuración del Swift Package

El paquete deberá disponer de:

- Archivo `Package.swift`.
- Producto de librería FinmoDesignSystem.
- Target principal FinmoDesignSystem.
- Target FinmoDesignSystemTests.
- Plataforma mínima compatible con la aplicación.
- Configuración de recursos cuando corresponda.

El paquete no requerirá un proyecto `.xcodeproj` independiente para su funcionamiento.

## 5. GitFlow

El repositorio seguirá las convenciones de desarrollo establecidas para Finmo.

- `main`: versiones estables.
- `develop`: integración de cambios.
- `feature/*`: nuevas funcionalidades.
- `fix/*`: correcciones.
- `docs/*`: documentación.
- `refactor/*`: mejoras internas.
- `chore/*`: mantenimiento y configuración.

Consultar [CONTRIBUTING.md](../CONTRIBUTING.md) para las convenciones completas.

## 6. Integración con Finmo

La aplicación consumirá el paquete mediante Swift Package Manager utilizando la URL del repositorio:

```text
https://github.com/laura-antelo/finmo-design-system.git
```

Se utilizarán versiones publicadas del paquete para garantizar una integración estable.

Durante el desarrollo conjunto se podrá utilizar temporalmente una copia local del paquete.

Las configuraciones dependientes de rutas locales específicas no deberán incorporarse al repositorio de la aplicación.

## 7. Integración continua

El workflow heredado de la plantilla deberá adaptarse a la estructura de un Swift Package.

La integración continua deberá verificar:

- Calidad del código mediante SwiftLint.
- Resolución de dependencias.
- Compilación del paquete.
- Ejecución de pruebas automatizadas.

Cuando se utilicen APIs específicas de iOS, la compilación y las pruebas se realizarán mediante Xcode sobre un destino compatible.

La configuración definitiva del workflow se establecerá después de crear el paquete.

Los jobs omitidos no se considerarán validaciones satisfactorias.

## 8. Rulesets

Se configurarán reglas de protección para las ramas `main` y `develop`.

Las reglas incluirán:

- Restricción de eliminación de ramas.
- Bloqueo de force pushes.
- Integración mediante Pull Requests.
- Resolución de conversaciones antes del merge.

Los status checks obligatorios se establecerán una vez validado el funcionamiento de la integración continua.

## 9. GitHub Project

El repositorio compartirá el GitHub Project Finmo — iOS Development con `finmo-ios`.

Las Issues relacionadas con Foundations, componentes reutilizables y recursos visuales se crearán en este repositorio.

Se mantendrán los estados, prioridades y convenciones del Project compartido.

## 10. Versionado

El paquete seguirá una estrategia de versionado semántico independiente de la aplicación.

Las versiones se publicarán mediante etiquetas Git y, cuando corresponda, GitHub Releases.

## 11. Checklist de configuración

- [ ] Rama develop creada.
- [ ] Rulesets configurados.
- [ ] Labels revisadas.
- [ ] GitHub Project vinculado.
- [ ] Documentación inicial incorporada.
- [ ] Swift Package creado.
- [ ] Target de librería configurado.
- [ ] Target de pruebas configurado.
- [ ] Workflow de integración continua adaptado.
- [ ] SwiftLint validado.
- [ ] Compilación verificada.
- [ ] Pruebas ejecutadas.
- [ ] Primera versión publicada.
- [ ] Integración con la aplicación verificada.