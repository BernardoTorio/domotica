# Instalaciones Domóticas · 2MT — I.E.S. Trinidad Arroyo (Palencia)

Web de clase del módulo de Instalaciones Domóticas (grupo 2MT): apuntes y prácticas en PDF, animaciones HTML de los esquemas y tests. Se publica con **GitHub Pages** desde `main`, carpeta raíz: **https://bernardotorio.github.io/domotica/** (repositorio `BernardoTorio/domotica`, carpeta local `C:\dev\instituto\domotica`).

Es la misma web que la de Automatismos (`BernardoTorio/automatismos`) con otros colores y otro contenido: **las tres webs (automatismos, domotica, maquinas) se mueven igual**. Antes de cambiar la portada, la tira de las animaciones o el motor de los tests, mira cómo está hecho en Automatismos y copia de allí.

Los alumnos entran desde **códigos QR impresos**, que apuntan a `https://bernardotorio.github.io/domotica/<archivo>.html`. Por eso:
- **Los nombres de archivo no se cambian nunca**: al corregir algo se sobrescribe el mismo archivo.
- **Las animaciones y los tests se quedan en la raíz.**
- **Los nombres de las pestañas (`#animaciones`, `#temas`, `#practicas`, `#tests`) no se cambian.**

## Estructura del repositorio
```
index.html            portada: «Ahora en clase», el curso tema a tema y las pestañas Apuntes, Prácticas, Animaciones y Tests
p1-1.html … p1-5.html Práctica 1: soluciones animadas de los ejercicios 1.1 a 1.5
p2-1.html             Práctica 2: solución animada del 2.1 (persiana), con «Solución antigua» y «Solución mejorada»
pnp-npn.html          Tema 2: sensores PNP y NPN
plc-entradas.html     Tema 2: cablear las entradas del autómata
plc-salidas.html      Tema 2: cablear las salidas del autómata
plc-cronograma.html   Tema 2: «Retardos», temporizadores del LOGO! (a la conexión y a la desconexión) con el cronograma en directo (adaptada de cronograma_temporizadores.html de Automatismos)
plc-usos.html         Tema 2: «Usos de retardos» (ver abajo)
test_bloque1.html     Test Bloque 1 (Tema 1 y Prácticas 1 y 2): 89 preguntas, 9 figuras
test_bloque2.html     Test Bloque 2 (Tema 2 y Práctica 4): 100 preguntas (40 del tema y 60 de la práctica, con sus E/S), 16 figuras; sin letras de medida (no hay esquema de cableado: es el entregable 1 de la P4)
temas/                apuntes en PDF (tema1-sensores-actuadores.pdf, tema2-automata-programable.pdf)
practicas/            enunciados en PDF (2MT-P1.pdf … 2MT-P5.pdf, plantilla-logo-doble.pdf) y 2MT-examen-T1-T2-soluciones.pdf (examen de los Temas 1 y 2: esquemas, programa y test solucionados)
.github/, .lycheeignore   revisión de enlaces al subir
subir.bat             publica todo con doble clic
.gitignore            *.zip, *.docx y «Claude outputs/»
```
- Apuntes y prácticas se suben **solo en PDF**; para actualizar uno, se sustituye el PDF con el **mismo nombre**.

## index.html
- Arriba, **«Ahora en clase»**: el tema que se está dando, con sus apuntes, sus prácticas (PDF) y sus animaciones en orden. Al pasar de tema solo se cambia `var HOY = 2;` (al final del archivo). Los temas están en la lista `T` de debajo (`chips`: lo que hay de cada tema, y los PDF salen también como botones en «Ahora en clase»; `ruta`: sus animaciones, en orden).
- Pestañas: `#inicio` («Por temas», por defecto: el curso tema a tema, el último arriba), `#temas` (Apuntes), `#practicas`, `#animaciones` y `#tests`. Secciones con id `sec-inicio`, `sec-temas`… para que el navegador no salte al abrir con `#…`.
- Aspecto: el de la portada de Automatismos con los colores de Domótica. El raíl de arriba es **marrón con una «L»** y el de abajo, **azul con una «N»** (`--fase` y `--neutro`).
- En todas las páginas, la primera miga («Domótica») lleva a `index.html`.
- **Marca «✓ vista»** (`localStorage`, `visto:<archivo>`): la pone la portada al tocar una tarjeta y cada animación al abrirse (también desde un QR). No se marca en los tests.
- Temas y Prácticas: un recuadro por PDF con enlace `download`; si aún no está en el servidor, un `fetch HEAD` lo marca en gris como «próximamente».
- Animaciones: un grupo por práctica o tema (Práctica 1, Práctica 2, Tema 2), en el orden en que se dan. Cada animación nueva, con una tarjeta (número, título y una línea) en su grupo y, si es del tema actual, en la `ruta` de `T`. Las soluciones animadas de las prácticas salen en Prácticas y en Animaciones.
- **Las animaciones del tema que usa una práctica salen también en su grupo** (en Prácticas y en Animaciones): P3 → PNP y NPN, Entradas y Salidas; P4 → Retardos y Usos de retardos; P5 (repaso del examen de programación) → P2.1, Retardos y Usos de retardos. Esas tres prácticas no tienen soluciones animadas: sus grupos se llaman «animaciones del tema que te sirven» (la P5, «animaciones que te sirven», porque lleva también la P2.1). Al añadir una animación de un tema, mirar si alguna práctica la usa.
- **Exámenes**: al final de Prácticas, un grupo por examen con sus PDF (como «Examen práctico · enunciado y soluciones» en Automatismos). Hoy, «Examen · Temas 1 y 2 y Prácticas 1 a 5 · soluciones», con `practicas/2MT-examen-T1-T2-soluciones.pdf` (los dos esquemas, el programa y el test con cada pregunta, sus opciones y el porqué; sin el cableado del LOGO!, lo pidió el profesor). El Word sale de `claude/domotica/examen_T1_T2/hace.py` (proyecto «Materiales para instituto»), con `soluciones(…, reducida=True)`.
- Tests: una tarjeta por test; el test vuelve a `index.html#tests`.
- **Letra delante del número (T, P, E)**, igual en las tres webs: **T** si explica un apartado del tema, **P** si es la solución de un ejercicio de una práctica (`P1.1` … `P1.5`, `P2.1`), **E** si es un ejercicio suelto (`E1`). Las del Tema 2 no llevan número: su tarjeta dice «T2» y en la tira van con su nombre. Va en las tarjetas, en «Ahora en clase» (`ruta` y `chips`), en la tira, en la última miga, en el título y en el botón «Siguiente». Los tests (B1, B2) no llevan letra. La tira la rehace `tira_domotica.py` (proyecto «Materiales para instituto», `claude/herramientas/`), que ya lleva las etiquetas.

## Retoques de interfaz y distribución de la portada
Iguales en las cinco webs (automatismos, domotica, maquinas, RecuperacionAutomatismos y provisional). Solo en `index.html`: dos bloques de CSS al final del `<style>`, «retoques de interfaz (29/11/2026)» y «distribución (29/11/2026)». **Si se rehace o se copia la portada, no se pueden perder** (copia en `claude/automatismos/recuperacion_interfaz_estado.md`, proyecto «Materiales para instituto»).
- **Distribución**: tarjetas (`.cards2`) en **4 columnas en el ordenador** (desde 1000 px; la página pasa de 860 a 1180 px) y **2 en el móvil**, con el número arriba y el título y la descripción debajo («es una web de clase, tiene que organizar conocimientos, debe ser seria»).
- **Retoques**: accesos de cada tema a 44 px; al pulsar, los botones **se hunden 2 px, como un pulsador del aula**, y las tarjetas cambian de fondo; títulos con `text-wrap: balance`; foco de teclado con el **recuadro amarillo de un pulsador fijado** (`#F2B400`); por la barra verde de «Ahora en clase» y del tema de ahora bajan **los puntos amarillos de la corriente** (`#FFE28A`). Con «reducir movimiento», ni se hunden ni se mueven.
- No aplicado (cambia el aspecto; lo decide el profesor): radios concéntricos, sombras en vez de bordes y letra más fina en Mac.

## Animaciones
- Un único `.html` con todo dentro (de fuera solo Google Fonts), con modo claro y oscuro. Vuelven a `index.html#animaciones`: botón «← Volver al índice» (title «Volver al índice (tecla Esc)», 44 px de alto), Esc y Retroceso (salvo con el foco en `INPUT`, `TEXTAREA` o `SELECT`).
- Bajo la barra de arriba, la tira `.tira` del grupo («‹ anterior · Práctica 1 · k de N · siguiente ›» y todos los pasos, con ✓ en los ya abiertos). Al final, botón grande «Siguiente» (`.nextbig`); en la última del grupo, «Has llegado al final de… · Volver a las animaciones». **Si se añade o se quita una animación de un grupo, hay que actualizar la tira en todas las del grupo.**
- La **corriente**, **sutil**, como en Automatismos: puntos pequeños y claros por dentro del cable (`.flow`: `stroke:#FFE28A; stroke-width:3; stroke-linecap:round; stroke-dasharray:0.5 15.5`, 0,9 s por ciclo), solo por los caminos cerrados hasta un consumo y sin huecos. **Nada de la línea amarilla a trazos.**
- Las explicaciones van en cajones **debajo del dibujo**: «Qué está pasando» (cambia en cada momento) y, justo debajo, el cajón fijo **«Para qué sirve»** (`.pqs`, dos o tres frases). Después, IDEA CLAVE, ¡OJO!, EN EL TALLER…
- En `plc-entradas.html` y `plc-salidas.html` los cajones los monta `setText()`; «Para qué sirve» está en la constante `PQS`.
- En las animaciones de temporizadores, **T va de 1 a 5 s** (por defecto, 3 s); «Pulsos cortos» son de medio segundo.
- Las del Tema 2 se llaman en la tira y en la portada «PNP y NPN», «Entradas», «Salidas», «Retardos» (`plc-cronograma.html`; la P4 lleva un QR a ella; **ahí el pulsador S1 no se fija con doble clic**, solo está pulsado mientras se mantiene, y los temporizadores llevan el dibujo de LOGO!Soft: lo pidió el profesor) y «Usos de retardos». En el móvil (menos de 460 px), para que quepan cinco pasos, el ✓ va debajo del nombre y las flechas largas se parten en dos líneas. En la portada, la fila de «Ahora en clase» con nombres pasa en el móvil a 3 columnas (`.ruta.pal`).
- **`plc-usos.html` («Usos de retardos»)** es una animación aparte, la 5.ª del Tema 2 (los usos no van debajo de «Retardos»). Lleva los mismos **cinco usos** que `usos_temporizadores.html` de Automatismos, con los mismos nombres y en el mismo orden, pasados al LOGO!:
  1. Se para solo: relé autoenclavador + retardo a la conexión que le hace reset (la persiana del 4.5 y el 4.8).
  2. Arranca más tarde: retardo a la conexión con una señal que se queda a 1 (el crepuscular S2, I4, que se toca y se queda como lo dejas).
  3. Sigue un rato más: a la desconexión; con un cajón con la diferencia con el 1 (aquí cada pulsación reinicia el tiempo).
  4. Hay que mantener pulsado: el mismo programa que el 2, con un pulsador.
  5. Filtro de señales dudosas: el mismo programa que el 3, con el detector S3 (I7) y una señal que va y viene (allí lo normal son 20-90 s; aquí, 0,5-2 s).
  Se abre en un caso con `#1`…`#5`. Cada caso lleva, de izquierda a derecha, **el trozo de programa en FUP**, **el cronograma** (uno de ejemplo ya dibujado, «Ver cómo funciona» y en directo; solo dos filas, la entrada y la salida) y **«Para qué sirve»** (por eso no lleva el cajón fijo `.pqs`: en `tira_domotica.py`, `PQS = None`); debajo, «Qué está pasando». **No lleva el extractor del 4.7** (su cronograma es lo que se entrega). Las clases propias empiezan por `us-` (no usar `ejs`: el guion de la tira borra ese nombre).

## Programas del LOGO! (FUP)
- **Cada entrada y cada salida salen una sola vez** en cada programa: LOGO!Soft no acepta dos bloques I3 ni dos Q1 (lo pidió el profesor). Si una entrada va a varios bloques, se ramifica su cable; si una salida se usa en otro bloque, la línea sale **después del bloque Q**; una realimentación sin salida pasa por una marca M.
- **Todo lazo (realimentación) se cierra a través de una salida Q o de una marca M**: LOGO!Soft no deja unir una línea que vuelve hacia atrás si sale de otro bloque («Las recursiones sólo pueden realizarse vía salidas y marcas»). Ni siquiera en un programa «con fallos» para corregir: tiene que poder hacerse en LOGO!Soft (lo pidió el profesor).
- Para que se lea mejor, un cable largo se puede **«cortar»** (como «Cortar conexión» en LOGO!Soft): sigue unido en la lógica, pero en el dibujo solo queda un trocito en cada punta con una referencia a la otra («a B004» · «de I3», en un recuadro verde; en LOGO!Soft es «Deshacer/unir conexión» y la referencia lleva además la página y la patilla).
- Vale para soluciones, apuntes, tests y animaciones. Norma completa: `claude/normas/logo_fup.md` (proyecto «Materiales para instituto»).
- Se dibujan **como se ven en LOGO!Soft**: bloque amarillo con su número encima; en AND y OR, el símbolo arriba y la salida a la altura de la 2.ª patilla; **la entrada negada es un punto negro** pegado al bloque; en las funciones especiales, el nombre de cada patilla por fuera, T y Par en verde y, debajo, el botón «+» y los parámetros en verde («Rem = off», «03:00s+») (lo pidió el profesor). Dibujo: `claude/domotica/P5_soluciones/logosoft.py`.
- Si el ejercicio es **pasar un esquema de relés a bloques**, la solución sigue la estructura del esquema: de izquierda a derecha, los contactos en el orden en que los cruza la corriente, y las salidas de arriba abajo en el orden de los consumos del esquema, con el contacto o tornillo de cada bloque escrito al lado. **Un relé auxiliar (KA) del esquema se hace con una marca M**, que es lo más parecido: su bobina entra en la marca y sus contactos salen de ella (NA = la marca, NC = la marca negada); con un número que no se confunda con los aparatos del esquema (M2 si el motor es M1) (lo pidió el profesor).
- **Cada ejercicio de programación de un enunciado lleva lo que se pide y una tabla para comprobarlo**: «Prueba · Qué tiene que pasar · ✓», como la del 5.4 de la P5. En las soluciones, la comprobación también va en pruebas, **no como tabla de la verdad** (lo pidió el profesor).

## Tests
Mismo motor que los de Automatismos (`DATA`, `IMGS`, `show`, `paint`, `answer`, `result`). Si se mejora el motor en un sitio, se lleva a todos.
- Mapa de preguntas a la izquierda (verde, rojo, gris) y «Cómo vas» a la derecha; en el móvil, una barra abajo que abre el mapa.
- El test a medias **se guarda solo en ese navegador** (`localStorage`, `testProg:<archivo>`): al volver, «Seguir donde lo dejé» o «Borrarlo». Se borra al terminarlo entero.
- Al fallar, el mensaje dice «La buena es la opción C».
- El modo **«En orden» coincide con el test en papel** (mismo número y mismo orden de respuestas). Si se cambia una pregunta, se generan de nuevo el Word de preguntas y el de soluciones a partir de `DATA`.
- Las figuras van dentro del test (`IMGS`, en base64).

### Letras en los puntos de medida
- En cada esquema sobre el que se mide, los tornillos donde se pone una punta llevan una **letra en una bolita amarilla** (A, B, C…), una serie por figura. Sin I, L, N ni O (se confunden con el 1, la fase, el neutro y el 0).
- En `DATA` se escriben con la letra en círculo (`Ⓐ`, `Ⓑ`…): `pts()` la pinta como la bolita, y así no se confunde con las opciones A-B-C-D.
- La pregunta lleva solo la letra («negra en N y roja en Ⓒ»); el **«¿Por qué?» empieza diciendo qué tornillo es** («Ⓒ es el A1 de KA1.»). `L`, `N`, `+` y `−` se siguen llamando así. Si la respuesta nombra los mismos puntos, también con letras («Ⓑ → 230 V · Ⓒ → 0 V», «En el cable que va de Ⓐ a Ⓑ»).
- Al poner letras **no se cambia qué se mide**. Si un tornillo no está dibujado, la pregunta se queda con números (la 54: el 14 de KA1 no sale en el esquema del 2.1).
- Las figuras con letras llevan al final del pie «Las letras marcan los puntos de medida.».
- Letras de `test_bloque1.html`:
  - 1.1 (`f11.png`): Ⓐ el 12 del termostato S2 · Ⓑ el borne L de la toma TC1.
  - 1.4 (`f14.png`): Ⓐ la salida LS del detector S1.
  - 1.5 (`f15.png`): Ⓐ Ⓑ el 11 y el 12 del termostato S3 · Ⓒ Ⓓ el A1 y el A2 de KA1 · Ⓔ Ⓕ el 11 y el 14 de KA1.
  - 2.1 (`f21.png`): Ⓐ Ⓑ Ⓒ el 11, el 12 y el 14 del crepuscular S2 · Ⓓ Ⓔ Ⓕ el 11, el 14 y el 24 del pulsador S1 · Ⓖ Ⓗ el 11 y el 12 de KA1 · Ⓙ Ⓚ el A1A y el A2 del motor M1.

### Cómo se escriben las preguntas de un test (lo pidió el profesor)
Vale para **todo test que se pida**, en la web, en papel o en un examen, y es igual en las tres asignaturas:
- **De los repasos ya hechos, como mucho 20 de cada 50** (el 40 %). Las demás se crean **nuevas pero parecidas**: otra situación, otro punto de medida u otros datos. Cambiar solo los nombres de los aparatos no es una pregunta nueva.
- **La letra buena va repartida**: no hace falta el mismo número de cada una, pero no se puede repetir siempre la misma.
- **La buena no es siempre la más larga**: como mucho en el 30 % de las preguntas. Tampoco siempre la más corta.
- **En los exámenes, cada fallo resta la mitad de lo que vale un acierto**; las preguntas en blanco no restan. El examen lo dice con estas palabras: «Cada acierto vale 0,04 puntos; cada fallo resta la mitad (0,02); las preguntas en blanco no restan» (con los puntos que toquen).
- Las tres primeras **se cuentan con un programa** antes de entregar el test.

## Criterios de dibujo de los esquemas de Domótica (obligatorios)
- **Colores**: 230 Vca, fase **marrón** y neutro **azul**; 12 Vcc, positivo **rojo** y negativo **negro**. Símbolos, nombres y números en negro. Tierra en verde, discontinua.
- **Nombres** de los aparatos a la izquierda del símbolo; **números de bornes** pegados al símbolo y a la derecha del hilo.
- Todos los bornes con nombre: motor de persiana A1A (subir), A1B (bajar) y A2; válvulas y electroválvulas A1-A2; contactos conmutados 11-12-14; bombillas X1-X2; enchufes L/N/PE.
- Letras: bombilla E, señalización H, enchufe TC; sensores, pulsadores e interruptores S; relé auxiliar KA; magnetotérmico Q; motor M; electroválvula Y.
- Todo en reposo. Consumos (bombillas, bobinas, motores) abajo del todo y a la misma altura.
- Relé auxiliar: común arriba (11, 21) y NC/NA abajo (12-14, 22-24).
- «Borne» = **tornillo** del aparato. **La aclaración «borne = tornillo» solo se pone en las Prácticas 1 y 2**; en las demás prácticas, exámenes, tests y animaciones ya no se repite (lo pidió el profesor: queda muy repetitivo).

## Valores fijos (se repiten en las páginas: respetarlos en las nuevas)
Entre paréntesis, en cuántos `.html` aparecen (hay 14: 11 animaciones, 2 tests y la portada).
- **Paleta de las animaciones** (`:root`, 11): `--bg #eef2ea`, `--ink #141414`, `--muted #4b5563`, `--paper #ffffff`, `--accent #4f7f2a`, `--head #1F4E79`; cables 230 V `--fase #7B3F00` (marrón; 12 con la portada) y `--neutro #1F5FD0`; 12 Vcc `--pos #D00000` y `--neg #141414`; tierra `--pe #3A9A3A` (`stroke-dasharray:4 3`); corriente `--flow #ffb800`. Oscuro: `--bg #141a20`, `--paper #1e252d`, `--ink #e9edf1`, `--muted #a9b4bf`, `--fase #c9864a`, `--neutro #6fa8ff`, `--flow #ffd23f`. Verdes de la portada, los de Automatismos (`#5E8C1A`, `#6A9A1F`, `#9CCB4A`).
- **Colores de los cajones** (11): «Qué está pasando» y `.pqs` en azul (`--como #DDEBF7`, borde `--como-b #2E75B6`); IDEA CLAVE verde (`--idea #E2EFDA` / `#548235`); ¡OJO! rojo (`--ojo #FCE4D6` / `#C00000`); EN EL TALLER morado (`--taller #EDE7F6` / `#6A4C93`); estado amarillo (`--est #FFF8DB` / `#BF9000`).
- **Letra**: `'Atkinson Hyperlegible',Verdana,sans-serif` (11 animaciones; tests y portada con `Arial` además).
- **Modo claro/oscuro** (14): clave `tema` en `localStorage` (la misma que Automatismos: el sitio es el mismo) y `data-theme` en `<html>`.
- **Barra de arriba** (11): `<header class="barra">` con `<a class="btn back">` y migas `<nav class="migas" aria-label="Estás en">` (separador `<span class="sep">›</span>`; la última, `<b aria-current="page">`). No usa las clases de Automatismos (`.topbar`, `.tbback`, `.crumbs`).
- **Corriente**: `.flow` con `display:none` hasta que pasa corriente y `animation: run .9s linear infinite` (11); con «reducir movimiento», quieta y `opacity:.8`.
- **Botón grande final** (`.nextbig`, 11): «Siguiente: P1.2 Título →» (las del Tema 2, con su nombre: «Siguiente: Cablear las entradas →»); en la última, «Has llegado al final de … · Volver a las animaciones →».
- **Cortes de ancho** (11): 1100 px (página), 460 px y 340 px.
- **Tests** (los 2): cada pregunta `{n, ans, tema, t, dif, tipo, q, ok, d, j, img, cap, cat}` y, si lleva tabla, `tab`; `dif` `M` o `D`; `tipo` en mayúsculas (`MED`, `TAB`, `SIM`, `PROG`, `TIEM`, `MEM`, `LOGO`, `CAB`…). Title de volver: «Volver al índice (Esc)». Textos fijos, `IMGS`, funciones y corte de 1240 px, como en Automatismos. Último modo en `localStorage`, clave `testModoDom` (los 2).

## Comprobaciones automáticas
- **Antes de publicar**, `comprobar_web.py` (proyecto «Materiales para instituto», `claude/herramientas/`; skill «comprobar-web-de-clase») abre todas las páginas con Chrome en escritorio y en 400 px, en claro y en oscuro. **Errores**: fallos de JavaScript, enlaces rotos (también los que crea la portada), páginas que se salen por la derecha, la tira mal, un archivo que ya no está. **Avisos**: falta el botón de volver, la miga, el modo claro/oscuro o Esc. Con `--antes-git origin/main` dice qué páginas se ven distintas de las publicadas: tienen que ser solo las tocadas.
- **Al subir**, `.github/workflows/enlaces.yml` (lychee) revisa los enlaces de los `.html` de la raíz; un enlace a un archivo que no existe deja ✗ roja en el commit y manda un correo (la web se publica igual). Un PDF enlazado que aún no está subido va en `.lycheeignore` (una línea) hasta que se suba.
- **Cada noche**, el repositorio privado `BernardoTorio/comprobaciones` comprueba las tres webs y abre una incidencia si hay errores o páginas que han cambiado de aspecto.

## Los Word originales: `C:\dev\instituto\originales`
Los PDF salen de un Word, que no se sube a GitHub pero **no se pierde**: está en `C:\dev\instituto\originales` (PC del profesor, fuera de git), común a las tres webs: `automatismos\ domotica\ maquinas\` › `temas\ practicas\ ejercicios\ tests\ examenes\ programacion\ otros\`, con la última versión arriba y todas en `versiones\nombre__AAAA-MM-DD_HHMM.docx`; además `_sin_clasificar\`, `_registro\` (índice, log, `pdf_sin_word.txt`), `reglas.csv` y `LEEME.txt`. Reglas de nombres, en `C:\dev\instituto\originales\CLAUDE.md`.
- **El Word se llama igual que su PDF** (`temas\tema2-automata-programable.docx` → `temas/tema2-automata-programable.pdf`) y lleva la asignatura en el nombre (`…_Automatismos`, `2MT-…`, `…_Maquinas_2MB`); si no, una línea en `reglas.csv`.
- **Para cambiar un PDF publicado se parte de su Word** (la última o una de `versiones\`). Nunca se rehace desde el PDF sin mirar antes ahí; si no está (`_registro\pdf_sin_word.txt`), se avisa al profesor.
- **Todo Word nuevo o cambiado se guarda en su sitio** en cuanto está hecho; antes de escribir encima de la última, si no está ya en `versiones\` con su fecha, se copia allí. Sin acceso a la carpeta, se pide; si no se puede, se deja en esta carpeta o en «Claude outputs».
- La tarea de Windows «Archivo de Word de clase» (23:00 o al encender) guarda en `versiones\` los Word nuevos o cambiados de las tres webs, de «Claude outputs» y de Descargas, y pone arriba la última; no mueve ni borra nada. Para que pase ya: `C:\dev\instituto\originales\archivar_ahora.bat`.

## Cómo se trabaja y cómo se publica
- Los cambios de aspecto y de motor son de **forma** y se hacen sin más. Si un cambio toca lo que se explica o lo que se pregunta, se pregunta antes al profesor.
- Cada cambio se prueba en escritorio y en móvil (400 px), en claro y en oscuro, y después en la web publicada.
- Claude hace él mismo el commit y el push: un commit claro por bloque, a `main`. **No subir nunca zips ni .docx.**
- Con el `.bat`: doble clic en `subir.bat`. Si hay un `domotica*.zip` (aquí o en Descargas) lo descomprime y lo aparta; después hace `git add -A`, commit con fecha, `git pull` y `push`. Recargar con **Ctrl+F5** si se ve la versión vieja.
- **Ojo con `subir.bat`**: solo trae lo de GitHub cuando en la carpeta hay cambios que subir y, si los dos lados han tocado lo mismo, **se queda con lo de la carpeta** (`-X ours`). Por eso, **antes de editar nada en `C:\dev\instituto\domotica`, `git pull`**; si no, un archivo viejo de la carpeta puede deshacer lo publicado.

## Mantenimiento de este archivo
`CLAUDE.md` es **la única fuente de reglas**; `AGENTS.md` (lo carga Antigravity) solo apunta aquí. Se escribe en presente **lo que vale hoy**; cómo se llegó a ello queda en `git log`.

**«cierre web»** (al acabar una sesión en la que se ha tocado algo):
1. `git status`: nada sin subir; ni `.zip`, ni `.docx`, ni copias sueltas (`*-1.html`, PDF que no enlaza nadie). Si hay alguna, se pregunta qué hacer.
2. ¿Decisión nueva del profesor, archivo, animación o test nuevo, o regla que cambia? Se escribe **en su sección**, en presente, **sustituyendo** lo que contradiga, sin fechas. Si va contra la norma o contra lo de siempre, «(lo pidió el profesor)», para que nadie lo «corrija». Si afecta a las tres webs, en las tres.
3. Word nuevos o cambiados, guardados en `C:\dev\instituto\originales`.
4. `comprobar_web.py` sin errores; `AGENTS.md` sigue siendo solo el puntero.
5. Si `CLAUDE.md` pasa de **64 KB** (`wc -c CLAUDE.md`), se avisa: toca «compacta los md».
6. Commit (`CLAUDE.md: …` si solo cambian reglas) y push.

*Si lo hace Antigravity u otro agente:* `comprobar_web.py` no está en el PC (está en el proyecto «Materiales para instituto» de claude.ai, `claude/herramientas/`, y en el repositorio privado `BernardoTorio/comprobaciones`); si no lo tienes, prueba a mano las páginas tocadas (escritorio y 400 px, claro y oscuro: volver, Esc, tira, enlaces) y **avisa de que no se ha pasado**. Si solo tienes abierto este repositorio, **avisa de lo que haya que replicar en las otras webs** (automatismos, domotica, maquinas, RecuperacionAutomatismos, provisional).

**«compacta los md»** (cuando pase de 64 KB o una vez por trimestre):
- **Se quita**: fechas y «desde el…»; cómo era antes; commits de versiones viejas; lo dicho en dos sitios (se deja en el más lógico); detalles que se leen en el código; notas de cosas ya hechas o revisadas.
- **No se toca**: QR y nombres de archivo y de pestañas; criterios de dibujo; material del aula y letras; reglas de cableado, animaciones y tests; redacción y modelo de clase obligatorios; los «(lo pidió el profesor)»; Word originales y cómo se publica.
- Commit aparte que solo toque `CLAUDE.md` («CLAUDE.md: compactado»), con lo quitado resumido en el mensaje (se recupera con `git log -p CLAUDE.md`). Las secciones comunes a las tres webs, igual en las tres.
