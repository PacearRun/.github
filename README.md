# PacearRun GitHub Workflow

Este repositorio contiene archivos globales de la organización `PacearRun`, incluyendo templates de issues y documentación operativa para trabajar con GitHub Projects.

## Objetivo

Centralizar el flujo de producto, desarrollo, QA y deploy en un Project compartido.

El Project funciona como fuente de verdad para saber:

- qué está pendiente;
- qué está en desarrollo;
- qué está bloqueado o rechazado;
- qué está listo para QA;
- qué ya fue validado y deployado.

## Repositorios

- `PacearRun/pacear-run`: issues padre de producto.
- `PacearRun/backend`: sub-issues técnicas del backend.
- `PacearRun/frontend-app`: sub-issues técnicas del frontend público.
- `PacearRun/backoffice-web`: sub-issues técnicas del backoffice.
- `PacearRun/.github`: templates globales y documentación del flujo.

## Tipos De Issues

### Issue Padre

Una issue padre describe una necesidad de producto.

Puede representar:

- una feature;
- una mejora;
- un bug funcional;
- una tarea de producto.

La issue padre debe estar escrita en lenguaje de producto: historia de usuario, criterios de aceptación, reglas funcionales y notas relevantes.

No es necesario que el PO indique qué repositorios se deben modificar.

### Sub-Issue Técnica

Una sub-issue describe trabajo técnico concreto dentro de un repositorio específico.

Debe crearse en el repo donde vive el cambio:

- backend en `PacearRun/backend`;
- frontend público en `PacearRun/frontend-app`;
- backoffice/admin en `PacearRun/backoffice-web`.

Cada sub-issue debe vincularse con su issue padre. Cuando corresponda, debe utilizarse el template global de sub-issues.

### Bug

Un bug se crea cuando se detecta un defecto que requiere seguimiento propio.

Si el problema aparece durante QA de una feature y es parte del alcance original, puede volver a trabajarse sobre la sub-issue existente. Si es un defecto nuevo o una regresión, debe crearse una issue de bug linkeada a la issue padre.

## Estados Del Project

### No empezado

La card fue creada, pero todavía no fue tomada.

### En progreso

La card está siendo implementada activamente o tiene un pull request vinculado.

### Bloqueado/Rechazado

La card no puede avanzar o fue rechazada.

Ejemplos:

- falta una decisión;
- falta información;
- un review pidió cambios;
- QA detectó que no cumple;
- una issue cerrada fue reabierta.

### QA

El desarrollo está mergeado en `develop` y listo para validación del PO.

`QA` no significa terminado. Significa que la funcionalidad debe probarse.

### Done

La funcionalidad fue validada y deployada.

Cuando una card pasa a `Done`, la issue se cierra automáticamente.

## Flujo De Trabajo

1. Crear una issue padre en `PacearRun/pacear-run`.
2. Agregar la issue padre al Project.
3. Analizar el alcance técnico.
4. Crear sub-issues técnicas en los repositorios correspondientes.
5. Vincular cada sub-issue con la issue padre.
6. Implementar cada sub-issue en una rama propia.
7. Abrir un pull request por sub-issue.
8. Vincular el pull request con su sub-issue.
9. Mergear el pull request cuando esté aprobado.
10. Validar la funcionalidad en `QA`.
11. Mover a `Done` cuando esté validada y deployada.

## Convención De Pull Requests

Cada pull request técnico debe referenciar la issue padre y cerrar la sub-issue correspondiente.

Ejemplo:

```md
Refs PacearRun/pacear-run#123
Closes PacearRun/backend#456
```

Reglas:

- no cerrar la issue padre desde un pull request técnico;
- cerrar la sub-issue del repo correspondiente;
- mantener un PR por sub-issue cuando sea posible;
- explicar cómo se validó el cambio.

## Automatizaciones Del Project

El Project usa workflows automáticos para mover cards.

- Issue agregada al Project: `No empezado`.
- Pull request vinculado a issue: `En progreso`.
- Pull request con cambios pedidos: `Bloqueado/Rechazado`.
- Pull request mergeado: `QA`.
- Issue reabierta: `Bloqueado/Rechazado`.
- Status cambiado a `Done`: cierra la issue.
- Issue cerrada: `Done`.
- Sub-issues de una issue padre: se agregan automáticamente al Project.

## Reglas De QA

Una card entra a `QA` cuando el pull request fue mergeado o cuando el cambio está disponible para prueba.

Si QA aprueba:

- mover la card a `Done`.

Si QA rechaza:

- mover la card a `Bloqueado/Rechazado`;
- comentar el motivo del rechazo;
- si es un ajuste dentro del alcance original, continuar sobre la misma sub-issue;
- si es un defecto nuevo o regresión, crear una issue de bug linkeada.

## Vistas Del Project

### Dashboard

Vista principal compartida del equipo. Muestra el estado general del trabajo activo.

### Current Sprint

Vista del sprint actual, agrupada por estado.

### Prioritized Backlog

Vista para ordenar y refinar trabajo pendiente por prioridad y tamaño.

### QA

Vista para que el PO valide funcionalidades listas para probar.

### Blocked / Rejected

Vista para detectar rápidamente cards que necesitan atención.

### My Items

Vista personal de cada participante, filtrada por asignación.

## Template Global De Sub-Issues

El template global de sub-issues vive en:

```txt
.github/ISSUE_TEMPLATE/subissues.yml
```

Incluye:

- issue padre;
- objetivo técnico;
- alcance;
- fuera de alcance;
- tests a implementar;
- notas.

Este template aplica a los repositorios de la organización que no tengan templates locales propios.

## Uso Con Codex

Codex puede colaborar con este flujo leyendo issues, proponiendo subtareas, implementando cambios y preparando pull requests.

Flujo sugerido:

1. Codex lee una issue padre.
2. Codex propone sub-issues técnicas por repo.
3. Una persona valida el plan.
4. Codex implementa una sub-issue.
5. Codex ejecuta validaciones.
6. Codex prepara el pull request.
7. El equipo revisa, mergea y pasa a QA.

Codex no debe crear subtareas, commitear, pushear ni abrir pull requests sin confirmación explícita cuando el alcance sea ambiguo.
