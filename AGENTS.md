# AGENTS.md — 07-lifecycle-hooks

Demostración de los ciclos de vida de componentes Angular.

## Stack

- Angular 19.0.0
- TypeScript 5.6.2
- RxJS 7.8.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/app/pages/` | home, about, contact |
| `src/app/components/` | navbar, title |

## Arquitectura

- Rutas simples; `HomePage` sirve para observar los hooks al navegar y cambiar inputs.

## Convenciones

- Componentes standalone (sin NgModules), bootstrap con `bootstrapApplication` y providers en `app.config.ts`.
- Rutas en `app.routes.ts`; una pantalla nueva = página en `pages/` + entrada en rutas.
- Archivos `*.component.ts` con plantilla `.html` separada.

Más detalle en [README.md](./README.md).
