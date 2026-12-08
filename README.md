# 07-lifecycle-hooks

Demostración de los ciclos de vida de componentes Angular.

## Stack

- Angular 19.0.0
- TypeScript 5.6.2
- RxJS 7.8.0

## Arquitectura

- Rutas simples; `HomePage` sirve para observar los hooks al navegar y cambiar inputs.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/app/pages/` | home, about, contact |
| `src/app/components/` | navbar, title |

## Puesta en marcha

```bash
pnpm install
pnpm start
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test` |
