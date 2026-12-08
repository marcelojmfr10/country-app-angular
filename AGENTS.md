# AGENTS.md — 04-country-app

Búsqueda de países por capital, nombre o región (REST Countries).

## Stack

- Angular 19.0.0
- TypeScript 5.6.2
- Tailwind CSS 4.1.8
- daisyUI 5.0.43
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
| `src/app/country/pages/` | by-capital, by-country, by-region, country/:code |
| `src/app/country/components/` | list, search-input, top-menu |
| `src/app/country/services/` | `country.service.ts` |
| `src/app/country/mappers/` | REST Countries → `Country` |
| `src/app/country/layouts/` | CountryLayout |
| `src/app/shared/` | Home, footer, not-found |

## Arquitectura

- `country.routes.ts` se carga lazy desde `app.routes.ts` (`loadChildren`) bajo `/country`.
- Flujo: página → `CountryService` → API restcountries.com → mapper → lista.

## Convenciones

- Componentes standalone (sin NgModules), bootstrap con `bootstrapApplication` y providers en `app.config.ts`.
- Rutas en `app.routes.ts`; una pantalla nueva = página en `pages/` + entrada en rutas.
- Archivos `*.component.ts` con plantilla `.html` separada.
- Tailwind 4 + daisyUI.

Más detalle en [README.md](./README.md).
