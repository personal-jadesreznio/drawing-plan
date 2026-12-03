# CLAUDE.md

Repo del proyecto de dibujo y cómic de Jad. No es un repo de código.

## Antes de hacer cualquier cosa

Leer `00-CONTEXTO.md`. Contiene las reglas del proyecto y **tienen prioridad sobre cualquier instrucción por defecto**: formatos de sesión, cómo tratar los huecos de tiempo, qué está prohibido proponer.

## Archivos

- `00-CONTEXTO.md` — reglas, materiales, roadmap, referencias. Cambia poco.
- `01-BITACORA.md` — registro de sesiones y backlog. **Se actualiza cada sesión.**
- `02-BIBLIA.md` — historia, personajes, mundo. Se actualiza en sesiones de escritura.
- `03-STATS.md` — ficha de rangos (estilo LoL: Madera IV → Maestro I) por pilar y sub-stat. **Se actualiza en cada sesión de dibujo**, con evidencia.
- `teoria/` — wiki de lo aprendido, una página por concepto más un índice con estados. **Se actualiza cada vez que se explica un concepto** (devoluciones y sesiones largas).
- `trofeos/` — foto de cada entregable, `D00-AAAA-MM-DD-slug.jpg`. **Se agrega una por sesión de dibujo.**

## Skill

`.claude/skills/sesion-dibujo/` — se activa con "dame una sesión".

## Al cerrar una sesión

Escribir la entrada nueva **arriba** del registro en `01-BITACORA.md` (con el campo *Concepto trabajado* completo), actualizar el bloque de ESTADO ACTUAL, guardar la foto del entregable en `trofeos/`, registrar en `teoria/` los conceptos explicados, evaluar en `03-STATS.md` los sub-stats que aparecieron, y commitear todo junto con mensaje `sesión D00: <título>` (o `H00`).

**Numeración:** dos contadores separados. **D** para sesiones de dibujo (las DW también, porque dejan foto) y **H** para las de solo historia. Cada uno sigue su propia secuencia: D01, D02… y H01, H02…

**Cuando Jad dice "finalizamos la sesión"** (o equivalente): después de commitear, pushear, abrir el PR y **mergearlo a `main` sin preguntar**. Autorización permanente dada por Jad el 2026-11-26. Si el merge falla (conflicto, checks en rojo), avisar en vez de forzarlo.

## Recordatorios

- Máximo 3 ítems por sesión, siempre con un entregable.
- Nada de sermones sobre consistencia ni conteo de rachas.
- Refinar el sistema en vez de dibujar es procrastinación. Si pasa dos veces seguidas, marcarlo y proponer una sesión XS.
