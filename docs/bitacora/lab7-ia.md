He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E040

## Entrada 1

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjuntos: P2_Lab7_v1.0_Estudiante.zip y P2_Lab_7_Oracle_Performance_Tuning_v1.0_-_Estudiante.pdf]
Tengo que realizar la siguiente tarea, actuaras como tutor y guia, diciendome lo que debo de hacer y pasandome los comandos que me proporciona la guía. Además, si pide un md sobre el uso de la IA, irás añadiendo automáticamente las consultas que te haga allí.

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (las órdenes que me pasó son las de la propia guía del Lab 7, Parte A; no generó código nuevo)

* **Dónde lo usé (parte, script o pregunta):** Todo el laboratorio, empezando por la Parte A (A.1 a A.6)

* **Propósito (para qué lo necesitaba):** tener un tutor que me ordene los pasos de la guía y me recuerde las órdenes de cada parte mientras trabajo en mi terminal

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me sirvió para organizar el arranque del laboratorio siguiendo el orden de la Parte A de la guía e ir apuntando las consultas en el archivo de declaración de IA.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 2

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de mi terminal de Ubuntu (comprobaciones de python, git, gh, docker y docker ps), sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (solo me indicó órdenes de la guía, Parte A.1, y cómo salir del aviso de unzip con Ctrl+C)

* **Dónde lo usé (parte, script o pregunta):** Parte A.1 (antes de empezar: contenedor oralab-26ai parado)

* **Propósito (para qué lo necesitaba):** entender por qué mi terminal daba tantos «command not found» y qué hacer porque el contenedor salía como Exited (255)

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me ayudó a ver por qué daban error algunas comprobaciones en la terminal, cómo salir del aviso de `unzip` con `Ctrl+C` y qué comprobar al tener el contenedor `oralab-26ai` parado (`Exited (255)`).

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 3

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de mi terminal de las Partes A.1 (unzip y copia del kit) y A.2 (instalar.sh), sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (solo me indicó las órdenes de la guía para las Partes A.3, A.4 y A.5)

* **Dónde lo usé (parte, script o pregunta):** Parte A.2 a A.5

* **Propósito (para qué lo necesitaba):** confirmar que la salida de instalar.sh era correcta y saber los siguientes pasos

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que la descompresión, la copia del kit y la ejecución de `instalar.sh` habían salido bien, y me recordó los comandos de la guía para seguir con A.3, A.4 y A.5.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 4

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de mi terminal de las Partes A.3 (backup-estado.sh lab7-inicio) y A.4 (alumno.sh), sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (solo me indicó las órdenes de la guía para terminar A.4 y hacer A.5)

* **Dónde lo usé (parte, script o pregunta):** Parte A.3 a A.5

* **Propósito (para qué lo necesitaba):** confirmar que la copia lab7-inicio y la cabecera de evidencias eran correctas antes de crear el banco T6

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que tanto la copia de seguridad `lab7-inicio` como la cabecera de evidencias estaban bien generadas antes de pasar a montar el entorno T6.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 5

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
rajaa@Raja:~/oracle-database-lab$ mkdir -p docs/bitacora
cp /mnt/c/Users/Rajaa/Downloads/lab7-ia.md docs/bitacora/lab7-ia.md
head -3 docs/bitacora/lab7-ia.md
ls -d .claude CLAUDE.md AGENTS.md .cursor 2>/dev/null && echo "ATENCIÓN: archivos de agente" || echo "Sin archivos de agente"
cp: cannot stat '/mnt/c/Users/Rajaa/Downloads/lab7-ia.md': No such file or directory
head: cannot open 'docs/bitacora/lab7-ia.md' for reading: No such file or directory
Sin archivos de agente

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (solo órdenes de shell para localizar el archivo descargado: ls y find)

* **Dónde lo usé (parte, script o pregunta):** Parte A.4 (copiar lab7-ia.md al repositorio)

* **Propósito (para qué lo necesitaba):** resolver el error «No such file or directory» al copiar lab7-ia.md desde Descargas

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me dio los comandos `ls` y `find` para buscar dónde había caído el archivo descargado y arreglar el error de ruta al copiarlo a `docs/bitacora`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 6

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
rajaa@Raja:~/oracle-database-lab$ cp "/mnt/c/Users/Rajaa/Downloads/lab7-ia.md" docs/bitacora/lab7-ia.md
head -3 docs/bitacora/lab7-ia.md
He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E040
rajaa@Raja:~/oracle-database-lab$

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (solo me confirmó el paso y me recordó las órdenes de la guía para A.5)

* **Dónde lo usé (parte, script o pregunta):** Parte A.4 y A.5

* **Propósito (para qué lo necesitaba):** confirmar que lab7-ia.md estaba bien copiado en docs/bitacora antes de seguir

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que `lab7-ia.md` ya estaba bien copiado dentro de `docs/bitacora` y me recordó las órdenes de la guía para A.5.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 7

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso --preparar, caso --lista y t6 salud]
t2 : [salida de docker exec -it oralab-26ai sqlplus / as sysdba y ALTER SESSION SET CONTAINER = FREEPDB1, con el prompt «14:47:19 E040 SYS@FREE>»]
t1:

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me explicó la salida de t6 salud y me pasó las órdenes de la guía para la Parte A.6)

* **Dónde lo usé (parte, script o pregunta):** Parte A.5 y A.6

* **Propósito (para qué lo necesitaba):** confirmar que el banco T6 estaba listo y entender por qué t6 salud mostraba esperas con el semáforo en VERDE

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me ayudó a entender por qué `t6 salud` enseñaba esperas normales de fondo estando en VERDE y me pasó los comandos de A.6.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 8

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
Mira, esta parte 2. Actualiza `lab7-ia.md`. Descarga la última versión desde la tarjeta `lab7-ia.md`, borra antes las anteriores de Descargas y cópiala. Si quieres, aprovecha para rellenar los «✏️ PENDIENTE»: quiero hacerla al final de todo para ahorrar el trabajo repetitivo y reiterado

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica

* **Dónde lo usé (parte, script o pregunta):** Parte A.6 (organización de lab7-ia.md)

* **Propósito (para qué lo necesitaba):** decidir si podía actualizar lab7-ia.md una sola vez al final en lugar de en cada commit

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me sirvió para acordar dejar el volcado y relleno final de `lab7-ia.md` para el cierre del laboratorio y no repetir la descarga en cada commit.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 9

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
rajaa@Raja:~/oracle-database-lab$ ESTUDIANTE=$(grep -o 'E[0-9]\{3\}' config/.env); echo "$ESTUDIANTE"
git switch -c perf/N-optimizacion
cp docs/plantillas/lab7-respuestas.md docs/bitacora/lab7-respuestas.md
sed -i "s/E0NN/$ESTUDIANTE/" docs/bitacora/lab7-respuestas.md
grep -q 'scripts/t6/salidas/' .gitignore || echo 'scripts/t6/salidas/' >> .gitignore
git add scripts/ docs/ config/.env.example .gitignore
git status --short | grep -E 'config/\.env$|backups/|salidas/' && echo "¡OJO! algo que no debe ir" || echo "Nada sensible en el commit"
E040
Switched to a new branch 'perf/N-optimizacion'
Nada sensible en el commit

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (solo órdenes de git para renombrar la rama: git branch -m y gh issue list)

* **Dónde lo usé (parte, script o pregunta):** Parte A.6

* **Propósito (para qué lo necesitaba):** corregir el nombre de la rama, que se creó con la letra N en lugar del número del Issue

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me dio `git branch -m` y `gh issue list` para mirar qué número de Issue tenía abierto y corregir el nombre de la rama `perf/N-optimizacion`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 10

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
rajaa@Raja:~/oracle-database-lab$ gh issue list --limit 5

Showing 1 of 1 open issue in antoniorep7/oracle-database-lab

ID   TITLE                                                                           LABELS                      UPDATED
#11  Oracle Performance Tuning: Unit 6 cases, incidents and evidence on oralab-26ai  documentation, performance  about 2 minutes ago

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes de git de la guía con el número de Issue 11)

* **Dónde lo usé (parte, script o pregunta):** Parte A.6

* **Propósito (para qué lo necesitaba):** saber cómo renombrar la rama y hacer el primer commit con el Issue #11

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me recordó los comandos de Git de la guía ya con el número `#11` para renombrar la rama y dejar hecho el primer commit.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 11

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de git branch -m perf/11-optimizacion y del primer commit (e891e4f, 354 archivos), sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes de la guía para C01: caso C01 provocar, entender y diagnosticar, y las consultas «Hazlo a mano» de la guía)

* **Dónde lo usé (parte, script o pregunta):** Parte A.6 (cierre) y Parte B, caso C01

* **Propósito (para qué lo necesitaba):** confirmar el primer commit y empezar C01

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que el primer commit estaba bien hecho en `perf/11-optimizacion` y me pasó las órdenes de la guía para arrancar el caso C01 (`provocar`, `entender`, `diagnosticar` y las consultas a mano).

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 12

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de caso C01 provocar y caso C01 entender pegada en el chat: C01_N1 1 sesión 151 llamadas 7.4 llamadas/s p50 131.4 p95 146.8; C01_N8 8 sesiones 661 llamadas 16.1 llamadas/s p50 343.4 p95 970.6]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me ayudó a leer las cifras y me pasó la orden de la guía caso C01 diagnosticar)

* **Dónde lo usé (parte, script o pregunta):** Parte B, C01 (fases entender y diagnosticar)

* **Propósito (para qué lo necesitaba):** entender cómo leer throughput y p95 antes de diagnosticar

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me ayudó a comparar la subida de llamadas por segundo (de `7,4` a `16,1`) frente al empeoramiento del `p95` (de `146,8` a `970,6` ms) al pasar de 1 a 8 sesiones, y me dio el comando para diagnosticar.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 13

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
No he ejecutado los comandos desde este, porque no me va 14:46:38 E040 SYS@FREE> ALTER SESSION SET CONTAINER = FREEPDB1;
[salida de SQL*Plus en la TERMINAL 2: la consulta de t6.app_log escrita en varias líneas, sin «;» al final, y una línea en blanco que no la ejecuta]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (las consultas son las de la guía, apartado «Hazlo a mano» de C01; solo me explicó cómo ejecutarlas en SQL\*Plus con «;» o «/»)

* **Dónde lo usé (parte, script o pregunta):** Parte B, C01 (Hazlo a mano en la TERMINAL 2)

* **Propósito (para qué lo necesitaba):** entender por qué SQL\*Plus no ejecutaba la consulta que había escrito

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó que en SQL\*Plus si metes una línea en blanco en mitad de una consulta sale del modo edición sin lanzarla, y que hay que poner `;` al final o `/` en una línea nueva para ejecutarla.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 14

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de SQL*Plus en la TERMINAL 2: ORA-00904: "ETIQUETA": invalid identifier en la consulta de t6.app_log; cpu_count = 2; ASH de tienda_web: ON CPU 113, resmgr:cpu quantum 232, log file sync 1]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):**

```
SELECT etq, COUNT(*), PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY ms) AS p95 FROM t6.app_log GROUP BY etq;

```

* **Dónde lo usé (parte, script o pregunta):** Parte B, C01 (Hazlo a mano de la fase entender, TERMINAL 2)

* **Propósito (para qué lo necesitaba):** corregir la consulta de la guía, porque en el kit la columna de T6.APP_LOG se llama ETQ y no ETIQUETA (lo dice 00_preparar.sql)

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Saca las métricas de latencia de las pruebas de C01 usando el nombre real de la columna (`etq` en lugar de `etiqueta`). Línea a línea:

  * `SELECT etq, COUNT(*), PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY ms) AS p95`: muestra cada etiqueta de prueba, cuenta cuántas llamadas tiene (`COUNT(*)`) y saca el tiempo del percentil 95 (`p95`) ordenando las filas de cada grupo por la columna `ms`.

  * `FROM t6.app_log`: lee los registros de la tabla `app_log` del usuario `t6`.

  * `GROUP BY etq;`: agrupa los resultados por cada etiqueta distinta (`C01_N1`, `C01_N8`, etc.).

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/manual/C01_app_log_etq.txt` (salida de SQL\*Plus con contenedor y DBID)

## Entrada 15

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de caso C01 diagnosticar pegada en el chat: CPU_COUNT 2; C01_N1 AAS 1 (19 en CPU, 2 esperando); C01_N8 AAS 7.9 (94 en CPU, 231 esperando); C01_N8 resmgr:cpu quantum 71.1 %, ON CPU 28.9 %. Y la consulta corregida de t6.app_log: C01_N1 151 llamadas p95 146.8; C01_N8 661 llamadas p95 970.552]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me explicó cómo leer el AAS frente a CPU_COUNT y me pasó las órdenes de la guía para solucionar, validar y observar)

* **Dónde lo usé (parte, script o pregunta):** Parte B, C01 (fases diagnosticar a observar)

* **Propósito (para qué lo necesitaba):** interpretar el AAS de 7,9 con 2 CPU y seguir con el caso

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me ayudó a ver que tener un AAS de `7,9` con solo `2` núcleos (`CPU_COUNT`) explica que el `71,1 %` del tiempo se vaya en cola de CPU (`resmgr:cpu quantum`), y me pasó los comandos de `solucionar`, `validar` y `observar`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 16

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
Antes de seguir, las preguntas que vaya a tener que responder, apuntalas en el .md que deba entregar y al final del todo las hago

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica

* **Dónde lo usé (parte, script o pregunta):** Parte H (organización de lab7-respuestas.md)

* **Propósito (para qué lo necesitaba):** tener apuntadas las preguntas y mis cifras de cada caso para responderlas al final; las notas son solo mis datos y las rutas de evidencia, no se entregan y las respuestas las redacto yo

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me sirvió para dejar anotadas las preguntas y mis datos de cada caso y poder redactar todas las respuestas juntas al final.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 17

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C01 diagnosticar, solucionar, t6 base ver C01, validar (3 OK) y observar, sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes de la guía para el commit de la Parte B y el caso C03)

* **Dónde lo usé (parte, script o pregunta):** Parte B (cierre de C01 y commit) y Parte C, C03

* **Propósito (para qué lo necesitaba):** confirmar que C01 estaba completo y pasar a la Parte C

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que el cierre y la validación de C01 (`3 OK`) habían salido bien y me pasó las órdenes de la guía para el commit de la Parte B y el caso C03.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 18

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida pegada en el chat: consultas a mano de C03 en la TERMINAL 2 (758 cursores t6_ficha; una FORCE_MATCHING_SIGNATURE con 734) y caso C03 provocar, entender y diagnosticar (5000 llamadas, 2580 ms, 760 cursores, 5053 hard parses, 89 % analizando, firma con 749 SQL_ID)]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me ayudó a leer las cifras y me pasó las órdenes de la guía para solucionar, validar y observar)

* **Dónde lo usé (parte, script o pregunta):** Parte C, C03

* **Propósito (para qué lo necesitaba):** entender por qué hay menos cursores que llamadas y qué indica la firma

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó que hay menos cursores (`758`) que llamadas (`5000`) porque la shared pool va expulsando cursores antiguos según entran nuevos, y que `FORCE_MATCHING_SIGNATURE` (`734` / `749` `SQL_ID`) demuestra que es la misma consulta con distintos literales; además me dio los comandos siguientes de C03.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 19

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
Si no me equivoco no hice commit

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes git de la guía para el commit de la Parte B)

* **Dónde lo usé (parte, script o pregunta):** Parte B (commit)

* **Propósito (para qué lo necesitaba):** hacer el commit de la Parte B que me había saltado

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me pasó los comandos de Git de la guía para hacer el commit de la Parte B que me había dejado pendiente antes de seguir con C03.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 20

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de git status --short y git add de las evidencias de C01 pegada en el chat: C01 y t6-base en «A», C03 en «??»]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (orden git commit de la guía)

* **Dónde lo usé (parte, script o pregunta):** Parte B (commit)

* **Propósito (para qué lo necesitaba):** comprobar que solo iban las evidencias de C01 antes del commit

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó en `git status --short` que solo estaban añadidas las evidencias de C01 (y `t6-base`) dejando fuera las de C03, y me dio el comando de `git commit`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 21

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de caso C03 solucionar, validar (3 OK) y observar pegada en el chat: LITERAL 2580 ms 5053 hard parses; FORCE 180 ms 28; BIND 140 ms 28; cursor bba34k3qhx6j7 con :"SYS_B_0"]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me ayudó a leer las cifras y me pasó las órdenes de la guía para C04)

* **Dónde lo usé (parte, script o pregunta):** Parte C, C03 (cierre) y C04

* **Propósito (para qué lo necesitaba):** entender la diferencia entre BIND y FORCE con mis números y seguir con C04

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me ayudó a comparar los tiempos y hard parses (`LITERAL` `2580 ms` y `5053` hard parses frente a `FORCE` `180 ms` y `BIND` `140 ms` con `28` hard parses, viendo `:"SYS_B_0"` en el cursor `bba34k3qhx6j7`) y me pasó las órdenes para C04.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 22

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de caso C04 provocar y entender pegada en el chat: creación del disparador T6.C04_LEGADO; LEGADO 1000000 filas, 2800 ms, 5456 bloques en TEMP (42,6 MB), política MANUAL]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me ayudó a leer la salida y me pasó la orden de la guía caso C04 diagnosticar)

* **Dónde lo usé (parte, script o pregunta):** Parte C, C04 (fases provocar a diagnosticar)

* **Propósito (para qué lo necesitaba):** entender qué hace el disparador de LOGON antes de diagnosticar

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó que el disparador `T6.C04_LEGADO` fuerza la política `MANUAL` al iniciar sesión y provoca que ordenar `1 000 000` filas tarde `2800 ms` y tire `5456` bloques (`42,6 MB`) a `TEMP`; luego me dio el comando para diagnosticar.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 23

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida pegada en el chat: consulta a mano de DBA_TRIGGERS (T6.C04_LEGADO LOGON ENABLED) y caso C04 diagnosticar (SORT 48 MB óptimo, 1016 KB usados, 1 PASS, 43 MB TEMP, MANUAL; aggregate PGA target parameter 0, global memory bound 100)]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me explicó la salida, me dio dos órdenes de formato de SQL\*Plus, SET LINESIZE y COLUMN ... FORMAT, y las órdenes de la guía para solucionar, validar y observar)

* **Dónde lo usé (parte, script o pregunta):** Parte C, C04 (diagnosticar a observar)

* **Propósito (para qué lo necesitaba):** entender 1 PASS, el global memory bound y por qué el disparador limita la memoria

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó por qué al usar solo `1016 KB` en memoria frente a los `48 MB` óptimos el `SORT` pasa a `1 PASS` escribiendo `43 MB` en `TEMP`, me dio `SET LINESIZE` y `COLUMN ... FORMAT` para leer mejor SQL\*Plus y me pasó los siguientes comandos de C04.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 24

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida pegada en el chat: las órdenes SET LINESIZE/COLUMN en SQL*Plus y caso C04 solucionar, validar (4 OK) y observar: LEGADO 2800 ms 5456 bloques TEMP; AUTO_COMPLETO 750 ms 0; AUTO_TOP100 70 ms 0; completo 1 PASS frente a OPTIMAL]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes git de la guía para el commit de la Parte C y órdenes de la guía para C07)

* **Dónde lo usé (parte, script o pregunta):** Parte C (cierre de C04 y commit) y Parte D, C07

* **Propósito (para qué lo necesitaba):** confirmar C04 y pasar a la Parte D

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me ayudó a leer la mejora en C04 (de `2800 ms` y `5456` bloques en `TEMP` en `1 PASS` a `750 ms` y `70 ms` con `0` bloques en `TEMP` en `OPTIMAL`) y me dio los comandos para el commit de la Parte C y el inicio de C07.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 25

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida del commit de la Parte C (4494887) y de git log --oneline -4 pegada en el chat]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica

* **Dónde lo usé (parte, script o pregunta):** Parte C (commit) y Parte D, C07

* **Propósito (para qué lo necesitaba):** confirmar que el historial tenía un commit por parte antes de seguir

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó en `git log --oneline -4` que el historial tenía bien registrado el commit de la Parte C (`4494887`) antes de empezar la Parte D.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 26

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C07 provocar, entender y diagnosticar, sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me explicó el plan real, el aviso «Hint Report: Syntax error» y me pasó las órdenes de la guía para solucionar, validar y observar)

* **Dónde lo usé (parte, script o pregunta):** Parte D, C07

* **Propósito (para qué lo necesitaba):** entender Peeked Binds, el filtro TO_NUMBER sobre la columna y por qué EXPLAIN PLAN no lo ve

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó por qué `TO_NUMBER` sobre la columna anula el índice, cómo funciona el Peeked Binds en el plan real frente a `EXPLAIN PLAN` y por qué salía `Hint Report: Syntax error`; además me pasó los siguientes comandos de C07.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 27

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C07 solucionar, validar (3 OK) y observar, sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me ayudó a leer la salida y me pasó las órdenes de la guía para C08)

* **Dónde lo usé (parte, script o pregunta):** Parte D, C07 (cierre) y C08

* **Propósito (para qué lo necesitaba):** confirmar C07 y entender el ejemplo de las fechas (INTERNAL_FUNCTION)

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó el cierre de C07 (`3 OK`), me explicó la conversión implícita `INTERNAL_FUNCTION` en las fechas y me dio los comandos para arrancar C08.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 28

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C08 provocar, entender y diagnosticar, sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me explicó cómo leer el plan de dentro afuera con E-Rows × Starts frente a A-Rows y me pasó las órdenes de la guía para solucionar, validar y observar)

* **Dónde lo usé (parte, script o pregunta):** Parte D, C08

* **Propósito (para qué lo necesitaba):** practicar la técnica E-Rows × Starts frente a A-Rows con mi plan

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me ayudó a leer el plan de ejecución de dentro hacia fuera comparando `E-Rows × Starts` con `A-Rows` para detectar la mala estimación de filas en C08, y me pasó las órdenes para solucionar, validar y observar.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 29

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C08 solucionar, validar (3 OK) y observar, sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes git de la guía para el commit de la Parte D y órdenes de la guía para C12)

* **Dónde lo usé (parte, script o pregunta):** Parte D (cierre de C08 y commit) y Parte E, C12

* **Propósito (para qué lo necesitaba):** entender por qué el grupo de columnas da 2000 combinaciones y la nueva estimación de 50

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó cómo las estadísticas extendidas del grupo de columnas detectan las `2000` combinaciones reales y ajustan la estimación a `50` filas, y me dio las órdenes para el commit de la Parte D y el inicio de C12.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 30

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C12 diagnosticar y t6 estad CARRITO, sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me ayudó a leer el plan y t6 estad, y me pidió comprobar con ls y git log que existían las evidencias de provocar y entender)

* **Dónde lo usé (parte, script o pregunta):** Parte E, C12

* **Propósito (para qué lo necesitaba):** entender STALE_STATS, DBA_TAB_MODIFICATIONS y el plan de bucles anidados con 200 000 filas

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó cómo `STALE_STATS` y los cambios pendientes en `DBA_TAB_MODIFICATIONS` llevan al optimizador a elegir Nested Loops para `200 000` filas, y me dijo que comprobara con `ls` y `git log` las evidencias previas de C12.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 31

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de ls de las evidencias de C12 y de git log --oneline -3 (2a08c48 Part D) pegada en el chat]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes de shell y git para comprobar qué evidencias entraron en el commit de la Parte D: git show --stat, cat)

* **Dónde lo usé (parte, script o pregunta):** Parte D (commit) y Parte E, C12

* **Propósito (para qué lo necesitaba):** confirmar que tenía todas las evidencias de C12 y el commit de la Parte D

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me dio `git show --stat` y `cat` para revisar qué archivos se habían guardado en el commit `2a08c48` de la Parte D y comprobar las evidencias de C12.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 32

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida pegada en el chat: git show --stat HEAD | grep -c C12 → 0; final de las evidencias C12_provocar (146 ms, 212618 lecturas lógicas) y C12_entender (100 según estadísticas, 200100 de verdad)]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes de la guía: caso C12 solucionar, validar y observar)

* **Dónde lo usé (parte, script o pregunta):** Parte E, C12

* **Propósito (para qué lo necesitaba):** confirmar que el commit de la Parte D no incluía C12 y apuntar mis cifras de provocar y entender

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que en el commit de la Parte D no se había colado nada de C12 (`0`) y me pasó las órdenes de la guía para `solucionar`, `validar` y `observar` en C12.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 33

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C12 solucionar, validar (3 OK) y observar, sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me ayudó a leer el plan nuevo y las ventanas de mantenimiento, y me pasó las órdenes de la guía para C13)

* **Dónde lo usé (parte, script o pregunta):** Parte E, C12 (cierre) y C13

* **Propósito (para qué lo necesitaba):** entender por qué la tarea automática llega tarde y pasar a C13

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó el cambio a Hash Join al actualizar estadísticas y por qué las ventanas automáticas de mantenimiento no llegan a tiempo tras cargas bruscas; además me pasó las órdenes de C13.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 34

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de caso C13 provocar, entender y diagnosticar pegada en el chat: 135277 filas a E; estimadas 250000, reales 185277; STALE YES, ESTADO sin histograma, PUBLISH TRUE]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me explicó la salida y me pasó las órdenes de la guía para solucionar, validar y observar)

* **Dónde lo usé (parte, script o pregunta):** Parte E, C13

* **Propósito (para qué lo necesitaba):** entender por qué sin histograma se estiman 250 000 y qué significa PUBLISH = TRUE

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó que sin histograma en `ESTADO` Oracle reparte las filas por igual (`250 000` estimadas frente a `185 277` reales) y que `PUBLISH = TRUE` hace que las estadísticas se publiquen directamente sin probarlas antes como pendientes; luego me dio las órdenes siguientes de C13.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 35

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C13 solucionar, validar y observar: estimación 50000 (reales 50000) en lugar de 185277, y ORA-00942 sobre T6.C13_CAMBIO en observar]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me explicó, leyendo los scripts del kit, por qué faltaba T6.C13_CAMBIO, y me pasó órdenes para comprobarlo y repetir el caso: ls y caso C13 de provocar a observar)

* **Dónde lo usé (parte, script o pregunta):** Parte E, C13

* **Propósito (para qué lo necesitaba):** entender una salida incoherente de C13 y repetir el caso con datos coherentes

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó por qué salió `ORA-00942` al faltar `T6.C13_CAMBIO` y por qué la estimación había cambiado a `50000`, dándome los comandos para comprobar las evidencias y repetir C13 completo.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 36

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de ls de las evidencias de C13 pegada en el chat: solucionar, validar y observar aparecen dos veces, a las 15:36:07-10 y a las 15:36:15-18]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes cat y grep para leer las evidencias de la primera pasada)

* **Dónde lo usé (parte, script o pregunta):** Parte E, C13

* **Propósito (para qué lo necesitaba):** entender que el problema fue ejecutar dos veces solucionar, validar y observar, y decidir si había que repetir el caso

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me ayudó a ver en las marcas de hora que había lanzado dos veces seguidas `solucionar`, `validar` y `observar`, y me dio `cat` y `grep` para revisar los archivos de la primera pasada.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 37

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de los grep sobre las evidencias de la primera pasada de C13 pegada en el chat: ESTIMADAS_CON_PENDIENTES 185277; validar 4 OK con 185277; el grep de observar no devolvió nada]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (orden tail para ver el final de la evidencia de observar)

* **Dónde lo usé (parte, script o pregunta):** Parte E, C13

* **Propósito (para qué lo necesitaba):** apuntar mis cifras de C13 y revisar la evidencia de observar

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me sirvió para comprobar los datos buenos de la primera pasada (`185277` estimadas con estadísticas pendientes y `4 OK`) y me dio `tail` para mirar por qué `observar` no devolvía nada.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 38

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C14 provocar, entender y diagnosticar, y tail de la evidencia 20261206T153610Z_C13_observar.txt (solo la cabecera), sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me explicó el diagnóstico de C14 y que la verificación final solo mira la última evidencia de cada fase; me pasó las órdenes de la guía para terminar C14 y repetir C13)

* **Dónde lo usé (parte, script o pregunta):** Parte E, C13 y C14

* **Propósito (para qué lo necesitaba):** decidir qué hacer con la evidencia vacía de C13 observar y entender el diagnóstico de C14

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó el diagnóstico de C14 y me aclaró que el script de verificación coge el último archivo de cada fase, así que había que volver a lanzar C13 limpio para que `observar` quedara bien guardado.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 39

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C14 solucionar, validar (3 OK) y observar, y de la repetición completa de C13 hasta el inicio de observar, sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (orden tail para ver la evidencia de C13 observar y órdenes git de la guía para el commit de la Parte E)

* **Dónde lo usé (parte, script o pregunta):** Parte E, C13 y C14 (cierre y commit)

* **Propósito (para qué lo necesitaba):** confirmar C14 y la repetición de C13 antes del commit de la Parte E

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó el cierre de C14 (`3 OK`) y me dio `tail` para revisar el final de `C13_observar` junto con los comandos de Git para el commit de la Parte E.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 40

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de tail -25 de la última evidencia de C13 observar pegada en el chat: 135277 rows updated, Table dropped, sin errores]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (orden grep para confirmar ORA-20005, git commit de la guía y órdenes de la guía para C17)

* **Dónde lo usé (parte, script o pregunta):** Parte E (commit) y Parte F, C17

* **Propósito (para qué lo necesitaba):** confirmar que la repetición de C13 terminó bien y empezar C17

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que la limpieza final de C13 había ido sin errores, me dio `grep` para comprobar el bloqueo `ORA-20005` y me pasó las órdenes para el commit de la Parte E y el caso C17.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 41

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
grep -c 'ORA-20005' "$(ls -t docs/bitacora/lab7/evidencia/casos/*C13_observar* | head -1)"

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica

* **Dónde lo usé (parte, script o pregunta):** Parte E, C13

* **Propósito (para qué lo necesitaba):** saber qué resultado debía dar la comprobación de ORA-20005

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que ese comando debía devolver un número mayor que cero para demostrar que el bloqueo de estadísticas (`ORA-20005`) había saltado durante `observar`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 42

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
era 4

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (git commit de la guía para la Parte E y órdenes de la guía para C17)

* **Dónde lo usé (parte, script o pregunta):** Parte E (commit) y Parte F, C17

* **Propósito (para qué lo necesitaba):** confirmar que el resultado 4 era correcto antes de hacer el commit

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que el `4` estaba bien y me pasó los comandos de Git para cerrar la Parte E con su commit y pasar a C17.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 43

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C17 provocar («Uso: t6 base registrar ETIQUETA SQL_ID [caso]»), entender, t6 awr lista y diagnosticar («cannot fetch plan for SQL_ID: 5qgz1p0cut7mx»), sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (leyendo provocar.sh y diagnosticar.sh del kit me explicó que no encontraron el cursor de la V1 en V\$SQL; me indicó las herramientas del kit t6 top, t6 base registrar y t6 plan con el SQL_ID que da AWR)

* **Dónde lo usé (parte, script o pregunta):** Parte F, C17 (provocar y diagnosticar)

* **Propósito (para qué lo necesitaba):** registrar la línea base ANTES y obtener el plan real de la V1, que el kit no había podido sacar

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó por qué `provocar.sh` y `diagnosticar.sh` no habían pillado el cursor de la V1 en memoria y me dio los comandos `t6 top`, `t6 base registrar` y `t6 plan` para sacar el plan y registrar la línea base `ANTES`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 44

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de t6 top 5 elapsed t6_cp pegada en el chat: 0dbx7196jdajy aparece con 0 ejecuciones y sin ms ni gets por ejecución]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes de la guía: repetir caso C17 provocar, t6 base ver C17, entender y diagnosticar)

* **Dónde lo usé (parte, script o pregunta):** Parte F, C17

* **Propósito (para qué lo necesitaba):** entender por qué el cursor de la V1 tenía 0 ejecuciones y decidir si repetir provocar

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó que al salir `0` ejecuciones en `t6 top` el cursor se había invalidado o envejecido antes de medirlo, y me pasó los comandos para repetir `provocar`, comprobar `t6 base ver C17`, `entender` y `diagnosticar`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 45

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la segunda ejecución de caso C17 provocar, t6 base ver C17, entender y diagnosticar, sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes de la guía: caso C17 solucionar, validar y observar)

* **Dónde lo usé (parte, script o pregunta):** Parte F, C17

* **Propósito (para qué lo necesitaba):** confirmar que la línea base ANTES y el plan real ya salían bien y seguir con el caso

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que tras repetir `provocar` la línea base `ANTES` y el plan real ya estaban bien registrados, y me dio los comandos para `solucionar`, `validar` y `observar` en C17.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 46

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C17 provocar a observar (validar con 5 OK), sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes de la guía para C18)

* **Dónde lo usé (parte, script o pregunta):** Parte F, C17 (cierre) y C18

* **Propósito (para qué lo necesitaba):** confirmar el cierre de C17 y empezar C18

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó el cierre de C17 con `5 OK` en la validación y me pasó las órdenes de la guía para iniciar el caso C18.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 47

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C18 provocar, entender y diagnosticar, sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me explicó la regresión de plan y me pasó las órdenes de la guía para solucionar, validar y observar)

* **Dónde lo usé (parte, script o pregunta):** Parte F, C18

* **Propósito (para qué lo necesitaba):** entender por qué el mismo SQL_ID cambió de plan y cómo lo recupera SPM desde AWR

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó cómo la misma consulta (`SQL_ID`) sufrió una regresión a un plan peor y cómo SPM permite cargar el plan bueno anterior desde AWR; luego me dio las órdenes siguientes de C18.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 48

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de caso C18 solucionar, validar (4 OK) y observar, sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (git commit de la guía para la Parte F y órdenes de la guía para la Parte G: incidente --lista y --mios)

* **Dónde lo usé (parte, script o pregunta):** Parte F (cierre de C18 y commit) y Parte G

* **Propósito (para qué lo necesitaba):** entender el resultado de la evolución de SPM y pasar a los incidentes

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me ayudó a revisar cómo la evolución de SPM aceptó el plan bueno en C18 (`4 OK`) y me pasó los comandos para hacer el commit de la Parte F y listar mis incidentes de la Parte G.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 49

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de incidente --lista e incidente --mios pegada en el chat: mis incidentes son INC-607, INC-609 e INC-612]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes del kit: incidente INC-607 romper y pistas, t6 spm lista y t6 plan; el arreglo no me lo dio)

* **Dónde lo usé (parte, script o pregunta):** Parte G, INC-607

* **Propósito (para qué lo necesitaba):** saber por dónde empezar mis incidentes y con qué herramientas diagnosticar

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me recordó los comandos del kit (`incidente INC-607 romper`, `pistas`, `t6 spm lista` y `t6 plan`) para provocar y empezar a investigar el primer incidente.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 50

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con la salida de incidente INC-607 romper y pistas, t6 spm lista inc607 (línea base FIXED = YES) y t6 top / t6 plan SQL_ID («SQL_ID cannot be found»), sin texto adicional]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me explicó que en t6 plan hay que poner el SQL_ID real y cómo conseguirlo con incidente INC-607 verificar y t6 top; el arreglo no me lo dio)

* **Dónde lo usé (parte, script o pregunta):** Parte G, INC-607

* **Propósito (para qué lo necesitaba):** sacar el plan real del historial y entender qué significa FIXED = YES

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me explicó que `FIXED = YES` obliga a Oracle a usar esa línea base aunque sea mala, y me indicó que debía lanzar `incidente INC-607 verificar` y `t6 top` para sacar el `SQL_ID` real de la consulta y pasárselo a `t6 plan`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 51

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de incidente INC-607 verificar (3 FALLO), t6 top 5 elapsed inc607_historial (SQL_ID 1d7bj2bmw7j1c, plan 2571571058, 5631 gets) y t6 plan 1a2b3c4d5e6f7 («cannot be found») pegada en el chat]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me indicó que 1a2b3c4d5e6f7 era un ejemplo y que debía usar mi SQL_ID 1d7bj2bmw7j1c con t6 plan)

* **Dónde lo usé (parte, script o pregunta):** Parte G, INC-607

* **Propósito (para qué lo necesitaba):** obtener el plan real del historial para confirmar la causa

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me aclaró que `1a2b3c4d5e6f7` era solo el ejemplo de la ayuda y que debía pasarle a `t6 plan` mi `SQL_ID` real (`1d7bj2bmw7j1c`).

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 52

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de t6 plan 1d7bj2bmw7j1c pegada en el chat: plan 2571571058, BASELINE SQL_PLAN_6jv11k80dz3z995a18d93, TABLE ACCESS FULL, E-Rows 10, filter("P"."ID_CLIENTE"=:C)]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me ayudó a leer el plan con preguntas; el arreglo no me lo dio)

* **Dónde lo usé (parte, script o pregunta):** Parte G, INC-607

* **Propósito (para qué lo necesitaba):** relacionar el plan real con la línea base fijada y formular la causa raíz

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me ayudó a confirmar en la salida de `t6 plan` que la consulta estaba usando la baseline `SQL_PLAN_6jv11k80dz3z995a18d93` y haciendo un `TABLE ACCESS FULL` en lugar de usar el índice por `ID_CLIENTE`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 53

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
Todo lo que sea responder preguntas etc o llenar bitacoras lo dejare para el final, continuemos

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me remitió a la sección «Marcha atrás» del runbook RB-4 del kit, que da la orden t6 spm quitar HANDLE, y a incidente INC-607 verificar)

* **Dónde lo usé (parte, script o pregunta):** Parte G, INC-607 (arreglo y verificación)

* **Propósito (para qué lo necesitaba):** seguir con el arreglo y dejar las respuestas para el final

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me envió al apartado «Marcha atrás» del runbook RB-4 del kit para quitar la línea base fijada con `t6 spm quitar` y luego comprobar el arreglo con `incidente INC-607 verificar`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 54

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de t6 spm quitar SQL_68ec219200df8fe9, t6 spm lista inc607 e incidente INC-607 verificar (4 OK, 14 lecturas) pegada en el chat]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes del kit para INC-609: incidente romper, pistas y verificar, t6 memoria, t6 sesiones; me remitió a la consulta de DBA_TRIGGERS de la guía, C04)

* **Dónde lo usé (parte, script o pregunta):** Parte G, INC-607 (cierre) e INC-609

* **Propósito (para qué lo necesitaba):** confirmar INC-607 y empezar INC-609

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que tras quitar la baseline `INC-607` pasaba a `4 OK` (`14` lecturas) y me pasó los comandos para provocar y diagnosticar `INC-609` revisando memoria, sesiones y `DBA_TRIGGERS`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 55

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con INC-607 completo, incidente INC-609 romper, pistas y verificar (3 FALLO), t6 memoria y t6 sesiones; y en el chat la consulta de DBA_TRIGGERS de la TERMINAL 2 con T6.TRG_SESION_APLICACION LOGON ENABLED]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me remitió a las órdenes que ya vi en C04: la consulta de TRIGGER_BODY de diagnosticar y el DROP TRIGGER de solucionar, aplicadas a mi disparador)

* **Dónde lo usé (parte, script o pregunta):** Parte G, INC-609

* **Propósito (para qué lo necesitaba):** leer t6 memoria y confirmar que la causa era un disparador de logon como en C04

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me ayudó a relacionar el fallo de memoria en `INC-609` con el trigger de logon `T6.TRG_SESION_APLICACION` que salía activo en `DBA_TRIGGERS`, recordándome los pasos de C04 para inspeccionarlo y borrarlo.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 56

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida pegada en el chat: TRIGGER_BODY de T6.TRG_SESION_APLICACION cortado tras el comentario, e incidente INC-609 verificar todavía con 3 FALLO]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):**

```
SET LONG 2000
DROP TRIGGER t6.trg_sesion_aplicacion;

```

* **Dónde lo usé (parte, script o pregunta):** Parte G, INC-609 (TERMINAL 2)

* **Propósito (para qué lo necesitaba):** ver el cuerpo completo del disparador (la columna es LONG y SQL\*Plus solo mostraba 80 caracteres) y aplicar el arreglo, igual que hizo C04 solucionar con t6.c04_legado

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Sirve para leer entero el código del trigger y eliminarlo. Línea a línea:

  * `SET LONG 2000`: amplía hasta 2000 caracteres lo que enseña SQL\*Plus de las columnas de tipo `LONG` (como `TRIGGER_BODY`), porque por defecto las corta a 80 y solo se veía el comentario inicial.

  * `DROP TRIGGER t6.trg_sesion_aplicacion;`: borra el disparador de logon `trg_sesion_aplicacion` del esquema `t6` para que deje de cambiar la gestión de memoria de las sesiones a manual al conectarse.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/incidentes/20261206T160831Z_INC-609_verificar.txt (4 OK tras el DROP TRIGGER)

## Entrada 57

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida pegada en el chat: TRIGGER_BODY completo de T6.TRG_SESION_APLICACION, DROP TRIGGER t6.trg_sesion_aplicacion (Trigger dropped) e incidente INC-609 verificar con 4 OK]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (órdenes del kit para INC-612: incidente romper, pistas y verificar, t6 top 5 cpu, t6 plan, t6 indices CLIENTE)

* **Dónde lo usé (parte, script o pregunta):** Parte G, INC-609 (cierre) e INC-612

* **Propósito (para qué lo necesitaba):** confirmar INC-609 y empezar el último incidente

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó el cierre de `INC-609` (`4 OK`) y me dio los comandos del kit para provocar y diagnosticar `INC-612` (`t6 top`, `t6 plan` y `t6 indices CLIENTE`).

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 58

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Adjunto: attachment.txt con incidente INC-612 romper, pistas y verificar (3 FALLO), t6 top 5 cpu, t6 indices CLIENTE y el error de bash al escribir t6 plan <SQL_ID_de_la_fila_UPPER> literalmente]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):**

```
CREATE INDEX t6.ix_t6_cli_email_up ON t6.cliente (UPPER(email)) INVISIBLE ONLINE TABLESPACE tbs_t6;
ALTER SESSION SET optimizer_use_invisible_indexes = TRUE;
SELECT /*+ GATHER_PLAN_STATISTICS */ MAX(id_cliente) FROM t6.cliente WHERE UPPER(email) = UPPER('Cliente33440@TiendaSur.es');
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(format => 'ALLSTATS LAST'));
ALTER SESSION SET optimizer_use_invisible_indexes = FALSE;
ALTER INDEX t6.ix_t6_cli_email_up VISIBLE;

```

* **Dónde lo usé (parte, script o pregunta):** Parte G, INC-612 (TERMINAL 2), siguiendo el runbook RB-3 «Crear» y el caso C14

* **Propósito (para qué lo necesitaba):** recrear con red el índice basado en función que se borró: invisible, probarlo solo en mi sesión y publicarlo

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Como la consulta filtra por `UPPER(email)`, un índice normal sobre `email` no le vale a Oracle porque aplica una función sobre la columna; por eso hay que crear un índice basado en función (`UPPER(email)`). Línea a línea:

  * `CREATE INDEX t6.ix_t6_cli_email_up ON t6.cliente (UPPER(email)) INVISIBLE ONLINE TABLESPACE tbs_t6;`: crea el índice sobre `UPPER(email)` en el tablespace `tbs_t6`, en modo `ONLINE` para no bloquear la tabla y `INVISIBLE` para que ninguna otra sesión lo use todavía.

  * `ALTER SESSION SET optimizer_use_invisible_indexes = TRUE;`: activa en mi sesión el uso de índices invisibles para poder probarlo antes de hacerlo público.

  * `SELECT /*+ GATHER_PLAN_STATISTICS */ MAX(id_cliente) FROM t6.cliente WHERE UPPER(email) = UPPER('Cliente33440@TiendaSur.es');`: lanza la consulta de prueba recogiendo estadísticas reales de ejecución.

  * `SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(format => 'ALLSTATS LAST'));`: saca el plan real de la última ejecución para comprobar que ya entra por `INDEX RANGE SCAN` usando el índice nuevo.

  * `ALTER SESSION SET optimizer_use_invisible_indexes = FALSE;`: deja mi sesión como estaba al principio.

  * `ALTER INDEX t6.ix_t6_cli_email_up VISIBLE;`: hace visible el índice para toda la base de datos una vez comprobado que funciona bien.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/incidentes/20261206T161159Z_INC-612_verificar.txt (4 OK tras crear y publicar el índice)

## Entrada 59

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida de t6 plan dfpgxj3vfd8n4 pegada en el chat: dos hijos con plan 3573292831, TABLE ACCESS FULL de CLIENTE, 1425 buffers, filter(UPPER("EMAIL")=...), E-Rows 1000 y 1]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me explicó el plan y los dos hijos; las órdenes del arreglo son las de la entrada 58)

* **Dónde lo usé (parte, script o pregunta):** Parte G, INC-612

* **Propósito (para qué lo necesitaba):** confirmar la causa en el plan real antes de crear el índice

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me ayudó a confirmar en `t6 plan` que la consulta hacía un `TABLE ACCESS FULL` sobre `CLIENTE` (`1425` buffers) por el predicado `UPPER("EMAIL")` antes de crear el índice basado en función.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 60

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida pegada en el chat: el arreglo de INC-612 en la TERMINAL 2 (CREATE INDEX ... INVISIBLE, prueba con optimizer_use_invisible_indexes, plan con INDEX RANGE SCAN de IX_T6_CLI_EMAIL_UP, ALTER INDEX ... VISIBLE) e incidente INC-612 verificar con 4 OK]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):**

```
sed -i 's/^\(## Parte G · Incidente 1 · \)INC-6NN/\1INC-607/; s/^\(## Parte G · Incidente 2 · \)INC-6NN/\1INC-609/; s/^\(## Parte G · Incidente 3 · \)INC-6NN/\1INC-612/' docs/bitacora/lab7-respuestas.md

```

* **Dónde lo usé (parte, script o pregunta):** Parte G (commit) y Parte H (títulos de los incidentes en lab7-respuestas.md y verificación final)

* **Propósito (para qué lo necesitaba):** poner el número de mis incidentes en los títulos de la plantilla, que la verificación final exige, y preparar la entrega

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Edita directamente el archivo `docs/bitacora/lab7-respuestas.md` (`sed -i`) aplicando tres sustituciones seguidas separadas por `;` para cambiar los títulos genéricos `INC-6NN` de la plantilla por los tres incidentes que me tocaron (`INC-607`, `INC-609` e `INC-612`). En cada sustitución, `\(## Parte G · Incidente X · \)` guarda el principio de la línea en un grupo y `\1` lo vuelve a escribir tal cual delante del código real de cada incidente.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica (orden de shell; el cambio queda guardado en `docs/bitacora/lab7-respuestas.md` en el commit final de la Parte H)

## Entrada 61

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
rajaa@Raja:~/oracle-database-lab$ sed -i 's/^\(## Parte G · Incidente 1 · \)INC-6NN/\1INC-607/; s/^\(## Parte G · Incidente 2 · \)INC-6NN/\1INC-609/; s/^\(## Parte G · Incidente 3 · \)INC-6NN/\1INC-612/' docs/bitacora/lab7-respuestas.md
grep -n 'Incidente' docs/bitacora/lab7-respuestas.md
53:## Parte G · Incidente 1 · INC-607
61:## Parte G · Incidente 2 · INC-609
69:## Parte G · Incidente 3 · INC-612

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica

* **Dónde lo usé (parte, script o pregunta):** Parte H

* **Propósito (para qué lo necesitaba):** confirmar los títulos de mis incidentes y saber qué me quedaba para entregar

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que los tres encabezados (`INC-607`, `INC-609` e `INC-612`) ya estaban bien puestos en `lab7-respuestas.md` y me resumió los pasos pendientes para cerrar la Parte H.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 62

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
ya hice el commit ultimo, pero estos no git add docs/bitacora/lab7* docs/bitacora/lab7/
git commit -m "docs(perf): Lab 7 answers and final verification

Closes #11"
git push -u origin perf/11-optimizacion
En GitHub: Compare & pull request contra `main`, asigna un revisor y fusiona con merge commit. Después:
bash

git switch main && git pull
git tag lab7-final && git push --tags

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (orden de los pasos finales de la guía, Parte H)

* **Dónde lo usé (parte, script o pregunta):** Parte H (entrega)

* **Propósito (para qué lo necesitaba):** saber en qué momento hacer el último commit, el push, el PR y la etiqueta

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me aclaró el orden exacto del cierre: primero completar `lab7-respuestas.md`, `lab7-ia.md` y la verificación final, y ya al final hacer el commit de cierre, el `push`, el Pull Request en GitHub y la etiqueta `lab7-final`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 63

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
bash scripts/lab7/09-verificacion-final.sh | tee docs/bitacora/lab7/evidencia/09-verificacion-final.txt

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica

* **Dónde lo usé (parte, script o pregunta):** Parte H (verificación final)

* **Propósito (para qué lo necesitaba):** saber si podía lanzar ya la verificación final como comprobación previa

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que podía lanzarlo ya como prueba para detectar posibles fallos antes de terminar, sabiendo que tendría que repetirlo al final cuando estuvieran listos `lab7-respuestas.md` y `lab7-ia.md`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 64

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida pegada en el chat: cp de lab7-ia.md (grep PENDIENTE = 4) y verificación final con 1 FALLO: «hay archivos de la base o trazas en Git»]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):**

```
git ls-files | grep -E '^backups/|\.(ora|dbf|ctl|arc|bkp|trc|prf)$'

```

* **Dónde lo usé (parte, script o pregunta):** Parte H (verificación final)

* **Propósito (para qué lo necesitaba):** localizar qué archivo versionado provoca el FALLO; el filtro es el mismo que usa 09-verificacion-final.sh

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Lista todos los archivos que están seguidos por Git en el repositorio (`git ls-files`) y filtra esa lista con `grep -E` para encontrar cualquier ruta dentro de `backups/` o archivos acabados en `.ora`, `.dbf`, `.ctl`, `.arc`, `.bkp`, `.trc` o `.prf`, que son los que hacen saltar el fallo en `09-verificacion-final.sh`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica (orden de Git sobre el repositorio; los cuatro `.ora` detectados se renombran en el commit `cdc5756`)

## Entrada 65

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida pegada en el chat: git ls-files muestra cuatro .ora de evidencia de los Labs 4 y 6 (initFREE_lab4.ora, initFREE_lab4_memoria.ora, 20261125T175427Z_02-init_desde_memoria.ora, 20261125T175427Z_02-init_desde_spfile.ora); en Descargas solo hay un lab7-ia.md]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):**

```
for f in $(git ls-files | grep -E '^docs/bitacora/lab[46]/evidencia/config/.*\.ora$'); do git mv "$f" "$f.txt"; done
git status --short

```

* **Dónde lo usé (parte, script o pregunta):** Parte H (FALLO «hay archivos de la base o trazas en Git» de la verificación final)

* **Propósito (para qué lo necesitaba):** que la verificación final no confunda con archivos de la base cuatro pfiles de texto que eran evidencia de los Labs 4 y 6, sin perder su contenido

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Recorre con un bucle `for` los cuatro archivos `.ora` de configuración guardados en las evidencias de los Labs 4 y 6 y los renombra en Git añadiéndoles `.txt` al final (`git mv "$f" "$f.txt"`), y luego enseña el estado con `git status --short`. Así no se borra ninguna evidencia de prácticas anteriores y el script de verificación deja de confundirlos con ficheros binarios de la base de datos.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica (orden de Git registrada en el commit `cdc5756`)

## Entrada 66

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida pegada en el chat: git mv de los cuatro .ora a .ora.txt, git status (4 R y 09-verificacion-final.txt modificado) y commit cdc5756]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (orden de la guía para repetir la verificación final)

* **Dónde lo usé (parte, script o pregunta):** Parte H

* **Propósito (para qué lo necesitaba):** confirmar el renombrado y repetir la verificación final

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que el commit `cdc5756` con los cuatro archivos renombrados estaba correcto y me recordó volver a ejecutar `09-verificacion-final.sh`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 67

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
[Salida pegada en el chat: verificación final completa con «RESULTADO: TODO OK. Lab 7 listo para entregar.»]

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (me resumió los pasos que me quedaban para la entrega y me pasó la versión final de este archivo)

* **Dónde lo usé (parte, script o pregunta):** Parte H

* **Propósito (para qué lo necesitaba):** cerrar el laboratorio y saber qué faltaba antes del commit final

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me confirmó que la verificación daba `RESULTADO: TODO OK` y me recordó los pasos finales antes de cerrar el repositorio (copiar `lab7-ia.md`, hacer el commit de cierre, subir la rama, abrir el PR y crear el tag).

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 68

* **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, en claude.ai, usado como tutor

* **Prompt (literal, copiado tal cual):**

```
rajaa@Raja:~/oracle-database-lab$ rm "/mnt/c/Users/Rajaa/Downloads/lab7-ia.md"
rajaa@Raja:~/oracle-database-lab$ cp "/mnt/c/Users/Rajaa/Downloads/lab7-ia.md" docs/bitacora/lab7-ia.md
cp: cannot stat '/mnt/c/Users/Rajaa/Downloads/lab7-ia.md': No such file or directory

```

* **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica

* **Dónde lo usé (parte, script o pregunta):** Parte H (copiar la declaración final al repositorio)

* **Propósito (para qué lo necesitaba):** entender por qué no encontraba el archivo: había borrado el viejo pero aún no había descargado el nuevo

* **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me aclaró que el error salía porque había borrado el `lab7-ia.md` anterior de Descargas pero todavía no había descargado la versión actualizada antes de lanzar el `cp`.

* **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

