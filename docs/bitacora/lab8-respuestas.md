# Laboratorio 8 · Respuestas · E040

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?
   El bloqueador era la sesión 177,25630 (U8, pantalla-ana). Estaba INACTIVE y llevaba 16 s sin hacer nada (LAST_CALL_ET). Su última sentencia era un UPDATE de la cuenta 1 con -10 que nunca llegó a confirmar.
   Detrás había 3 sesiones esperando (54, 202 y 211, las tres transferencias) con el evento enq: TX - row lock contention sobre la fila de Ana en CUENTA. En V$LOCK la 177 tiene el TX en X(6) con BLOCK = 1 y las otras tres lo piden en X(6).
   Evidencia: docs/bitacora/lab8/evidencia/casos/20261220T094341Z_C01_diagnosticar.txt
2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?
   Porque el problema no tiene nada que ver con el aislamiento. Hay una transacción abierta y el usuario se ha ido, así que con SERIALIZABLE las transferencias seguirían esperando igual. Reiniciar tampoco tiene sentido: echas a todo el mundo para quitar una sola sesión y mañana vuelve a pasar. Lo que hice fue matar solo la 177 (KILL SESSION '177,25630'). Eso deshace el -10 de Ana, así que hay que avisarla.
   MAX_IDLE_BLOCKER_TIME (en minutos, nuevo en 26ai) mata sola una sesión que está INACTIVE y bloqueando a otras más tiempo del indicado. Lo he puesto a 5. Al final la cuenta 1 quedó en 1015 (1000 + 3 transferencias de 5).
   Evidencia: .../casos/20261220T094615Z_C01_solucionar.txt y .../casos/20261220T094617Z_C01_validar.txt

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.
   TX-00030010-00000301-CE1992F3-00000000   87  202  X  33844   88   54     X  38851
   TX-0005000E-000002E3-CE1992F3-00000000   88   54  X  38851   87  202     X  33844
   La 202 tiene el primer TX y espera el segundo, y la 54 justo al revés. Una de las dos sesiones había cogido la 201 y quería la 202, y la otra al contrario, así que ninguna podía avanzar.
   Evidencia: docs/bitacora/lab8/evidencia/casos/20261220T094921Z_C02_diagnosticar.txt
2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?
   Oracle solo deshace la sentencia que falla: el segundo UPDATE de L1 (línea 5 de L8_TRANSFERIR). La transacción entera la deshizo después el propio lote en su EXCEPTION con ROLLBACK. Por eso quedaron 201 = 1020 y 202 = 980: solo entró la transferencia de L2 y la suma seguía en 2000.
   Al hacer primero SELECT ... ORDER BY id_cuenta FOR UPDATE, las dos ejecuciones piden antes la 201 y luego la 202. La que llega segunda se queda esperando sin tener nada bloqueado, así que no se puede cerrar el círculo. Al repetir el lote: 0 ORA-00060, 201 = 1010 y 202 = 990.
   Evidencia: .../casos/20261220T094920Z_C02_entender.txt y .../casos/20261220T095116Z_C02_validar.txt

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?
   La sesión de bajas (208) estaba en enq: TX - row lock contention pidiendo el TX del INSERT de la cafetería (202) en modo S(4). ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, que es lo raro, porque la cuenta 10003 no tiene ningún movimiento. La consulta de FKs sin índice sacó FK_MOV_CUENTA (MOVIMIENTO.ID_CUENTA).
   Evidencia: docs/bitacora/lab8/evidencia/casos/20261220T095218Z_C03_diagnosticar.txt
2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?
   Antes no terminaba nunca: en entender ya llevaba 4 s esperando y siguió así hasta que solucionar cerró las sesiones, unos 2 minutos después. Con el índice IX_MOV_CUENTA, que tardó 0,50 s en crearse, el mismo DELETE con un INSERT abierto en la hija tardó 00:00:00.00.
   Lo creé ONLINE para no bloquear los INSERT en MOVIMIENTO mientras se construye, porque en horario de oficina la cafetería sigue cobrando. Eso sí, tiene que esperar a que acaben las transacciones que ya estaban abiertas.
   Evidencia: .../casos/20261220T095216Z_C03_entender.txt, .../casos/20261220T095429Z_C03_solucionar.txt y .../casos/20261220T095437Z_C03_validar.txt

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.
   Tenía que quedar en 1300 y quedó en 1100, sin errores ni esperas.
   I1 lee 1000 (0.4) -> I2 lee 1000 (0.8) -> I3 lee 1000 (1.3) -> I1 escribe 1100 y COMMIT (1.4) -> I2 escribe 1100 y COMMIT (1.8) -> I3 escribe 1100 y COMMIT (2.3)
   Cada uno calcula sobre un saldo que ya no es el bueno y machaca lo que escribió el anterior, así que se pierden dos ingresos.
   Evidencia: docs/bitacora/lab8/evidencia/casos/20261220T095702Z_C04_entender.txt
2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.
   Con FOR UPDATE el procedimiento sigue igual (leer, comprobar, escribir) y el resultado es correcto, pero los que tocan la misma cuenta van en fila: los tres ingresos tardaron 4 s y además puede haber esperas largas o interbloqueos. El UPDATE atómico (saldo = saldo + x) es lo más sencillo y lo que menos tiempo bloquea, pero pierdes poder hacer comprobaciones con el saldo leído antes de escribir. El optimista con columna VERSION no bloquea nada mientras el usuario piensa, que en una web viene muy bien, pero hay que añadir la columna y programar el reintento cuando el UPDATE devuelve 0 filas.
   Evidencia: .../casos/20261220T095733Z_C04_validar.txt

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?
   PAGO_PENDIENTE la tenía la sesión 208 (L8-C09 / cobros), INACTIVE desde hacía 5 s y con LOCKED_MODE RX(3). Es el bloqueo normal de un DML con la transacción sin cerrar (había reservado los pagos 1 y 2). DDL_LOCK_TIMEOUT estaba a 0, así que el ALTER TABLE ni siquiera esperó y saltó directamente el ORA-00054 (TM, DML).
   Evidencia: docs/bitacora/lab8/evidencia/casos/20261220T095843Z_C09_diagnosticar.txt y .../casos/20261220T095842Z_C09_entender.txt
2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?
   El segundo cobrador se quedó con los pagos 3, 4, 5 y 6 y se saltó el 1 y el 2, que estaban cogidos. Con DDL_LOCK_TIMEOUT = 60 el ALTER TABLE esperó 5,06 s, hasta que el cobro terminó, y luego cambió ESTADO a VARCHAR2(12) sin problema.
   NOWAIT falla en el momento si la fila está bloqueada. WAIT n espera como mucho n segundos y luego falla. SKIP LOCKED no espera ni da error: te devuelve solo las filas que están libres, que es lo que interesa en una cola con varios trabajadores.
   Evidencia: .../casos/20261220T100017Z_C09_solucionar.txt y .../casos/20261220T100018Z_C09_validar.txt

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?
   Antes del arreglo quedaba 501 = 1000, 502 = 1000 y 503 = 0: falló el CHECK de la comisión (ORA-02290) y el ROLLBACK se llevó también el pago. Después, 501 = 900, 502 = 1100 y 503 = 0, y la comisión de 2 € queda apuntada como pendiente (id_pago 7).
   ROLLBACK TO solo deshace lo que viene después del savepoint. Lo de antes se queda (en diagnosticar, 501 = 900 y 502 = 1000). La transacción no se cierra (seguía viva con el id 8.10.736) porque eso solo lo hace un COMMIT o un ROLLBACK completo.
   Evidencia: docs/bitacora/lab8/evidencia/casos/20261220T093732Z_C13_entender.txt, .../casos/20261220T094206Z_C13_validar.txt y .../casos/20261220T093937Z_C13_diagnosticar.txt
2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?
   Porque S2 (212) no estaba esperando la fila, sino el TX de la transacción de S1 (202), y esa transacción seguía abierta después del ROLLBACK TO. Hasta el ROLLBACK final (segundo 10.8) no pudo seguir. S3 llegó más tarde, vio la 502 libre y la cogió con FOR UPDATE NOWAIT sin problema.
   La tabla estaba en TM RX(3), que es lo que pone cualquier UPDATE. SHARE (S4) no es compatible con RX y por eso dio ORA-00054. ROW SHARE (RS2) sí es compatible y se concedió.
   Evidencia: .../casos/20261220T093937Z_C13_diagnosticar.txt

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?
   Con READ COMMITTED salió DIFERENCIA=500, y con SERIALIZABLE y con READ ONLY salió 0.
   En READ COMMITTED cada SELECT ve lo que estaba confirmado cuando empieza esa sentencia, y entre la primera suma y la segunda alguien confirmó un ingreso de 500, así que la segunda ya lo incluye. Con SERIALIZABLE o READ ONLY las dos sumas ven la foto del principio de la transacción y por eso cuadra.
   Evidencia: docs/bitacora/lab8/evidencia/casos/20261220T100108Z_C14_entender.txt, .../casos/20261220T100112Z_C14_diagnosticar.txt y .../casos/20261220T100304Z_C14_validar.txt
2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?
   ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction.
   La foto se saca del undo, así que cuanto más dure la transacción, más undo antiguo necesita (UNDO_RETENTION estaba en 900 s). Si mientras tanto ese undo se reutiliza, el informe falla con ORA-01555 igual que en C05. Por eso conviene cerrarla con COMMIT nada más acabar.
   Evidencia: .../casos/20261220T100112Z_C14_diagnosticar.txt

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?
   El undo era UNDO_L8, de 10 MB, sin autoextensión y con UNDO_RETENTION = 900. El informe falló en el segundo 20.4 (Elapsed 00:00:20.15) después de leer solo 1 fila: ORA-01555 en _SYSSMU16_1404511955$.
   En V$UNDOSTAT, en la franja 09:55-10:05, salen 6263 bloques de undo y SSOLDERRCNT = 1, que es justo ese ORA-01555. MAXQUERYLEN se queda en 0 porque el informe no llegó a terminar. Después de dejar el undo en 200 MB autoextensible y la retención en 1800 s, el informe leyó las 200000 filas.
   Evidencia: docs/bitacora/lab8/evidencia/casos/20261220T100505Z_C05_entender.txt, .../casos/20261220T100506Z_C05_diagnosticar.txt y .../casos/20261220T100644Z_C05_validar.txt
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?
   Lo sufre el que lee, el informe de cierre. Lo provocan los lotes, que hicieron 200 UPDATE con un COMMIT cada 1000 filas en 1,66 s. Con cada COMMIT ese undo deja de ser necesario para ellos y, con solo 10 MB fijos, se reutiliza enseguida aunque el informe todavía lo esté usando.
   Con RETENTION GUARANTEE el undo que aún está dentro de la retención no se toca. El lector queda protegido, pero si se acaba el espacio son los que escriben los que fallan, con ORA-30036, como en C06.
   Evidencia: .../casos/20261220T100505Z_C05_entender.txt

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
   La carga de 200000 filas usó 5651 bloques de undo (USED_UBLK), unos 44,1 MB. Cuando falló, UNDO_L8 tenía 10 MB fijos: 8,4 MB UNEXPIRED y 0,6 MB EXPIRED. Saltó ORA-30036 (unable to extend segment by 8) a los 0,55 s, y en V$UNDOSTAT apareció NOSPACEERRCNT = 1.
   Evidencia: docs/bitacora/lab8/evidencia/casos/20261220T100918Z_C06_entender.txt, .../casos/20261220T100919Z_C06_diagnosticar.txt y .../casos/20261220T101106Z_C06_validar.txt
2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?
   Se pierde. Si falla a mitad, lo de los primeros lotes queda guardado y lo demás no, y la tabla se queda a medias. Ahora mismo, si falla, la sentencia se deshace entera y no queda nada raro. Encima, confirmar tan a menudo libera undo que otro puede estar leyendo, y vuelves al ORA-01555.
   Solo lo haría si la carga se puede relanzar desde donde se quedó (guardando por qué fila va o marcando cada lote) y si a nadie le importa ver la tabla a medio actualizar durante un rato.

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
   La cuenta 1 quedó en 1111 porque se confirmó antes del SHUTDOWN ABORT y su redo ya estaba en disco. La cuenta 2 volvió a 1000, porque el 2222 no tenía COMMIT.
   Crash Recovery excluding pdb 2 which was cleanly closed.
   Started redo application at
   Completed redo application of 84.33MB
   Completed crash recovery at
   Evidencia: docs/bitacora/lab8/evidencia/casos/20261220T101410Z_C12_solucionar.txt y .../casos/20261220T101411Z_C12_validar.txt
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?
   En el roll forward Oracle aplica todo el redo de los ficheros en línea (84,33 MB), también el cambio sin confirmar de la cuenta 2 junto con su undo. Luego abre la base y con ese undo deshace lo que no tenía COMMIT, y el 2222 vuelve a 1000.
   No hubo que restaurar nada porque no se había perdido ningún fichero, solo se cayó la instancia. Con hacer STARTUP fue suficiente: SMON hizo la recuperación él solo, sin copias de seguridad ni archivelogs.
   Evidencia: .../casos/20261220T101412Z_C12_observar.txt

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
   El SCN anotado era 11441420. Antes del DELETE la cuenta 77 tenía 20 movimientos y después 0. Con AS OF SCN 11441420 salían otra vez los 20, y los volví a insertar (en validar salen 20).
   Se podían recuperar mientras el undo del DELETE siguiera en UNDOTBS1, que en principio son unos 900 s (UNDO_RETENTION). No está garantizado, porque el tablespace está en NOGUARANTEE: si ese undo se reutiliza antes, la consulta da ORA-01555.
   Evidencia: docs/bitacora/lab8/evidencia/casos/20261220T101538Z_C15_provocar.txt, .../casos/20261220T101541Z_C15_diagnosticar.txt y .../casos/20261220T101623Z_C15_solucionar.txt
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?
   El INSERT de 20000 filas en L8_TMP generó 124776 bytes de redo con TEMP_UNDO_ENABLED = FALSE y solo 280 con TRUE, porque el undo de la tabla temporal se va a TEMP y casi no deja redo.
   Al pasar a UNDO_L8B, los 10 segmentos de UNDOTBS1 quedaron OFFLINE y los 10 de UNDO_L8B ONLINE. El antiguo no se quedó en PENDING OFFLINE porque en ese momento no tenía ninguna transacción activa.
   Evidencia: .../casos/20261220T101541Z_C15_diagnosticar.txt

## Parte D · Incidente 1 · INC-803
- **Síntoma (con números):** la baja de la cuenta 10140 se quedaba colgada sin dar error, y eso que la cuenta no tiene movimientos. En t8 bloqueos, la sesión de bajas (224,22623) llevaba 223 s ACTIVE en enq: TX - row lock contention sobre MOVIMIENTO, bloqueada por la cafetería (52,51224), que estaba INACTIVE desde hacía 225 s. El primer verificar daba 3 FALLO.
- **Pasos del PB-8 seguidos (herramientas y vistas):** seguí la rama A. Con t8 bloqueos vi el árbol (la raíz INACTIVE y el objeto MOVIMIENTO). Con t8 locks vi que la 224 pedía un TX en S(4) y que la 52 tenía TM RX(3) en CUENTA y MOVIMIENTO. Con t8 fk U8 encontré FK_MOV_CUENTA (MOVIMIENTO.ID_CUENTA) sin índice. Por debajo son V$SESSION (ROW_WAIT_OBJ#, BLOCKING_SESSION) y V$LOCK.
- **Causa raíz:** la FK de MOVIMIENTO.ID_CUENTA no tiene índice, así que borrar en CUENTA obliga a esperar a cualquier transacción abierta en MOVIMIENTO aunque sea de otra cuenta. La cafetería tenía un INSERT sin confirmar.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** primero lancé CREATE INDEX u8.ix_movimiento_id_cuenta ON u8.movimiento (id_cuenta) ONLINE; y se quedó esperando a la transacción de la cafetería. Lo corté con Ctrl+C (ORA-01013), pero al repetirlo dio ORA-00955 y en dba_indexes ya aparecía VALID, así que se había llegado a crear. Luego hice t8 matar 52 (ALTER SYSTEM KILL SESSION '52,51224' IMMEDIATE) y la baja terminó. Lo hice ONLINE para no parar los cobros de la cafetería, y maté la sesión porque estaba inactiva con un solo apunte sin confirmar: se deshace y la cafetería lo repite.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab8/evidencia/incidentes/20261220T102752Z_INC-803_verificar.txt (índice 1, 0 sesiones esperando y la cuenta 10140 borrada).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** indexar todas las FK cuya tabla padre recibe DELETE o UPDATE de la clave, y poner MAX_IDLE_BLOCKER_TIME para que una sesión olvidada no bloquee indefinidamente. A cambio, cada INSERT en MOVIMIENTO tiene que mantener un índice más (algo de espacio y CPU), y quien deje una transacción abierta y se vaya la pierde.

## Parte D · Incidente 2 · INC-808
- **Síntoma (con números):** SELECT COUNT(*) FROM u8.v_campana devolvía 0, sin ningún error, cuando tenían que salir 1200 clientes (los ESTANDAR). El primer verificar daba FALLO: 0 en vez de 1200.
- **Pasos del PB-8 seguidos (herramientas y vistas):** rama D, resultado mal sin error. Consulté segmento_vetado agrupando por segmento y salieron PREMIUM con 1 fila y NULL con otra. Luego miré el texto de la vista en DBA_VIEWS: WHERE segmento NOT IN (SELECT segmento FROM u8.segmento_vetado).
- **Causa raíz:** la lógica de tres valores. x NOT IN ('PREMIUM', NULL) equivale a x <> 'PREMIUM' AND x <> NULL, y la comparación con NULL da UNKNOWN, así que ninguna fila cumple la condición y la vista sale vacía.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** CREATE OR REPLACE VIEW u8.v_campana AS SELECT c.id_cliente, c.nombre FROM u8.cliente c WHERE c.segmento IS NOT NULL AND NOT EXISTS (SELECT 1 FROM u8.segmento_vetado v WHERE v.segmento = c.segmento); El NULL no lo borré porque es de Marketing y lo usan para otra cosa. NOT EXISTS no tiene este problema porque mira fila a fila si hay alguna que coincida: la fila con NULL simplemente no coincide con nada y no estropea el resto. El IS NOT NULL deja fuera a los 200 clientes sin segmento, que es lo que pidió Marketing.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab8/evidencia/incidentes/20261220T103345Z_INC-808_verificar.txt (1200 clientes y el NULL sigue en la tabla).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** usar NOT EXISTS, o NOT IN solo con columnas NOT NULL, y decidir a propósito qué se hace con los NULL. El precio es que la consulta queda algo más larga y hay que preguntar a negocio qué hacer con los clientes sin segmento.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
   El C04. En una práctica de otra asignatura teníamos un formulario que leía el stock, lo restaba en Java y guardaba el número final. Cuando lo probábamos varios a la vez el stock no cuadraba y pensamos que era un fallo de la aplicación. Ahora haría el descuento directamente en el UPDATE (stock = stock - :n) o con una columna de versión, y lo probaría con varias sesiones a la vez como en el caso.
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
   Hice el C07. Me sorprendió que con meter una sola fila NULL en L8_VETADO la campaña pasara de 1200 destinatarios a 0 sin ningún error. Me quedo con que un resultado vacío sin error es más peligroso que un error, y que para excluir es mejor NOT EXISTS que NOT IN. Evidencia: docs/bitacora/lab8/evidencia/casos/20261220T102854Z_C07_validar.txt