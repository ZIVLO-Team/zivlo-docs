# Zivlo Documentation

Documentación oficial de Zivlo — Punto de Venta Offline-First para el comercio latinoamericano.

---

## 📚 Contenido

### Documentación del Producto

| Archivo | Descripción |
|---------|-------------|
| [`docs/PRD.md`](docs/PRD.md) | Requisitos del Producto (Product Requirements Document) |
| [`docs/Brand.md`](docs/Brand.md) | Identidad de Marca y posicionamiento |
| [`docs/Context.md`](docs/Context.md) | Contexto del proyecto y arquitectura |
| [`docs/Design.md`](docs/Design.md) | Especificaciones de diseño por pantalla |
| [`docs/Styles.md`](docs/Styles.md) | Sistema de diseño visual (colores, tipografía) |
| [`docs/AppFlow.md`](docs/AppFlow.md) | Flujos de usuario y navegación |
| [`docs/Stack.md`](docs/Stack.md) | Stack tecnológico y dependencias |
| [`docs/RELEASES.md`](docs/RELEASES.md) | Proceso de releases y versionado |

### Planes de Implementación

| Archivo | Descripción |
|---------|-------------|
| [`docs/plans/2024-03-24-mvp-core-features-plan.md`](docs/plans/) | Plan MVP - Features core |
| [`docs/plans/2024-03-25-cicd-profesional-plan.md`](docs/plans/) | Plan CI/CD profesional |
| [`docs/plans/2026-03-25-zivlo-backend-server-design.md`](docs/plans/) | Diseño del backend server |
| [`docs/plans/2026-03-25-zivlo-license-system-design.md`](docs/plans/) | Sistema de licencias |

### Guías de Contribución

- [`CONTRIBUTING.md`](CONTRIBUTING.md) — Cómo contribuir al proyecto
- [`CHANGELOG.md`](CHANGELOG.md) — Historial de cambios
- [`ORGANIZATION.md`](ORGANIZATION.md) — Estructura de la organización

---

## 🏗️ Arquitectura del Proyecto

Zivlo usa **Clean/Hexagonal Architecture** para mantener el código limpio, testeable y escalable.

```
┌─────────────────────────────────────────┐
│     Presentation Layer (Flutter)        │
│         BLoCs · Widgets · UI            │
├─────────────────────────────────────────┤
│      Application Layer                  │
│    Use Cases · Either<Failure, T>       │
├─────────────────────────────────────────┤
│         Domain Layer                    │
│  Entities · Value Objects · Ports       │
├─────────────────────────────────────────┤
│     Infrastructure Layer                │
│   Adapters · Hive · Hardware · API      │
└─────────────────────────────────────────┘
```

---

## 🎨 Identidad de Marca

### Logo

<div align="center">

<svg width="200" height="72" viewBox="0 0 260 72" fill="none" xmlns="http://www.w3.org/2000/svg">
  <path d="M38 2 L14 36 H24 L6 70 H9 L13 63 L17 70 L21 63 L25 70 L29 63 L33 70 L37 63 L41 70 H44 L28 36 H38 Z" fill="#E94560"/>
  <text x="58" y="52" font-family="Syne, sans-serif" font-weight="800" font-size="48" fill="#ffffff">zivlo</text>
</svg>

</div>

### Colores de Marca

| Color | Hex | Uso |
|-------|-----|-----|
| Accent | `#E94560` | CTAs, logo, acciones principales |
| Primary | `#1A1A2E` | Fondos, app icon |
| Surface | `#0F3460` | Cards, sheets |
| Success | `#00D97E` | Confirmaciones, stock |
| Warning | `#FFB830` | Alertas, cambios |

---

## 📦 Repositorios Relacionados

| Repositorio | Descripción |
|-------------|-------------|
| [zivlo-app](https://github.com/ZIVLO-Team/zivlo-app) | App móvil Flutter — POS offline-first |
| [zivlo-backend](https://github.com/ZIVLO-Team/zivlo-backend) | API FastAPI + PostgreSQL |
| [zivlo-license-generator](https://github.com/ZIVLO-Team/zivlo-license-generator) | Generador de licencias JWT |

---

## 📞 Contacto

- **Website:** [zivlo.app](https://zivlo.app) (próximamente)
- **Email:** contact@zivlo.app
- **Issues:** [GitHub Issues](https://github.com/ZIVLO-Team/zivlo-app/issues)

---

<div align="center">

**Hecho con ❤️ para el comercio real en Latinoamérica**

[ZIVLO-Team](https://github.com/ZIVLO-Team) © 2024

</div>
