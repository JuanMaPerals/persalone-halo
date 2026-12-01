# Estado verificable de gates

**Actualizado:** 2026-12-01

> El estado se basa en gates de aceptación, no en volumen de código. `PREPARED` no equivale a `MEASURED`.

## Gates

La tabla de gates vigente, con lo que está presente y lo que no se declara en cada uno, está en [la sección «Verified state» del README](../README.md#verified-state). Esta página no mantiene una copia aparte para que no se contradigan.

## CI

El workflow `verify` se ejecuta en cada pull request y en cada push a `main`, y es el check obligatorio de `main`.

## Ajustes de GitHub

Comprobado el 2026-12-01: `main` está protegida por rulesets (pull request obligatorio, check `verify` obligatorio, sin force push ni borrado de la rama) y el reporte privado de vulnerabilidades está activo. No se exige todavía ninguna aprobación de revisión antes del merge.
