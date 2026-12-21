# drawing-plan

El proyecto con el que Jad aprende a dibujar desde cero para hacer su propio cómic: una historia larga de fantasía, contada en arcos. No es un repo de código. Acá viven las reglas de las sesiones, el registro de lo hecho, la teoría aprendida, los dibujos y la historia.

Claude hace de profesor: arma las sesiones, corrige los dibujos y mantiene estos archivos al día. Jad dibuja y toma todas las decisiones de la historia.

## Por dónde empezar

| Si querés… | Andá a |
|---|---|
| Saber en qué está el proyecto hoy | El bloque *ESTADO ACTUAL* de [`01-BITACORA.md`](01-BITACORA.md) |
| Ver el progreso en dibujos | [`trofeos/`](trofeos/) |
| Repasar un concepto | El índice de [`teoria/`](teoria/README.md) |
| Ver el nivel de cada habilidad | [`03-STATS.md`](03-STATS.md) |
| Entender por qué las sesiones son como son | [`00-CONTEXTO.md`](00-CONTEXTO.md) |
| Leer la historia del cómic (**tiene spoilers, final incluido**) | [`02-BIBLIA.md`](02-BIBLIA.md) |

## Qué hay en el repo

| Archivo o carpeta | Qué es | Cuándo cambia |
|---|---|---|
| [`00-CONTEXTO.md`](00-CONTEXTO.md) | Reglas, materiales, formatos de sesión, roadmap, fuentes y referencias. **Manda sobre todo lo demás** | Rara vez |
| [`01-BITACORA.md`](01-BITACORA.md) | Estado actual, pendientes, backlog de ejercicios y registro de sesiones, con la más nueva arriba | Cada sesión |
| [`02-BIBLIA.md`](02-BIBLIA.md) | Historia, personajes, mundo y sistema de poderes | Cada sesión de escritura |
| [`03-STATS.md`](03-STATS.md) | Ficha de rangos por habilidad, con la evidencia de cada uno | Cada sesión de dibujo |
| [`teoria/`](teoria/README.md) | Wiki de lo aprendido: una página por concepto y un índice con su estado | Cada vez que se explica un concepto |
| [`trofeos/`](trofeos/README.md) | Foto de cada dibujo terminado, también de los feos | Cada sesión de dibujo |
| [`CLAUDE.md`](CLAUDE.md) | Instrucciones que Claude Code lee al abrir el repo | Rara vez |
| [`.claude/skills/sesion-dibujo/`](.claude/skills/sesion-dibujo/SKILL.md) | La skill: el paso a paso con el que Claude arma y cierra las sesiones | Rara vez |

## Cómo es una sesión

1. **Arranque.** Jad dice **"dame una sesión"**. Claude lee el historial y pregunta cuánto tiempo y energía hay.
2. **Propuesta.** Un calentamiento y hasta 3 ítems, cada uno con su timer, y un dibujo final para fotografiar.
3. **Dibujo y devolución.** Jad manda fotos y Claude corrige dibujo por dibujo: qué funciona, qué no, el concepto detrás y qué probar la próxima.
4. **Cierre.** Jad dice **"finalizamos la sesión"**. Claude guarda las fotos, actualiza la bitácora, la teoría y los stats, y pasa todo a `main`.

**Tamaños:** XS (10 a 15 min), M (40 a 50 min) y L (90 min o más). Todos cuentan igual.

**Tipos:** D (dibujo), W (escritura) y DW (dibujo con un rato de escritura al final).

Una sesión puede quedar abierta y seguir otro día. Mientras tanto, sus fotos pueden estar en otra rama y no en `main`.

## Cómo se aprende

- **De lo simple a lo complejo.** Cada tema sube de a un escalón: forma simple, objeto compuesto, cabeza, figura y personaje con estilo.
- **Primero dibujar, después nombrar.** En las sesiones cortas la teoría llega con la devolución. Las largas estudian un solo tema a fondo, con una fuente.
- **Papel primero.** Lo digital es secundario hasta tener las bases.

El roadmap va de la Fase 0 (preparación) a la Fase 6 (un capítulo terminado). Se avanza por entregable, no por tiempo. Está completo en [`00-CONTEXTO.md`](00-CONTEXTO.md), sección 8.

## Códigos que aparecen en los archivos

| Código | Significa |
|---|---|
| `D05` | Sesión de dibujo número 5. Las DW también cuentan como D |
| `H02` | Sesión de historia número 2, con numeración propia |
| `B-21` | Ejercicio de dibujo del backlog |
| `W-11` | Sesión de escritura del backlog |
| 🟡 / ✅ en `teoria/` | Concepto explicado en versión corta / estudiado a fondo |
| Madera IV → Maestro I | Escala de rangos de los stats, de menor a mayor |

Las fotos se llaman `D00-AAAA-MM-DD-slug.jpg`: sesión, fecha y dos o tres palabras. Si hay varias, terminan en `-a`, `-b`, etc.

## Usarlo desde cada lugar

- **Claude Code:** no hay que configurar nada. Toma la skill del repo y guarda los cambios directamente.
- **claude.ai o la app:** hay que subir la skill como zip desde la configuración. Claude lee los archivos por sus URLs públicas y, al cerrar, devuelve el texto de la bitácora para pegarlo a mano. El zip se arma así:

  ```bash
  cd .claude/skills && zip -r sesion-dibujo.zip sesion-dibujo
  ```

- **Celular, sin Claude:** cualquier `.md` se edita desde la web de GitHub, y las fotos se suben a `trofeos/` con *Add file → Upload files*.

## Ojo: el repo es público

Cualquiera puede ver todo lo que se sube, incluidos los dibujos y la historia completa.
