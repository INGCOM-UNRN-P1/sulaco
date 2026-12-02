# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **workflows**: agregar evaluar-python.yml y evaluar-java.yml (`46178aa`)
- **proctoring-audit**: integridad de la sesión de uatu en cada push (Ola 28) (`2de9de6`)
- **evaluar,cohorte**: ejecución separada de la publicación, comentario único, anotaciones y planilla de la cohorte (Ola 25) (`03b4dfb`)

### Corregido

- **evaluar**: neutralizar doctags @... con backticks al comentar PRs (`b103c86`)

### Documentación

- **readme**: actualizar información de contacto (`78c290c`)
- **cohorte**: conceptos.md, el informe semanal anónimo de qué reforzar (Ola 26) (`fdcfb9d`)

### Mantenimiento

- **workflows**: incluir evaluar-python.yml y evaluar-java.yml (`3f5defe`)
- **workflows**: actualizar actions a versiones con Node.js 24 (`d9826ab`)
- **proctoring**: actualizar organización de uatu-tools a INGCOM-UNRN (`81bfe63`)

## [Sin publicar] (los ejemplos ya apuntan a `v0.2.0`)

### Agregado

- `proctoring-audit.yml`: verificación de la cadena firmada de uatu en cada push, sólo con la clave pública del docente; las fallas de integridad dejan el commit en rojo y las alertas heurísticas se cuentan (con `detalle: true`, el reporte completo). Ejemplo en `ejemplos/examen-integridad.yml` (Ola 28).
- `cohorte.yml`: planilla de seguimiento de una cohorte de Classroom con `dredd cohorte`, para un repo privado de los docentes (Ola 25).
- `cohorte.yml`: el artefacto incluye `conceptos.md`, el informe semanal anónimo de conceptos con mayor índice de error (Ola 26).
- `evaluar.yml`: anotaciones sobre las líneas (`anotaciones: true`), que funcionan sin Code Scanning; un único comentario en el PR, actualizado en cada push; ripley corre una sola vez (`--md` y `--sarif`).

### Seguridad

- `evaluar.yml` separa la ejecución de la publicación: el job que compila y ejecuta la entrega tiene token de solo lectura y checkout sin credenciales; `comentar` y `sarif` no ejecutan código de la entrega. Se rechaza `pull_request_target`.

### Corregido

- `evaluar.yml` fijaba `permissions: contents: read` a nivel del workflow, que en uno reutilizable recorta lo que otorga el llamador: el comentario en el PR no podía tener `pull-requests: write`.
- Con `bloqueante: true` el commit sólo se marcaba en rojo si no compilaba (ripley `--md` salía con 0 ante errores de reglas); se corrige con ripley N-RIPLEY-16.

## [0.1.0] - 2026-09-28

### Agregado

- `evaluar.yml`: devolución de ripley por push (resumen, comentario en PR, SARIF
  opcional, modo bloqueante), con las herramientas instaladas por mother.
- `proctoring.yml`: auditoría forense de exámenes con uatu-audit.
- Ejemplos de uso para consignas y exámenes.
