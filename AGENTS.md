# AGENTS.md — Las Chubys Frontend

> Instrucciones de proyecto para agentes de código que operan en `LasChubys-Front`.
> Lee siempre `../../vault/laschubys/00-Index/INDEX.md` y `../../vault/INFRA-GLOBAL.md` antes de este archivo.

## Proyecto

| Campo            | Valor                                                                      |
| ---------------- | -------------------------------------------------------------------------- |
| Nombre           | Las Chubys — Frontend                                                      |
| Repo             | https://github.com/alvarodevrace/laschubys-app                             |
| Stack            | Angular 21 SSR, Tailwind CSS 4, Spartan NG, Lucide Angular, Motion, Sentry |
| Package manager  | Bun 1.3.14                                                                 |
| Rama default     | `main`                                                                     |
| Rama integración | `develop`                                                                  |

## Agentes que operan aquí

| Agente | Rol en este proyecto                                                               |
| ------ | ---------------------------------------------------------------------------------- |
| KIMICO | Orquestador. Abre PRs y coordina QA; nunca aprueba ni mergea.                      |
| worker | Dueño del código Angular. Implementa features, corrige bugs, optimiza performance. |
| qa     | QA: Playwright, Lighthouse, typecheck, build. Nunca modifica código productivo.    |

## Stack y convenciones técnicas

- Angular 21 con SSR (`@angular/ssr`).
- Componentes standalone por defecto. No usar NgModules.
- Signals para estado; `input()` / `output()` functions; `inject()` para DI.
- Zoneless: `provideZonelessChangeDetection()`; no usar `zone.js`.
- Control flow nativo: `@if`, `@for`, `@switch`.
- OnPush obligatorio en componentes.
- Evitar lifecycle hooks (`ngOnInit`, `ngOnChanges`, `ngOnDestroy`); preferir `effect()` + `DestroyRef`. Existen componentes legacy que aún los usan y deben migrarse progresivamente.
- Spartan NG para componentes de UI base.
- Tailwind CSS 4 para estilos.
- Estructura actual:
  ```
  src/app/
    core/           # auth, config, content, models, services globales
    features/       # una carpeta por feature: admin, auth, blog, cart, checkout, home, linktree, media-kit, placeholder, shop, static
    shared/         # animations, components, services, shell, ui
  ```
- Scope Rule: código usado por 2+ features vive en `shared/`; lo demás queda en su feature.

## Scripts obligatorios antes de entregar

```bash
bun run typecheck
bun run test:ci
bun run build
```

## Flujo Git (LEY DE RAMAS)

```
rama feature (feature/LCH-N-nombre) → commits locales → build OK
→ push feature/LCH-N-nombre
→ PR feature → develop
→ QA pass (`qa`) + CI verde
→ Álvaro aprueba → merge a develop
→ PR develop → main
→ Álvaro aprueba → merge → deploy Dokploy
```

- Nunca push directo a `main` ni `develop`.
- Nunca merge a `develop` sin QA del agente `qa`.
- Nombres de rama: `feature/LCH-N-nombre-corto`.
- KIMICO nunca aprueba su propio PR; solo Álvaro aprueba.
- Commits en español, descriptivos, preferiblemente conventional commits.

## Reglas de frontera

- `worker` no mergea PRs; Álvaro (o quien él delegue) es el único approver.
- `qa` solo reporta; los bugs los corrige `worker`.
- No instalar dependencias sin justificar y sin actualizar `bun.lock`.

## Ritual de cierre

1. Crear dump en `../../vault/laschubys/temp/YYYY-MM-DD-<AGENTE>.md`.
2. Migrar memorias relevantes de Engram a `../../vault/laschubys/10-Log/LOG.md` o `../../vault/laschubys/20-Tech/decisions/`.

## Memoria del proyecto

- Decisiones técnicas: `../../vault/laschubys/20-Tech/decisions/`.
- Especificaciones de producto: `../../vault/laschubys/30-Product/specs/`.
- Log diario: `../../vault/laschubys/10-Log/LOG.md`.

## Estándares (revisión pre-commit GGA)

REJECT if:

- Secrets, credenciales o tokens hardcodeados (solo refs `bitwarden:global/*` o variables de entorno)
- NgModule nuevo (todo componente standalone)
- `zone.js` o eliminación de `provideZonelessChangeDetection()`
- Control flow legacy (`*ngIf`, `*ngFor`) en componentes nuevos
- Lifecycle hooks nuevos (`ngOnInit`, `ngOnChanges`, `ngOnDestroy`) sin justificación explícita
- Código usado por 2+ features fuera de `shared/` (Scope Rule)
- `any` sin justificación

REQUIRE:

- `input()` / `output()` para inputs y outputs; `inject()` para DI
- Signals para estado; OnPush en componentes
- Tailwind CSS 4 para estilos; Spartan NG para componentes UI base
- Pasar `bun run typecheck`, `bun run test:ci` y `bun run build` antes de entregar
- Commits en español, conventional commits

PREFER:

- `@if` / `@for` / `@switch` sobre directivas estructurales
- `effect()` + `DestroyRef` sobre lifecycle hooks
