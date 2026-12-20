He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E040

> Las consultas se agrupan por parte o caso. Lo único que he quitado de las consultas son las salidas de terminal pegadas (que ya están guardadas en los archivos de evidencia referenciados); el texto y las órdenes que escribí están copiados tal cual, sin omitir prompts. Las entradas con código recibido van por separado.

## Entrada 1
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 8 consultas en orden):**

  Consulta 1:

```text
Tengo que realizar la siguiente tarea, actuaras como tutor y guia, diciendome lo que debo de hacer y pasandome los comandos que me proporciona la guía. Además, si pide un md sobre el uso de la IA, irás añadiendo automáticamente las consultas que te haga allí. La parte de documentación dejala para el final, limitate a lo que pide la práctica y no inventes nada. Te adjunto la práctica y sus archivos para emepezar
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ cd ~/oracle-database-lab
$ git tag -l lab7-final
$ docker ps --format '{{.Names}} {{.Status}}'
$ grep ESTUDIANTE config/.env
$ df -h ~

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
(sin archivo de evidencia: salida mostrada en la terminal)
```

  Consulta 3:

```text
ESTUDIANTE=E040
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdd       1007G   24G  932G   3% /
rajaa@Raja:~/oracle-database-lab$ cd ~/oracle-database-lab
git tag -l lab7-final
docker ps --format '{{.Names}} {{.Status}}'
grep ESTUDIANTE config/.env
df -h ~
lab7-final
ESTUDIANTE=E040
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdd       1007G   24G  932G   3% /
rajaa@Raja:~/oracle-database-lab$
```

  Consulta 4:

```text
rajaa@Raja:~/oracle-database-lab$ docker start oralab-26ai
docker ps --format '{{.Names}} {{.Status}}'
oralab-26ai
oralab-26ai Up 18 seconds (health: starting)
rajaa@Raja:~/oracle-database-lab$
```

  Consulta 5:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ docker ps --format '{{.Names}} {{.Status}}'
$ cp "/mnt/c/Users/Rajaa/Downloads/P2_Lab8_v1.0_Estudiante.zip" ~/
$ cd ~ && unzip -o P2_Lab8_v1.0_Estudiante.zip -d ~/lab8-entrega
$ cd ~/oracle-database-lab
$ git switch main && git pull
$ cp -r ~/lab8-entrega/repo-kit/. .
$ ls scripts/t8 scripts/lab8

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
(sin archivo de evidencia: salida mostrada en la terminal)
```

  Consulta 6:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ bash scripts/t8/instalar.sh
$ source ~/.bashrc
$ type caso8 t8 incidente8

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
(sin archivo de evidencia: salida mostrada en la terminal)
```

  Consulta 7:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 --preparar
$ caso8 --lista
$ docker exec -it oralab-26ai sqlplus / as sysdba
SQL> ALTER SESSION SET CONTAINER = FREEPDB1;

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T093101Z_00_preparar.txt
```

  Consulta 8:

```text
Es el #13 el issue, rajaa@Raja:~/oracle-database-lab$ git switch -c conc/8-concurrencia
ESTUDIANTE=$(grep -o 'E[0-9]\{3\}' config/.env)
cp docs/plantillas/IA.md docs/bitacora/lab8-ia.md
cp docs/plantillas/lab8-respuestas.md docs/bitacora/lab8-respuestas.md
sed -i "s/E0NN/$ESTUDIANTE/" docs/bitacora/lab8-*.md
ls -d .claude CLAUDE.md AGENTS.md .cursor 2>/dev/null && echo "ATENCIÓN: archivos de agente" || echo "Sin archivos de agente"
Switched to a new branch 'conc/8-concurrencia'
Sin archivos de agente
rajaa@Raja:~/oracle-database-lab$
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte A (prerrequisitos, A.1 a A.4: Docker, kit, instalar.sh, banco U8, rama)
- **Propósito (para qué lo necesitaba):** que me guiara paso a paso en la puesta en marcha (Docker sin integración WSL, contenedor parado, kit, alias, banco U8, rama y plantillas) y comprobar cada salida
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Aquí arranqué el entorno de trabajo: levanté el contenedor, copié el kit, instalé los comandos y creé la rama con las plantillas. Me sirvió para ir comprobando que todo estuviera bien antes de empezar con los casos.
- **Evidencia de ejecución:** no aplica

## Entrada 2
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 3 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 --preparar
$ caso8 --lista
$ git switch -c conc/8-concurrencia
$ ESTUDIANTE=$(grep -o 'E[0-9]\{3\}' config/.env)
$ cp docs/plantillas/IA.md docs/bitacora/lab8-ia.md
$ cp docs/plantillas/lab8-respuestas.md docs/bitacora/lab8-respuestas.md
$ sed -i "s/E0NN/$ESTUDIANTE/" docs/bitacora/lab8-*.md
$ ls -d .claude CLAUDE.md AGENTS.md .cursor 2>/dev/null && echo "ATENCIÓN: archivos de agente" || echo "Sin archivos de agente"
$ git add scripts/ docs/ .gitignore
$ git commit -m "chore(conc): add Lab 8 kit" -m "Refs #13"
$ caso8 C13 provocar
$ caso8 C13 entender

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T093101Z_00_preparar.txt
docs/bitacora/lab8/evidencia/casos/20261220T093731Z_C13_provocar.txt
docs/bitacora/lab8/evidencia/casos/20261220T093732Z_C13_entender.txt
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C13 diagnosticar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T093937Z_C13_diagnosticar.txt
```

  Consulta 3:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C13 solucionar
$ caso8 C13 validar
$ caso8 C13 observar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T094205Z_C13_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261220T094206Z_C13_validar.txt
docs/bitacora/lab8/evidencia/casos/20261220T094207Z_C13_observar.txt
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte A.4 (primer commit) y Parte B, C13
- **Propósito (para qué lo necesitaba):** comprobar las salidas de las seis fases de C13 y saber qué líneas responden a sus preguntas
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Hice el primer commit del kit y pasé C13 por todas sus fases. Lo usé para confirmar que las salidas cuadraban y no perderme al sacar los datos de las preguntas.
- **Evidencia de ejecución:** no aplica

## Entrada 3
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 2 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C01 provocar
$ caso8 C01 entender
$ caso8 C01 diagnosticar
SQL> t8 bloqueos

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T094334Z_C01_provocar.txt
docs/bitacora/lab8/evidencia/casos/20261220T094340Z_C01_entender.txt
docs/bitacora/lab8/evidencia/casos/20261220T094341Z_C01_diagnosticar.txt
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C01 solucionar
$ caso8 C01 validar
$ caso8 C01 observar
$ t8 bloqueos

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T094615Z_C01_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261220T094617Z_C01_validar.txt
docs/bitacora/lab8/evidencia/casos/20261220T094617Z_C01_observar.txt
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte B, C01
- **Propósito (para qué lo necesitaba):** comprobar las fases de C01, entender el error SP2-0734 al lanzar t8 dentro de SQL*Plus y localizar las cifras de las preguntas
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Ejecuté C01 para ver bloqueos y me salió un error por intentar lanzar `t8 bloqueos` dentro de SQL*Plus. Me sirvió para ubicar dónde ejecutar el comando y qué cifras coger.
- **Evidencia de ejecución:** no aplica

## Entrada 4
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 2 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ t8 interbloqueo
$ t8 alert
$ caso8 C02 provocar
$ caso8 C02 entender
$ caso8 C02 diagnosticar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T094919Z_C02_provocar.txt
docs/bitacora/lab8/evidencia/casos/20261220T094920Z_C02_entender.txt
docs/bitacora/lab8/evidencia/casos/20261220T094921Z_C02_diagnosticar.txt
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C02 solucionar
$ caso8 C02 validar
$ caso8 C02 observar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T095110Z_C02_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261220T095116Z_C02_validar.txt
docs/bitacora/lab8/evidencia/casos/20261220T095117Z_C02_observar.txt
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte B, C02
- **Propósito (para qué lo necesitaba):** comprobar las fases de C02 y localizar el grafo del interbloqueo en mis salidas
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Revisé el alert log y los rastros de interbloqueo y completé C02. La ayuda me sirvió para localizar rápido el ciclo en las salidas.
- **Evidencia de ejecución:** no aplica

## Entrada 5
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 2 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C03 provocar
$ caso8 C03 entender
$ caso8 C03 diagnosticar
$ t8 fk U8
$ t8 locks MOVIMIENTO

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T095215Z_C03_provocar.txt
docs/bitacora/lab8/evidencia/casos/20261220T095216Z_C03_entender.txt
docs/bitacora/lab8/evidencia/casos/20261220T095218Z_C03_diagnosticar.txt
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C03 solucionar
$ caso8 C03 validar
$ caso8 C03 observar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T095429Z_C03_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261220T095437Z_C03_validar.txt
docs/bitacora/lab8/evidencia/casos/20261220T095438Z_C03_observar.txt
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte B, C03
- **Propósito (para qué lo necesitaba):** comprobar las fases de C03 y localizar el evento, el REQUEST y la FK sin índice
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Hice C03 y miré las FK de `U8` y bloqueos en `MOVIMIENTO`. Me ayudó a identificar el evento de espera y la clave foránea sin índice.
- **Evidencia de ejecución:** no aplica

## Entrada 6
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 2 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C04 provocar
$ caso8 C04 entender
$ caso8 C04 diagnosticar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T095659Z_C04_provocar.txt
docs/bitacora/lab8/evidencia/casos/20261220T095702Z_C04_entender.txt
docs/bitacora/lab8/evidencia/casos/20261220T095703Z_C04_diagnosticar.txt
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C04 provocar
$ caso8 C04 entender
$ caso8 C04 diagnosticar
$ caso8 C04 solucionar
$ caso8 C04 validar
$ caso8 C04 observar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T095659Z_C04_provocar.txt
docs/bitacora/lab8/evidencia/casos/20261220T095702Z_C04_entender.txt
docs/bitacora/lab8/evidencia/casos/20261220T095703Z_C04_diagnosticar.txt
docs/bitacora/lab8/evidencia/casos/20261220T095729Z_C04_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261220T095733Z_C04_validar.txt
docs/bitacora/lab8/evidencia/casos/20261220T095734Z_C04_observar.txt
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte B, C04
- **Propósito (para qué lo necesitaba):** comprobar las fases de C04 y localizar las cifras de la actualización perdida
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Repetí el ciclo de C04 hasta cerrar la validación. Lo usé para contrastar los números antes y después de la actualización perdida.
- **Evidencia de ejecución:** no aplica

## Entrada 7
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 2 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C09 provocar
$ caso8 C09 entender
$ caso8 C09 diagnosticar
$ t8 locks PAGO_PENDIENTE
$ t8 parametros

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T095841Z_C09_provocar.txt
docs/bitacora/lab8/evidencia/casos/20261220T095842Z_C09_entender.txt
docs/bitacora/lab8/evidencia/casos/20261220T095843Z_C09_diagnosticar.txt
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C09 solucionar
$ caso8 C09 validar
$ caso8 C09 observar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T100017Z_C09_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261220T100018Z_C09_validar.txt
docs/bitacora/lab8/evidencia/casos/20261220T100019Z_C09_observar.txt
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte B, C09
- **Propósito (para qué lo necesitaba):** comprobar las fases de C09 y localizar la sesión, el modo y DDL_LOCK_TIMEOUT
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Lancé C09 con `t8 locks` y `t8 parametros` para ver qué pasaba en `PAGO_PENDIENTE`. Me sirvió para sacar el modo de bloqueo y el valor de `DDL_LOCK_TIMEOUT`.
- **Evidencia de ejecución:** no aplica

## Entrada 8
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 2 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C14 provocar
$ caso8 C14 entender
$ caso8 C14 diagnosticar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T100104Z_C14_provocar.txt
docs/bitacora/lab8/evidencia/casos/20261220T100108Z_C14_entender.txt
docs/bitacora/lab8/evidencia/casos/20261220T100112Z_C14_diagnosticar.txt
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C14 solucionar
$ caso8 C14 validar
$ caso8 C14 observar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T100300Z_C14_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261220T100304Z_C14_validar.txt
docs/bitacora/lab8/evidencia/casos/20261220T100305Z_C14_observar.txt
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte B, C14 y commit de la Parte B
- **Propósito (para qué lo necesitaba):** comprobar las fases de C14 y saber cómo hacer el commit de la Parte B
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Terminé el último caso de la Parte B (C14) y dejé las evidencias listas. Lo usé para revisar las salidas y preparar el commit de esa parte.
- **Evidencia de ejecución:** no aplica

## Entrada 9
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 2 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ git add docs/bitacora/lab8/evidencia/ docs/bitacora/lab8-respuestas.md docs/bitacora/lab8-ia.md
$ git commit -m "conc(t8): Part B - C13, C01-C04, C09 and C14 with evidence" -m "Refs #13"
$ caso8 C05 provocar
$ caso8 C05 entender
$ caso8 C05 diagnosticar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T100444Z_C05_provocar.txt
docs/bitacora/lab8/evidencia/casos/20261220T100505Z_C05_entender.txt
docs/bitacora/lab8/evidencia/casos/20261220T100506Z_C05_diagnosticar.txt
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C05 solucionar
$ caso8 C05 validar
$ caso8 C05 observar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T100623Z_C05_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261220T100644Z_C05_validar.txt
docs/bitacora/lab8/evidencia/casos/20261220T100646Z_C05_observar.txt
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte C, C05 (y confirmación del commit de la Parte B)
- **Propósito (para qué lo necesitaba):** comprobar las fases de C05 y localizar las cifras de V$UNDOSTAT
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Guardé la Parte B en Git y empecé la Parte C con C05. Me sirvió para comprobar las fases y localizar los datos de `V$UNDOSTAT`.
- **Evidencia de ejecución:** no aplica

## Entrada 10
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 2 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C06 provocar
$ caso8 C06 entender
$ caso8 C06 diagnosticar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T100917Z_C06_provocar.txt
docs/bitacora/lab8/evidencia/casos/20261220T100918Z_C06_entender.txt
docs/bitacora/lab8/evidencia/casos/20261220T100919Z_C06_diagnosticar.txt
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C06 solucionar
$ caso8 C06 validar
$ caso8 C06 observar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T101059Z_C06_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261220T101106Z_C06_validar.txt
docs/bitacora/lab8/evidencia/casos/20261220T101109Z_C06_observar.txt
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte C, C06
- **Propósito (para qué lo necesitaba):** comprobar las fases de C06 y localizar NOSPACEERRCNT y el undo usado por la carga
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Pasé C06 entero para ver la falta de espacio en undo. Me sirvió para ubicar `NOSPACEERRCNT` y el undo que consumió la carga.
- **Evidencia de ejecución:** no aplica

## Entrada 11
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 2 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C06 solucionar
$ caso8 C06 validar
$ caso8 C06 observar
$ caso8 C12 provocar
$ caso8 C12 entender
$ caso8 C12 diagnosticar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T101059Z_C06_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261220T101106Z_C06_validar.txt
docs/bitacora/lab8/evidencia/casos/20261220T101109Z_C06_observar.txt
docs/bitacora/lab8/evidencia/casos/20261220T101238Z_C12_provocar.txt
docs/bitacora/lab8/evidencia/casos/20261220T101242Z_C12_entender.txt
docs/bitacora/lab8/evidencia/casos/20261220T101242Z_C12_diagnosticar.txt
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C12 solucionar
$ caso8 C12 validar
$ caso8 C12 observar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T101410Z_C12_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261220T101411Z_C12_validar.txt
docs/bitacora/lab8/evidencia/casos/20261220T101412Z_C12_observar.txt
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte C, C12
- **Propósito (para qué lo necesitaba):** comprobar las fases de C12 y localizar las líneas del alert log de la caída y de la recuperación
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Volví a pasar las últimas fases de C06 y completé C12. Lo usé para localizar en el log las líneas de caída y recuperación.
- **Evidencia de ejecución:** no aplica

## Entrada 12
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 2 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C15 provocar
$ caso8 C15 entender
$ caso8 C15 diagnosticar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T101538Z_C15_provocar.txt
docs/bitacora/lab8/evidencia/casos/20261220T101539Z_C15_entender.txt
docs/bitacora/lab8/evidencia/casos/20261220T101541Z_C15_diagnosticar.txt
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C15 solucionar
$ caso8 C15 validar
$ caso8 C15 observar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T101623Z_C15_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261220T101624Z_C15_validar.txt
docs/bitacora/lab8/evidencia/casos/20261220T101625Z_C15_observar.txt
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte C, C15 y commit de la Parte C
- **Propósito (para qué lo necesitaba):** comprobar las fases de C15 y saber cómo hacer el commit de la Parte C y empezar la Parte D
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Completé C15 para cerrar la Parte C. Me sirvió para comprobar los resultados y dejar listo el commit antes de pasar a incidentes.
- **Evidencia de ejecución:** no aplica

## Entrada 13
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 6 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ git add docs/bitacora/lab8/evidencia/ docs/bitacora/lab8-respuestas.md docs/bitacora/lab8-ia.md
$ git commit -m "conc(t8): Part C - C05, C06, C12 and C15 with evidence" -m "Refs #13"
$ incidente8 --lista
$ incidente8 --mios

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
(sin archivo de evidencia: salida mostrada en la terminal)
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
· Ejecute el 2. Diagnosticar y se me ha quedado pillado en

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
scripts/t8/playbooks/PB-8_concurrencia-y-undo.md (final del archivo, apartados D, E, F y «Siempre, al final», abierto con less)
```

  Consulta 3:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ t8 bloqueos
$ t8 locks
$ t8 fk U8
$ incidente8 INC-803 romper
$ incidente8 INC-803 pistas
$ incidente8 INC-803 verificar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/incidentes/20261220T102134Z_INC-803_romper.txt
docs/bitacora/lab8/evidencia/incidentes/20261220T102135Z_INC-803_verificar.txt
```

  Consulta 4:

```text
rajaa@Raja:~$ CREATE INDEX u8.ix_movimiento_id_cuenta ON u8.movimiento (id_cuenta) ONLINE;
-bash: syntax error near unexpected token `('
rajaa@Raja:~$
```

  Consulta 5:

```text
10:24:58 E040 SYS@FREE> SELECT index_name, status FROM dba_indexes WHERE owner = 'U8' AND index_name = 'IX_MOVIMIENTO_ID_CUENTA';

INDEX_NAME
--------------------------------------------------------------------------------
STATUS
--------
IX_MOVIMIENTO_ID_CUENTA
VALID


10:27:04 E040 SYS@FREE>      rajaa@Raja:~/oracle-database-lab$ t8 matar 52
Terminada la sesión 52,51224 (U8 · INC-803 · cafeteria). Su transacción se deshace.
rajaa@Raja:~/oracle-database-lab$
```

  Consulta 6:

```text
rajaa@Raja:~/oracle-database-lab$ t8 bloqueos
incidente8 INC-803 verificar

== Árbol de bloqueos (raíz = bloqueador; debajo, quien le espera)

== Bloqueadores raíz y la orden para terminarlos (compruébalo antes: su transacción se DESHARÁ)
== INC-803 · verificar · alumno E040 · semilla 40
OK    Incidente INC-803 roto para E040 (semilla 40) el 2026-12-20 10:21 · baja de la cuenta 10140
OK    índice que empieza por MOVIMIENTO.ID_CUENTA (la FK) (1)
OK    sesiones esperando (enq: TX o TM) (0)
OK    la cuenta 10140 está dada de baja (borrada) (0)
   evidencia: docs/bitacora/lab8/evidencia/incidentes/20261220T102752Z_INC-803_verificar.txt
rajaa@Raja:~/oracle-database-lab$
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte D, INC-803 (diagnóstico con el PB-8 y arreglo)
- **Propósito (para qué lo necesitaba):** que me guiara en el diagnóstico de INC-803 con el playbook (salir de less, SQL en bash, CREATE INDEX ONLINE que espera, t8 matar) y comprobar la verificación
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Hice el commit de la Parte C, rompí `INC-803` y fui siguiendo el arreglo (índice en `MOVIMIENTO` y cortar la sesión bloqueadora). Me sirvió para salir del atasco con `less`, no lanzar SQL en bash y dejar la verificación en OK.
- **Evidencia de ejecución:** no aplica

## Entrada 14
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ incidente8 INC-803 verificar
SQL> ALTER SESSION SET CONTAINER = FREEPDB1;
SQL> CREATE INDEX u8.ix_movimiento_id_cuenta ON u8.movimiento (id_cuenta) ONLINE;
$ t8 bloqueos
$ incidente8 INC-803 verificar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/incidentes/20261220T102340Z_INC-803_verificar.txt
docs/bitacora/lab8/evidencia/incidentes/20261220T102517Z_INC-803_verificar.txt
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
SELECT index_name, status FROM dba_indexes WHERE owner = 'U8' AND index_name = 'IX_MOVIMIENTO_ID_CUENTA';
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, INC-803 (estado del índice tras cancelar el CREATE INDEX ONLINE)
- **Propósito (para qué lo necesitaba):** saber en qué estado quedó el índice IX_MOVIMIENTO_ID_CUENTA tras cancelar su creación con Ctrl+C
- **Qué hace (con mis palabras; línea a línea si es SQL corto):**
  - `SELECT index_name, status`: pide el nombre y el estado del índice.
  - `FROM dba_indexes`: busca en la vista del diccionario de índices de la base de datos.
  - `WHERE owner = 'U8' AND index_name = 'IX_MOVIMIENTO_ID_CUENTA'`: filtra solo ese índice concreto del esquema `U8` para ver si quedó `VALID` tras cortar el comando.
- **Evidencia de ejecución:** `docs/bitacora/lab8/evidencia/incidentes/20261220T102752Z_INC-803_verificar.txt` (comprueba que el índice ya existe y el incidente queda en OK). La consulta a `dba_indexes` la ejecuté en mi SQL*Plus a las 10:24:58 con el prompt `E040 SYS@FREE>`.

## Entrada 15
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 4 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ caso8 C07 provocar
$ caso8 C07 entender
$ caso8 C07 diagnosticar
$ caso8 C07 solucionar
$ caso8 C07 validar
$ caso8 C07 observar
$ incidente8 INC-808 romper
$ incidente8 INC-808 pistas
$ incidente8 INC-808 verificar

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/casos/20261220T102851Z_C07_provocar.txt
docs/bitacora/lab8/evidencia/casos/20261220T102852Z_C07_entender.txt
docs/bitacora/lab8/evidencia/casos/20261220T102852Z_C07_diagnosticar.txt
docs/bitacora/lab8/evidencia/casos/20261220T102853Z_C07_solucionar.txt
docs/bitacora/lab8/evidencia/casos/20261220T102854Z_C07_validar.txt
docs/bitacora/lab8/evidencia/casos/20261220T102855Z_C07_observar.txt
docs/bitacora/lab8/evidencia/incidentes/20261220T102920Z_INC-808_romper.txt
docs/bitacora/lab8/evidencia/incidentes/20261220T102921Z_INC-808_verificar.txt
```

  Consulta 2:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ incidente8 INC-808 verificar
SQL> SELECT segmento, COUNT(*) FROM u8.segmento_vetado GROUP BY segmento;
SQL> SET LONG 2000
SQL> SELECT text FROM dba_views WHERE owner = 'U8' AND view_name = 'V_CAMPANA';
· Aprovecha y dime que % de la practica llevo completado

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
docs/bitacora/lab8/evidencia/incidentes/20261220T103017Z_INC-808_verificar.txt
```

  Consulta 3:

```text
rajaa@Raja:~/oracle-database-lab$ incidente8 INC-808 verificar
== INC-808 · verificar · alumno E040 · semilla 40
OK    Incidente INC-808 roto para E040 (semilla 40) el 2026-12-20 10:29 · segmento vetado PREMIUM
FALLO clientes de la campaña (con segmento y no vetado): hay '0', se esperaba '1200'
OK    la lista de vetados sigue teniendo su NULL (no se arregla borrando datos) (1)
   evidencia: docs/bitacora/lab8/evidencia/incidentes/20261220T103200Z_INC-808_verificar.txt
!! Aún hay comprobaciones en FALLO: sigue el playbook PB-8
rajaa@Raja:~/oracle-database-lab$
```

  Consulta 4:

```text
rajaa@Raja:~/oracle-database-lab$ incidente8 INC-808 verificar
== INC-808 · verificar · alumno E040 · semilla 40
OK    Incidente INC-808 roto para E040 (semilla 40) el 2026-12-20 10:29 · segmento vetado PREMIUM
OK    clientes de la campaña (con segmento y no vetado) (1200)
OK    la lista de vetados sigue teniendo su NULL (no se arregla borrando datos) (1)
   evidencia: docs/bitacora/lab8/evidencia/incidentes/20261220T103345Z_INC-808_verificar.txt
rajaa@Raja:~/oracle-database-lab$
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** C07 (para ampliar) y Parte D, INC-808 (diagnóstico y verificación)
- **Propósito (para qué lo necesitaba):** que me guiara en C07 y en el diagnóstico de INC-808 (NOT IN con un NULL), y conocer el % de práctica completado
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Repasé C07 y luego rompí y revisé `INC-808` mirando `SEGMENTO_VETADO` y la vista hasta que dio los 1200 clientes en OK. Me sirvió para entender por qué fallaba con el `NULL`.
- **Evidencia de ejecución:** no aplica

## Entrada 16
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
10:30:02 E040 SYS@FREE> SELECT text FROM dba_views WHERE owner = 'U8' AND view_name = 'V_CAMPANA';

TEXT
--------------------------------------------------------------------------------
SELECT id_cliente, nombre FROM u8.cliente WHERE segmento NOT IN (SELECT segmento
 FROM u8.segmento_vetado)


10:33:12 E040 SYS@FREE>
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
CREATE OR REPLACE VIEW u8.v_campana AS
  SELECT c.id_cliente, c.nombre FROM u8.cliente c
  WHERE  c.segmento IS NOT NULL
  AND    NOT EXISTS (SELECT 1 FROM u8.segmento_vetado v WHERE v.segmento = c.segmento);
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, INC-808 (arreglo de la vista V_CAMPANA)
- **Propósito (para qué lo necesitaba):** reescribir la vista sin NOT IN, adaptando la solución de C07, sin borrar el NULL de SEGMENTO_VETADO
- **Qué hace (con mis palabras; línea a línea si es SQL corto):**
  - `CREATE OR REPLACE VIEW u8.v_campana AS`: actualiza la vista `V_CAMPANA` en el esquema `U8`.
  - `SELECT c.id_cliente, c.nombre FROM u8.cliente c`: devuelve el identificador y el nombre de los clientes.
  - `WHERE c.segmento IS NOT NULL`: descarta clientes sin segmento.
  - `AND NOT EXISTS (SELECT 1 FROM u8.segmento_vetado v WHERE v.segmento = c.segmento);`: excluye los segmentos vetados comprobando coincidencia fila a fila con `NOT EXISTS`, sin tocar el `NULL` de `SEGMENTO_VETADO`.
- **Evidencia de ejecución:** docs/bitacora/lab8/evidencia/incidentes/20261220T103345Z_INC-808_verificar.txt (verificar en OK tras ejecutar el CREATE OR REPLACE VIEW en mi contenedor: 1200 clientes y el NULL sigue en SEGMENTO_VETADO)

## Entrada 17
- **Herramienta:** Claude
- **Prompts (literales, copiados tal cual; 3 consultas en orden):**

  Consulta 1:

```text
Órdenes que ejecuté (y texto que escribí), en orden:
$ cat docs/bitacora/lab8-respuestas.md
$ git add docs/bitacora/lab8/evidencia/ docs/bitacora/lab8-respuestas.md docs/bitacora/lab8-ia.md
$ git commit -m "conc(t8): Part D - my two incidents fixed with evidence" -m "Refs #13"

[Salida de terminal pegada en la consulta: no se copia aquí; es la misma que contienen estas evidencias]
(sin archivo de evidencia: salida mostrada en la terminal)
```

  Consulta 2:

```text
Que partes quedan entonces?
```

  Consulta 3:

```text
Tiene muchas entradas innecesarias en las que solo te paso codigo para que verifiques la evolución del trabajo, deberías de resumirlo o hacer algo con el para que sea mas corto
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte E (commit de la Parte D, cierre y depuración de la bitácora de IA)
- **Propósito (para qué lo necesitaba):** confirmar el commit de la Parte D, ver qué apartados faltaban y compactar el registro de uso de IA
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Hice el commit de la Parte D y pregunté qué me quedaba por cerrar y cómo limpiar esta declaración. Me sirvió para organizar el final de la práctica.
- **Evidencia de ejecución:** no aplica