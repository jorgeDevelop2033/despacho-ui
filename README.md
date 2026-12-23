# despacho-ui

> **Estado: sin cambios desde mayo de 2025.** Es una versión anterior del frontend de
> ControlDespacho. La web que hoy corre en UAT y producción es el repositorio `web-publish-ui`
> (ver `../ControlDespacho/docs/operacion/produccion.md`). Falta confirmar si este repositorio se archiva.

Frontend Angular 19 + Tailwind para la API de [`ControlDespacho`](../ControlDespacho): login, rutas,
entregas, devoluciones, cuadre, productos, usuarios con roles y permisos, y reportes en PDF (jsPDF).

## Levantar en local

Los comandos son los mismos en macOS (Terminal) y en Windows (PowerShell):

```bash
npm install
npx ng serve        # http://localhost:4200
```

La URL de la API sale de `src/environments/` (`environments.ts` para desarrollo y
`environment.prod.ts` para producción). `proxy.conf.json` reenvía `/api` a `http://localhost:5019`,
que no coincide con el puerto actual de la API (5001): revisarlo antes de usarlo.

## Compilar y desplegar

```bash
npx ng build        # salida en dist/controldespacho/browser
```

El despliegue lo hacen los workflows de `.github/workflows/`, hacia Azure Static Web Apps y Azure App
Service.

## Estructura

```
src/app/
  core/services/   servicios HTTP por recurso, auth.service y auth.guard
  layout/          estructura de la aplicación y menú lateral
  models/          tipos
  pages/           login, rutas, entregas, registrar-entrega, registrar-devoluciones, cuadre,
                   producto-form, usuarios, asignar-roles-permisos, reportes
  shared/          componentes comunes
```

## Pruebas

```bash
npx ng test
```
