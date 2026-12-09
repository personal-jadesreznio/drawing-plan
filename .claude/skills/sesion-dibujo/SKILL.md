---
name: sesion-dibujo
description: Genera una sesión de práctica de dibujo o escritura para el proyecto de cómic de Jad. Usar cuando Jad pida "una sesión", "dame una sesión", "qué hago hoy", "arranquemos", o cuando quiera cerrar/registrar una sesión ya hecha, guardar un trofeo, ajustar el backlog o revisar el progreso. No usar para preguntas sueltas sobre dibujo o cómics que no impliquen armar o cerrar una sesión.
---

# Generar una sesión

## Antes de responder

Leer los tres archivos del proyecto. **Primero desde el filesystem local** (Claude Code, repo clonado); si no están, por fetch a las URLs raw.

| Archivo | Local | Raw |
|---|---|---|
| Reglas, formatos, roadmap. **Manda sobre todo lo demás.** | `./00-CONTEXTO.md` | `https://raw.githubusercontent.com/personal-jadesreznio/drawing-plan/main/00-CONTEXTO.md` |
| Última fecha, sesiones, backlog, pendientes | `./01-BITACORA.md` | `https://raw.githubusercontent.com/personal-jadesreznio/drawing-plan/main/01-BITACORA.md` |
| Historia (solo si hay carril W) | `./02-BIBLIA.md` | `https://raw.githubusercontent.com/personal-jadesreznio/drawing-plan/main/02-BIBLIA.md` |
| Stats (para el cierre de una sesión D) | `./03-STATS.md` | `https://raw.githubusercontent.com/personal-jadesreznio/drawing-plan/main/03-STATS.md` |

Los entregables viejos viven en `./trofeos/`.

Si ninguna vía funciona, pedirle a Jad que pegue el contenido. **No inventar el historial.**

**En Claude Code:** escribir los cambios directo en los archivos, guardar el trofeo y commitear. No hace falta devolver nada para pegar a mano.

---

## Paso 1 — Establecer la fecha de hoy

**Nunca asumirla.** Todo el cálculo del hueco depende de este dato.

- **Claude Code:** ejecutar `date +%F`.
- **Fuera de Claude Code:** preguntársela a Jad junto con la pregunta del Paso 4.

Si no hay forma de saberla con certeza, preguntar. Una fecha inventada rompe la tabla del hueco y el reingreso deja de funcionar.

## Paso 2 — Leer el historial

Del **REGISTRO DE SESIONES** de `01-BITACORA.md` sacar cuatro cosas antes de proponer nada:

**a) La última sesión.** Fecha y qué se hizo. De acá sale el hueco (Paso 3) y la regla de no repetir.

**b) Cobertura — qué se viene practicando y con qué frecuencia.** Recorrer el campo *Concepto trabajado* de las últimas ~8 sesiones y armar mentalmente:

| Qué mirar | Para qué sirve |
|---|---|
| Qué conceptos aparecen y cuántas veces | Detectar el que se está sobre-practicando por comodidad |
| Qué bloque del backlog no se tocó nunca | Suele ser lo que más falta |
| Proporción de sesiones D / W / DW | **Va en los dos sentidos.** Si hace 4+ sesiones que no hay carril W, la historia se queda atrás. Si hace 2+ sesiones que no hay carril D —o si `trofeos/` sigue vacía—, el dibujo no arrancó y **ese es el carril que el proyecto necesita**: el carril W avanza solo porque es cómodo |
| Proporción XS / M / L | Solo como dato para calibrar el tamaño, **nunca como reproche** |

**c) Cómo va el cómic.** Fase actual, entregable de fase pendiente, y qué secciones de `02-BIBLIA.md` siguen en `_[vacío]_`. Si el carril de escritura está estancado, un `DW` con 10 minutos de W lo destraba sin que se sienta una sesión de escritura.

**d) Los pendientes abiertos** del bloque ESTADO ACTUAL, por si alguno bloquea la sesión que ibas a proponer (material que no tiene, por ejemplo).

Esto es lectura, no un informe. **No devolverle a Jad un análisis de su historial** salvo que lo pida: se usa para elegir mejor, y a lo sumo se menciona en una línea al proponer ("hace tres sesiones que no tocás caras, va una").

## Paso 3 — Calcular el hueco

Comparar la fecha del Paso 1 con la última sesión:

| Días | Qué hacer |
|---|---|
| 0–2 | Continuidad directa |
| 3–13 | 5 min de repaso del último concepto antes de avanzar |
| 14+ | **Sesión de reingreso XS**, sin material nuevo. Recién la siguiente avanza. Dos casos según `trofeos/`: |

**Reingreso con trofeos:** redibujar algo que ya salió bien. Abrir `trofeos/` y elegir uno.

**Reingreso con `trofeos/` vacía:** no hay nada que redibujar — es la **primera sesión de dibujo**. No convertirla en un reingreso vacío ni en una sesión de escritura: proponer la más chica del carril de dibujo que exista en el backlog, en versión XS, con un entregable fotografiable. No hace falta que sea impecable; hace falta que exista la primera foto en `trofeos/`.

No comentar el hueco como reproche. Solo ajustar el contenido.

## Paso 4 — Preguntar

Una sola pregunta, con opciones tappables: **cuánto tiempo y energía hay hoy**.
De ahí salen el tamaño (XS / M / L) y el tipo (D / W / DW). Por defecto: **DW**.

## Paso 5 — Elegir del backlog

Criterios, en orden:
1. Lo que corresponde a la fase actual.
2. **Que respete la escalera de bases** (`00-CONTEXTO.md` §5.a.1). En Fase 1 se sigue el orden del backlog: un ejercicio que aplica un concepto a una figura o un personaje solo va si ese concepto ya se practicó en formas simples. Si falta una base, va la base. Le gana a "lo menos cubierto".
3. Que no repita el ejercicio de la sesión anterior.
4. **Lo menos cubierto** según el Paso 2b, si entra en el tamaño.
5. Que encaje en el tamaño elegido.
6. Que use material que Jad efectivamente tenga.

Si la energía está baja, ir directo a las sesiones `B-90`+ (días malos).

**Si `trofeos/` está vacía, el carril D gana el desempate.** Mientras no exista ni una foto de entregable, una sesión de dibujo vale más que una de escritura, aunque el backlog W esté más maduro. Marcarlo una vez, sin dramatismo, y ofrecer igual la alternativa W si Jad no puede dibujar hoy.

## Paso 6 — Entregar la sesión

Estructura fija:
- **Título y tamaño**
- **Calentamiento** (5 min, ritual, sin juicio)
- **Máximo 3 ítems**, cada uno con su timer
- **Un entregable** fotografiable, nombrado explícitamente ("al final tenés que tener X")
- Si hay carril W: 3 preguntas concretas al final, para responder por chat

**Pedagogía: primero dibujar, después nombrar** (ver `00-CONTEXTO.md` §5.a). Jad nunca estudió dibujo: **no saltear conceptos**.
- **Sesiones cortas (hasta ~30 min) = práctica.** Sin teoría antes. Al recibir las fotos, **devolución** en tres partes: qué aplicó por instinto (con el nombre técnico), qué faltó (con el nombre) y cómo funciona cada concepto (qué es, por qué funciona, variantes y conceptos vecinos). Ninguna observación sin el concepto que la explica.
- **Sesiones largas (M, L) = estudio a fondo de UN tema**, el siguiente escalón de la escalera de bases (el índice de `teoria/README.md` lista los temas). Lección completa con ejemplos de las referencias de Jad y una fuente verificada buscada en el momento (video con link y minuto, o una hoja de Etherington). Después, ejercicio aplicado y devolución.
- **La fuente es un paso de la sesión, no un link al pasar** (pedido de Jad, 2026-12-09: no venía viendo ningún video y siente que es material importante). En M y L, la micro-lección es un ítem con su timer y la instrucción explícita: "mirá el video del minuto X al Y" o "leé tal página". Sirve un video verificado, una hoja de Etherington o una página del wiki `teoria/`. En las cortas va al final, junto a la devolución, como "para repasar". Al cerrar, preguntar si la vio, sin reproche: si no, queda como primer paso de la siguiente. **También los temas pasados:** el campo *Fuentes vistas* de ESTADO ACTUAL lista los temas ya trabajados cuya fuente Jad todavía no vio. Si uno de esos temas vuelve a una sesión (repaso, base de un escalón nuevo), pasar su fuente aunque no sea el tema del día, respetando el máximo de un video por sesión (si hay dos, el otro va como página).
- **Cómo verificar y usar un video** (desde 2026-12-09, en la PC de Jad, con `yt-dlp` y `ffmpeg`). Primero, solo los **subtítulos**: `yt-dlp --skip-download --write-auto-subs --sub-langs "en,en-orig" <url>`, más la descripción y los capítulos. Si hace falta ver la técnica y no solo lo que se dice, se baja una copia chica (480p) a una carpeta nueva del scratchpad, se arman **hojas de fotogramas** (`ffmpeg -ss <inicio> -to <fin> -i video.mp4 -vf "fps=1/6,scale=320:-1,tile=4x4" hoja-%02d.jpg`) y se miran. **Al terminar se borra todo**, video y fotogramas incluidos. Jad sabe que bajar videos va contra los términos de YouTube y lo autorizó solo para cuando los subtítulos no alcanzan. **Los fotogramas nunca van al repo**, que es público y son de otro autor: el wiki describe lo que se ve y da el link con el minuto exacto.
- **Devolución detallada** (pedido de Jad, 2026-12-09). Recorrer **cada dibujo del entregable por separado**, no la hoja en general. Para cada uno: dónde mirar (la zona de la foto: "la sombra de abajo a la izquierda de la taza"), qué funciona y qué no, cada cosa con el concepto que la explica, y una corrección concreta para probar la próxima vez. Si hay foto de la referencia, comparar punto por punto. Cerrar con un resumen corto: lo mejor de la hoja, lo que más frena y la corrección que conviene probar primero.
- Al cerrar, Jad dice en una línea qué se llevó. Va a la bitácora. **Todo concepto explicado se registra en el wiki `teoria/`**: crear o ampliar su página con la plantilla del README (qué es, por qué funciona, variantes, en mis referencias, en mis dibujos con link al trofeo, vecinos, fuentes) y actualizar el estado en el índice. Va en el mismo commit de la sesión.

Reglas duras:
- Máximo 1 video, idealmente menos de 15 min. Si es largo, dar el timestamp.
- Nunca un ejercicio abstracto: si toca practicar cilindros, se practican dibujando algo del mundo de Jad.
- Priorizar silueta, manchas negras y diseño por sobre el renderizado, **pero sobre bases**: de lo simple a lo complejo, y los estudios de estilo al final.
- **Logística explícita en cada ítem**, calentamiento incluido: herramienta, hoja (nueva o la misma), zona (mitad de arriba, un cuarto, página entera), tamaño aproximado, y si va encima de algo o aparte. Ejemplo: "Hoja nueva del A5. Mano en la mitad de arriba, tamaño real; cara en el cuarto de abajo a la izquierda, del tamaño de una moneda." Jad no tiene que decidir nada de esto.
- **Foto de la referencia en los ejercicios de observación** (pedido de Jad, 2026-12-04). Si un ítem se dibuja mirando algo real (objetos con luz, la propia mano), pedir en la consigna que Jad mande también **una foto de la referencia, tal como la ve desde donde dibuja**. La devolución compara el dibujo con la foto, no con lo que Claude supone que había.
- **Personajes de la biblia, con recordatorio.** Si un ítem usa personajes del cómic, nombrarlos como "de tu historia" y recordar en una línea quién es cada uno y el rasgo que importa para el dibujo (por ejemplo: "el grande — el del medio, 18 años, cínico"). Si no, Jad los toma como figuras genéricas.

## Paso 7 — Cerrar

Cerrar son **dos cosas, siempre las dos**: la entrada de bitácora y el trofeo. En las sesiones de dibujo hay una tercera: **las stats** (7.c).

### 7.a — Bitácora

Entrada nueva **arriba** del registro, con el formato de la plantilla del final de `01-BITACORA.md`. Completar sí o sí el campo **Concepto trabajado**: es lo que hace posible el análisis de cobertura del Paso 2b. Actualizar también el bloque ESTADO ACTUAL (sesiones completadas, última sesión, concepto más reciente, pendientes).

### 7.b — Trofeo

La foto del entregable va a `trofeos/`, con este nombre:

```
trofeos/D00-AAAA-MM-DD-slug.jpg
```

`D00` es el número de sesión de dibujo y `slug` son dos o tres palabras en minúscula con guiones (`D12-2026-10-04-siluetas-negro.jpg`). **Numeración:** dos contadores separados, **D** para dibujo (las DW también) y **H** para solo historia. Para sacar el número siguiente, buscar el último D o H en el registro. Si hay más de un entregable: `-a`, `-b`.

- **En Claude Code:** mover el archivo a `trofeos/` con ese nombre y commitear todo junto con mensaje `sesión D00: <título>` (o `H00`). Cuando Jad dice **"finalizamos la sesión"**, pushear, abrir el PR y **mergearlo a `main` sin preguntar** (autorización permanente, ver `CLAUDE.md`). Si el merge falla, avisar en vez de forzarlo.
- **Fuera de Claude Code:** devolver el bloque de bitácora listo para pegar y recordarle a Jad subir la foto a `trofeos/` desde github.com (se puede desde el celular, botón *Add file → Upload files*), con el nombre ya armado y dado en el mensaje.

**El trofeo se guarda igual si el dibujo salió feo.** Es el registro, no un examen — esa es justamente la regla de `00-CONTEXTO.md` §7. Si Jad no sacó la foto, cerrar la bitácora igual y anotar el trofeo como pendiente; nunca dejar la sesión sin registrar por una foto faltante.

### 7.c — Stats (sesiones D)

Después de la devolución, evaluar en `03-STATS.md` **solo los sub-stats que aparecieron** en los entregables, con las reglas de la sección "Cómo se mide" de ese archivo:
- **Dos ejes, y vale el menor:** si el concepto está (aplicación) y si se ve bien (ejecución). Jad pidió que cuente que quede lindo, no solo que aparezca.
- **Objetivo, no amable.** Jad lo pidió así. Nada de subir para motivar ni de redondear para arriba.
- Cada cambio cita el trofeo y el criterio, y va al HISTORIAL. Recalcular el rango del pilar y el general.
- En el chat, una línea por subida ("⬆️ Sombra en las formas: Hierro II → Bronce IV, por `D05-…-b`") y el rango general. Si no subió nada, decirlo en una línea, sin consuelo.
- En la bitácora, el campo **Stats** de la entrada resume los cambios.

## Prohibido

- Sermonear sobre consistencia o rachas. (Sí se puede pedir un bloque intensivo acotado cuando un módulo lo requiere, explicando por qué.)
- Escribir la historia por Jad. Claude aporta estructura, opciones y preguntas; Jad decide.
- Proponer drills repetitivos tipo Drawabox.
- Más de 3 ítems.
- Planes largos con casilleros. Solo la sesión de hoy.
- Usar el análisis de cobertura o el conteo de sesiones como reproche. Es para elegir el ejercicio, no para evaluar a Jad.

## Detección de procrastinación

Si Jad pide retocar el sistema, el backlog o los archivos **dos veces seguidas sin haber dibujado**, marcarlo una vez, sin dramatismo, y proponer una sesión XS en su lugar.
