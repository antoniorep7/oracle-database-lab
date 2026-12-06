## Parte B · C01 · Más sesiones no es más rendimiento
1. Con 1 sesión me salieron 7,4 llamadas/s y una p95 de 146,8 ms. Con 2 sesiones, 15,5 llamadas/s y 136 ms. Con 8 sesiones, 16,1 llamadas/s pero la p95 se fue a 970,6 ms. Yo pondría 2 sesiones, que es lo que vale CPU_COUNT. Pasar de 2 a 8 casi no da más throughput (de 15,5 a 16,1) y la latencia se multiplica por 7, así que las sesiones de más solo están haciendo cola.
   Evidencia: casos/20261206T145718Z_C01_entender.txt (1 y 8 sesiones), casos/20261206T150842Z_C01_validar.txt (2 sesiones)
2. Con 8 sesiones manda resmgr:cpu quantum: 231 de 325 muestras, un 71 %. El resto es ON CPU. El AAS fue 7,9 y solo hay 2 CPU. En Oracle Free el gestor de recursos no deja usar más de 2 CPU, así que esa espera es básicamente la sesión esperando a que le toque CPU. No está trabajando.
   Evidencia: casos/20261206T150229Z_C01_diagnosticar.txt
3. Con 1 sesión: 7,4 × 0,133 s = 0,98, o sea 1. Con 2: 15,5 × 0,128 s = 1,98, o sea 2. Con 8: 16,1 × 0,486 s = 7,8, casi 8. Cuadra en los tres. Con 8 el throughput ya no sube, y lo que se dispara es el tiempo de respuesta.
   Evidencia: casos/20261206T150843Z_C01_observar.txt

## Parte C · C03 · Literales y análisis completos
1. Con literales hubo 5053 hard parses y 2580 ms en total (0,516 ms por ficha), y el 89 % del tiempo se fue en analizar. Con variables de enlace bajó a 28 hard parses y 140 ms (0,028 ms por ficha). Con CURSOR_SHARING = FORCE, 28 hard parses y 180 ms (0,036 ms por ficha).
   Evidencia: casos/20261206T151550Z_C03_diagnosticar.txt (el 89 %), casos/20261206T151742Z_C03_observar.txt (los tres modos)
2. FORCE cambia todos los literales por variables del sistema (:"SYS_B_0"), también los que le sirven al optimizador para saber cuántas filas van a salir, y eso puede acabar en algún plan peor. Además tapa el fallo de la aplicación. Sirve para salir del paso mientras se arregla el código, y luego hay que quitarlo. Al DBA le delata ver en V$SQL un montón de SQL_ID ejecutados una sola vez con la misma FORCE_MATCHING_SIGNATURE. A mí me salieron 749 SQL_ID con la firma 14573098645096361820, y con FORCE todo quedó en un solo cursor (bba34k3qhx6j7) con 5000 ejecuciones.
   Evidencia: casos/20261206T151550Z_C03_diagnosticar.txt (firma), casos/20261206T151742Z_C03_observar.txt (cursor con FORCE)

## Parte C · C04 · El informe que se desborda a TEMP
1. Antes, el informe escribía 5456 bloques en TEMP (unos 42,6 MB), hacía una pasada (1 PASS) y tardaba 2800 ms. La ordenación necesitaba 48 MB y solo tenía 1016 KB. Después, con la PGA automática, 0 bloques en TEMP, en memoria (OPTIMAL, 63,7 MB) y 750 ms. El TOP 100 se quedó en 70 ms y sin tocar TEMP. El culpable era el disparador C04_LEGADO, un AFTER LOGON sobre el esquema T6_INF. En cada sesión de la cuenta de informes ponía workarea_size_policy = MANUAL y sort_area_size = 1 MB, así que se saltaba la PGA automática.
   Evidencia: casos/20261206T152020Z_C04_diagnosticar.txt (antes y disparador), casos/20261206T152201Z_C04_observar.txt (antes y después)
2. En el TOP 100 Oracle ordena con STOPKEY: mientras lee solo va guardando las 100 mejores filas, y para eso casi no necesita memoria (0,0 MB de área óptima). El informe completo tiene que ordenar el millón de filas entero antes de sacar la primera, son 48 MB, y en 1 MB eso no cabe.
   Evidencia: casos/20261206T152201Z_C04_observar.txt

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. El predicado es filter(TO_NUMBER("CODIGO_POSTAL")=:B1). La columna CODIGO_POSTAL es texto, pero la V1 de la web le pasa un número (en Peeked Binds sale :B1 (NUMBER): 30038). Para compararlos, Oracle convierte la columna fila a fila, y entonces el índice IX_T6_PED_CP ya no se puede usar y recorre la tabla entera.
   Evidencia: casos/20261206T152423Z_C07_diagnosticar.txt
2. La V1 hacía 5227 lecturas por búsqueda con una p95 de 49,1 ms. La V2, 95 lecturas y 0,6 ms. EXPLAIN PLAN no lo vio porque no ejecuta nada y no sabe de qué tipo es la variable de verdad: la trata como texto, no ve ninguna conversión y te dice que va por el índice.
   Evidencia: casos/20261206T152548Z_C07_validar.txt (cifras), casos/20261206T152422Z_C07_entender.txt (EXPLAIN PLAN)

## Parte D · C08 · E-Rows frente a A-Rows
1. Antes, el optimizador creía que iban a salir 3 clientes y salieron 56. En el join esperaba 28 filas y fueron 599. Con el grupo de columnas (CIUDAD, COMUNIDAD) pasó a estimar 50 clientes (reales 56) y 496 filas en el join (reales 599). Se separan por primera vez en la línea 3 del plan, el acceso a CLIENTE donde se filtra por comunidad. Todo lo de encima ya arrastra el error.
   Evidencia: casos/20261206T152714Z_C08_diagnosticar.txt (antes), casos/20261206T152917Z_C08_solucionar.txt (después)
2. El optimizador da por hecho que las dos columnas no tienen nada que ver y multiplica sus selectividades: 100 000 clientes entre 2000 ciudades son 50, y eso entre unas 18 comunidades da unos 3. Pero cada ciudad pertenece a una sola comunidad (MAX_COMUNIDADES_POR_CIUDAD = 1), así que filtrar por comunidad no quita a nadie. El grupo de columnas le dice cuántas combinaciones hay de verdad (2000) y la estimación sale bien.
   Evidencia: casos/20261206T152707Z_C08_entender.txt, casos/20261206T152919Z_C08_observar.txt

## Parte E · C12 · Estadísticas obsoletas
1. Las estadísticas decían que CARRITO tenía 100 filas y tenía 200 100 (STALE = YES, 200 000 inserts después de la carga). Con eso el optimizador eligió NESTED LOOPS por la PK de PEDIDO: 200 000 visitas al índice y a la tabla, 212 618 lecturas lógicas. Después de recoger estadísticas pasó a HASH JOIN, leyendo las dos tablas enteras una vez, y bajó a 5907 lecturas.
   Evidencia: casos/20261206T153026Z_C12_entender.txt (filas), casos/20261206T153031Z_C12_diagnosticar.txt (antes), casos/20261206T153318Z_C12_solucionar.txt (después)
2. La tarea automática solo funciona en la ventana de mantenimiento, que empieza a las 22:00 y dura 4 horas, y solo recoge si la tabla ha cambiado más de un 10 % (STALE_PERCENT). Si la carga acaba de madrugada, ya llega tarde y el informe de primera hora tira de estadísticas viejas. Lo suyo es que el propio proceso de carga recoja al terminar, con un GATHER_TABLE_STATS al final del job y antes de que entre nadie (RB-2).
   Evidencia: casos/20261206T153320Z_C12_observar.txt

## Parte E · C13 · El ciclo de estadísticas con red
1. Partía de una estimación de 250 000 pedidos en estado E cuando había 185 277, porque ESTADO no tenía histograma (casos/20261206T154209Z_C13_entender.txt). El ciclo:
   - Pendientes: puse PUBLISH = FALSE en PEDIDO y recogí con histograma en ESTADO. Las nuevas se quedan en DBA_TAB_PENDING_STATS y nadie las usa todavía. (casos/20261206T154215Z_C13_solucionar.txt)
   - Probar: activé optimizer_use_pending_statistics = TRUE solo en mi sesión, y el EXPLAIN PLAN ya daba 185 277. (casos/20261206T154215Z_C13_solucionar.txt)
   - Publicar: PUBLISH_PENDING_STATS y PUBLISH otra vez a TRUE. En DBA_TAB_STATISTICS sale STALE = NO y ESTADO ya tiene histograma FREQUENCY. (casos/20261206T154217Z_C13_validar.txt)
   - Restaurar: con RESTORE_TABLE_STATS volví a las de hace 60 segundos, que salen en DBA_TAB_STATS_HISTORY (se guardan 31 días), y ESTADO se quedó otra vez sin histograma. (casos/20261206T154310Z_C13_observar.txt)
   - Bloquear: LOCK_TABLE_STATS, y en DBA_TAB_STATISTICS sale STATTYPE_LOCKED = ALL. (casos/20261206T154310Z_C13_observar.txt)
2. Me salió ORA-20005: object statistics are locked (stattype = ALL). Si de verdad hay que recoger, se hace con force => TRUE, o se desbloquea con UNLOCK_TABLE_STATS, se recoge y se vuelve a bloquear.
   Evidencia: casos/20261206T154310Z_C13_observar.txt

## Parte E · C14 · El índice invisible
1. Antes, cada vez que se abría el panel se hacían 5265 lecturas y tardaba 14 ms: recorría la tabla entera para enseñar 2056 pedidos. Con el índice IX_T6_C14_PEND (estado, canal, fecha_pedido) bajó a 118 lecturas y 0,26 ms. Lo creé INVISIBLE y ONLINE, y lo probé poniendo optimizer_use_invisible_indexes = TRUE solo en mi sesión, así que los demás seguían con su plan de siempre. Cuando vi que iba bien, lo hice VISIBLE.
   Evidencia: casos/20261206T153925Z_C14_entender.txt (antes), casos/20261206T154132Z_C14_solucionar.txt (prueba y después)
2. Cambiando el canal de 20 000 pedidos se generaron 9008 KB de redo sin índice, 10 402 KB con el índice invisible y 10 403 KB con el índice visible. O sea, el índice invisible cuesta lo mismo al escribir, porque se mantiene en cada INSERT o UPDATE igual que uno visible. Lo único que cambia es que el optimizador no lo usa.
   Evidencia: casos/20261206T154135Z_C14_observar.txt

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. El SLI es la p95 de la búsqueda por código postal de la web, y el SLO es que esté por debajo de 20 ms. Antes estaba en 52,6 ms, así que lo incumplía. Después bajó a 0,93 ms, y con la misma carga se hicieron 33 205 búsquedas en vez de 5087. Para la V1 usé las instantáneas AWR 14 y 15 (el primer intento fue con 12 y 13), y para la V2 el intervalo de la carga de validar.
   Evidencia: casos/20261206T155236Z_C17_entender.txt (antes e instantáneas 14-15), casos/20261206T155541Z_C17_validar.txt (después)
2. ASH apuntaba al SQL_ID 0dbx7196jdajy, casi todo en CPU (445 muestras). AWR, entre la 14 y la 15, lo ponía el primero: 5049 ejecuciones, 244 s y 4786 lecturas por ejecución. ADDM decía que hubo 311 s de DB time con 2,57 sesiones activas de media, que el 96 % era ese SQL, que se le pasara el SQL Tuning Advisor y que había un 21 % de espera por el límite de CPU. Lo que ninguno te dice es por qué. Eso lo vi en el plan real, con filter(TO_NUMBER("CODIGO_POSTAL")=:B1), y en DBA_ARGUMENTS, donde BUSCAR_CP_V1 recibe el código postal como NUMBER. Solo cambié una cosa: que la web llame a BUSCAR_CP_V2, que lo recibe como VARCHAR2. Las lecturas por ejecución bajaron de 4786 a 93.
   Evidencia: casos/20261206T155238Z_C17_diagnosticar.txt (ASH, AWR, ADDM y plan), casos/20261206T155338Z_C17_solucionar.txt (DBA_ARGUMENTS), casos/20261206T155541Z_C17_validar.txt (93 frente a 4786)

## Parte F · C18 · SQL Plan Management
1. El lunes el informe usaba el plan 1767728868, que va por el índice IX_T6_PED_ESTADO: 195 lecturas por ejecución y 3 ms. El martes cambió al 2571571058, que recorre la tabla: 5227 lecturas y 14,5 ms. Cargué el plan del lunes desde AWR (snapshots 18 a 19) como línea base, y volvió al 1767728868 con 191 lecturas y 9,6 ms, sin tocar las estadísticas del martes.
   Evidencia: casos/20261206T155626Z_C18_provocar.txt (lunes y martes), casos/20261206T155728Z_C18_solucionar.txt (con línea base)
2. El plan nuevo (el recorrido completo) quedó guardado como AUTO-CAPTURE pero sin aceptar. En la evolución Oracle ejecutó los dos y el nuevo no pasó el criterio de beneficio porque iba peor que la línea base, así que sigue con ACCEPTED = NO. Lo que falta es arreglar la causa: la preferencia METHOD_OPT de PEDIDO es FOR ALL COLUMNS SIZE 1, y cada vez que se recoge por la noche se borra el histograma de ESTADO. Hay que cambiar esa preferencia y volver a recoger con red, como en C13.
   Evidencia: casos/20261206T155730Z_C18_observar.txt (evolución), casos/20261206T155626Z_C18_provocar.txt (METHOD_OPT)

## Parte G · Incidente 1 · INC-607
- **Síntoma (con números):** abrir el historial de un cliente iba lento: 5631 lecturas y 33,7 ms por ejecución recorriendo PEDIDO entera, para un cliente (el 4880) que tiene unos 10 pedidos.
  Evidencia: herramientas/20261206T160024Z_t6-top.txt, incidentes/20261206T160023Z_INC-607_verificar.txt
- **Playbook y pasos seguidos (herramientas y vistas):** seguí PB-3 (el plan cambió) y RB-4 (SPM). Con t6 top filtrando por inc607_historial saqué el SQL_ID 1d7bj2bmw7j1c. En t6 plan salía el plan 2571571058 y que estaba usando la línea base SQL_PLAN_6jv11k80dz3z995a18d93. Con t6 spm lista inc607 (que mira DBA_SQL_PLAN_BASELINES) vi que esa línea base estaba ENABLED, ACCEPTED y FIXED = YES, cargada a mano desde la caché de cursores.
  Evidencia: herramientas/20261206T160116Z_t6-plan.txt, herramientas/20261206T155906Z_t6-spm.txt
- **Causa raíz:** alguien había fijado como línea base el plan que recorre la tabla entera. El índice de ID_CLIENTE estaba bien de verdad (VALID, VISIBLE y con estadísticas), pero daba igual: con una línea base FIXED el optimizador usa ese plan sí o sí y ni se plantea otros. Por eso el índice "perfecto" no bastaba.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
  t6 spm quitar SQL_68ec219200df8fe9
  (por dentro hace DBMS_SPM.DROP_SQL_PLAN_BASELINE(sql_handle => 'SQL_68ec219200df8fe9'), que es la marcha atrás que propone el RB-4)
  Antes comprobé con t6 spm lista inc607 que ese handle solo tenía esa línea base, la mala, así que borrándola no perdía ningún plan bueno. No toqué ni el índice, ni las estadísticas, ni el SQL, porque ninguno tenía la culpa. Sin el plan fijado, el optimizador volvió a coger el índice él solo. Luego volví a lanzar t6 spm lista inc607 para ver que ya no quedaba nada.
  Evidencia: herramientas/20261206T155906Z_t6-spm.txt (antes, FIXED = YES), herramientas/20261206T160248Z_t6-spm.txt (después, sin líneas base)
- **Verificación (archivo de evidencia con todo OK):** incidentes/20261206T160249Z_INC-607_verificar.txt. No queda ninguna línea base FIXED, el historial del cliente 4880 va por el índice de ID_CLIENTE y hace 14 lecturas en vez de 5631.
- **Prevención (qué evitaría que se repita):** no fijar planes (FIXED = YES) sin medirlos ni dejarlo apuntado; el propio RB-4 lo pone como lo que no hay que hacer. Si un plan cambia, mirar primero DBA_SQL_PLAN_BASELINES (FIXED y ORIGIN) y la parte Note del plan, y dejar que la evolución de SPM decida entre planes en vez de fijar uno a mano.

## Parte G · Incidente 2 · INC-609
- **Síntoma (con números):** los informes de T6_APP volvían a irse a TEMP; en el verificar salía una ejecución con varias pasadas. Las sesiones nuevas de T6_APP arrancaban en MANUAL con sort_area_size de 144 KB, aunque la PDB tiene 512 MB de pga_aggregate_target.
  Evidencia: incidentes/20261206T160459Z_INC-609_verificar.txt, herramientas/20261206T160511Z_t6-memoria.txt
- **Playbook y pasos seguidos (herramientas y vistas):** seguí PB-4 (TEMP y memoria). Con t6 memoria y t6 sesiones vi que la PGA estaba bien de tamaño, así que algo la estaba limitando sesión por sesión. Busqué en DBA_TRIGGERS los disparadores de LOGON, encontré T6.TRG_SESION_APLICACION y leí lo que hacía con SET LONG 2000.
  Evidencia: herramientas/20261206T160511Z_t6-memoria.txt, herramientas/20261206T160511Z_t6-sesiones.txt
- **Causa raíz:** un disparador de logon, con un comentario de 2019 "para que los informes no se coman la memoria", ponía workarea_size_policy = MANUAL, sort_area_size = 144 KB y hash_area_size = 288 KB en cada sesión.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
  DROP TRIGGER t6.trg_sesion_aplicacion;
  Con eso las sesiones vuelven a la PGA automática, que da a cada operación la memoria que necesita, y no hay que tocar ningún parámetro de la instancia.
- **Verificación (archivo de evidencia con todo OK):** incidentes/20261206T160831Z_INC-609_verificar.txt. Las sesiones nuevas de T6_APP ya van en AUTO, hay 0 ejecuciones de una pasada y 0 de varias, y no queda ningún disparador de logon que toque la memoria.
- **Prevención (qué evitaría que se repita):** no meter disparadores de logon que cambien parámetros de memoria, y cuando aparezca TEMP revisar los LOGON en DBA_TRIGGERS. Si una cuenta necesita límites, mejor ponerlos con Resource Manager y dejarlo documentado.

## Parte G · Incidente 3 · INC-612
- **Síntoma (con números):** lo de "¿Olvidaste tu contraseña?" iba lento: la búsqueda por correo hacía 1425 lecturas y tardaba entre 11 y 57 ms recorriendo CLIENTE entera.
  Evidencia: herramientas/20261206T161047Z_t6-plan.txt, incidentes/20261206T160945Z_INC-612_verificar.txt
- **Playbook y pasos seguidos (herramientas y vistas):** seguí PB-2 (una consulta va lenta). Con t6 top saqué el SQL_ID dfpgxj3vfd8n4, y en t6 plan salía filter(UPPER("EMAIL")='CLIENTE33440@TIENDASUR.ES'). En t6 indices CLIENTE vi que solo había IX_T6_CLI_EMAIL sobre EMAIL tal cual, y ese no sirve si en la consulta la columna va dentro de UPPER().
  Evidencia: herramientas/20261206T160953Z_t6-top.txt, herramientas/20261206T161047Z_t6-plan.txt, herramientas/20261206T160954Z_t6-indices.txt
- **Causa raíz:** la aplicación busca por UPPER(email) y no había ningún índice sobre esa expresión.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
  CREATE INDEX t6.ix_t6_cli_email_up ON t6.cliente (UPPER(email)) INVISIBLE ONLINE TABLESPACE tbs_t6;
  ALTER SESSION SET optimizer_use_invisible_indexes = TRUE;
  (lo probé y salía INDEX RANGE SCAN de IX_T6_CLI_EMAIL_UP con 4 buffers)
  ALTER SESSION SET optimizer_use_invisible_indexes = FALSE;
  ALTER INDEX t6.ix_t6_cli_email_up VISIBLE;
  Hace falta un índice basado en función porque es lo que pide el predicado. Lo creé invisible y online para probarlo sin bloquear la tabla ni cambiarle el plan a nadie hasta estar seguro.
- **Verificación (archivo de evidencia con todo OK):** incidentes/20261206T161159Z_INC-612_verificar.txt. CLIENTE ya tiene el índice basado en función, la búsqueda va por índice y hace 35 lecturas en vez de 1426.
- **Prevención (qué evitaría que se repita):** mirar el plan de las consultas nuevas antes de subirlas. Si se busca con una función sobre la columna, hace falta un índice sobre esa función, o directamente guardar el email ya en mayúsculas.

## Parte H · Reflexión
1. Para mí, el de C01. No toqué ni el SQL ni la base, solo bajé el pool de 8 a 2 sesiones, y la p95 pasó de 971 ms a 136 ms atendiendo prácticamente lo mismo (15,5 frente a 16,1 llamadas/s). Y si saliera mal se deshace cambiando un número. Lo de C07/C17 también mejoró muchísimo (de 4786 a 93 lecturas por ejecución), pero ahí hay que tocar y desplegar código, que tiene más riesgo.
   Evidencia: casos/20261206T150842Z_C01_validar.txt, casos/20261206T155541Z_C17_validar.txt
2. No hice ninguno de los casos sin estrella.