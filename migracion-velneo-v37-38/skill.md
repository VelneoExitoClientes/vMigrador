---
name: migracion-velneo-v37-38
description: Catálogo de cambios de comportamiento, correcciones, obsolescencias y requisitos de Velneo 37.0–38.x con su plan de búsquedas. Uso interno de la skill migracion-velneo; no usar por sí sola.
when-to-use: Solo cuando la skill migracion-velneo indique cargar el bloque 37.0–38.x.
---

# Catálogo 37.0–38.x
Aplica solo las entradas cuya versión sea posterior a la de origen. Fuentes: notas 37 y 38, resoluciones de Jira (37.0–37.4, 38.0) y código fuente.
La 38 está recién publicada: si un hallazgo de 38.x es dudoso, márcalo A REVISAR.

## 1. Plan de búsquedas
- **B1** [37.0-03] · searchObjectsProperties({query:'^(jscrearinterprete|jssetproperty|jsevaluarinterprete|jsevaluarinterprete_filescript)$', regex:true, in:['properties'], limit:200})
- **B2** [37.0-13, 37.1-02] · searchObjectsProperties({query:'^(portapapelesgettexto|ficheroabrir)$', regex:true, in:['properties'], limit:200})
- **B3** [37.0-10] · searchObjectsProperties({query:'\[\d+\]>', regex:true, in:['properties'], limit:200})
- **B4** [37.0-02, 37.3-01] · searchObjectsProperties({query:'\bSTATUS_TEXT\b|http2Supported|disableHttp2', regex:true, in:['properties'], limit:200})
- **B5** [37.0-02, 37.0-14, 37.4-01, 38.0-03, 38.0-04] · searchObjectsProperties({query:'XMLHttpRequest|getResponseHeader|getAllResponseHeaders|setRequestHeader|\b(input|output)Table(IdRef)?\(|importPkcs12\(|\b(setProperty|propertyData)\(\s*\d+|buttonSymbols', regex:true, in:['script'], limit:200})
- **B6** [37.0-11] · searchObjectsProperties({query:'\bjwt\b|["\']exp["\']\s*:|\.exp\s*=', regex:true, in:['script','properties'], limit:200})
- **B7** [37.0-15] · searchObjectsProperties({query:'char\s*\(\s*10\s*\)|\\n', regex:true, in:['properties'], limit:200})
- **B8** [37.3-02, 37.3-03, 38.0-05] · searchObjectsProperties({query:'^aplicacionmodoreconexion$|^(desconex|reconex|desengan|reengan).{0,30}$|^pierde.?foco$|cambio de seleccionado$', regex:true, in:['properties'], limit:200}) (señales ancladas a su valor entero; «Ítem: cambio de seleccionado» lleva prefijo y se ancla solo por el final. «Pierde foco» es muy frecuente: para 37.3-03, búscala con `type:'rejilla'`, que trae solo las de rejillas).
- **B9** [38.0-02] · searchObjectsProperties({query:'panel de configuraci|configuraci[oó]n de usuario', regex:true, in:['properties'], limit:200}) (confirmar nombre canónico con dumpSchema({dump:'comandos'}))
- **B10** [38.0-07, 38.0-11, 38.0-12] · searchObjectsProperties({query:'web\.velneo\.(com|net)|vatps://|font-family\s*:\s*[^;]*Roboto', regex:true, in:['properties','script'], limit:200})
- **B11** [38.0-14] · searchObjectsProperties({query:'\bcurrentDate\s*\(|setTitle\s*\(', regex:true, in:['properties','script'], limit:200})
- **B12** [38.0-13] · searchObjectsProperties({query:'chatgpt', regex:true, in:['id','name','properties'], limit:200})
- **K1** [37.0-09] · BANCO: ficheros *.qml → buscar `QtQuick\.Effects|MultiEffect|QtWebSockets`
- **K2** [38.0-07, 38.0-11] · BANCO: ficheros *.css/*.qss → buscar `font-family\s*:\s*[^;]*Roboto|web\.velneo\.(com|net)`
- **K3** [37.0-02, 37.0-11, 37.0-14, 37.4-01, 38.0-03, 38.0-04] · BANCO: ficheros *.js → mismo patrón que B5 y B6
- **K4** [37.3-04] · BANCO: ficheros de informe personalizable (.ncr) → buscar grupos con resetear número de página y `pageno`
- **P1** [37.0-12, 37.2-01, 37.3-03, 38.0-02, 38.0-05] · PROPIEDAD: objetos tipo rejilla → comprobar Multiselección = Activada/Avanzada; Editable = sí con Pierde foco; Contenido pie acumulable que usa otro total; Permitir configurar/mover columnas/filtros avanzados (listar con searchObjectsProperties({type:'rejilla', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P2** [37.1-01] · PROPIEDAD: objetos tipo informe y árbol → comprobar agrupamientos (listar con searchObjectsProperties({type:'informe', query:'.*', regex:true}), ídem 'arbol', y abrir como mucho 3–4)
- **P3** [37.0-02, 37.3-01] · PROPIEDAD: objetos tipo consumo de servicio web → existencia y procesos de respuesta (listar con searchObjectsProperties({type:'consumo servicio web', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P4** [38.0-06] · PROPIEDAD: objetos tipo proceso → comprobar Accesible web = sí y variables especiales Privado (listar con searchObjectsProperties({type:'proceso', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P5** [38.0-04] · PROPIEDAD: objetos tipo control → Edición numérica, Combobox, Fecha/Hora, Rueda (listar con searchObjectsProperties({type:'control', query:'.*', regex:true}) y abrir como mucho 3–4)
- **ENTORNO** [37.0-01, 37.0-04, 37.0-05, 37.0-06, 37.0-07, 37.0-08, 37.0-09, 37.0-16, 37.0-17, 37.1-03, 37.2-02, 38.0-01, 38.0-08, 38.0-09, 38.0-10] · no detectable en código → checklist de infraestructura.

## 2. Entradas (parte 1 de 3)
### 37.0-01 · TLS 1.0 y 1.1 desactivados en vServer
ALTA · Seguridad · 37.0 · Plan: ENTORNO
- **Cambio**: VATPS solo acepta TLS 1.2/1.3; desaparece `AnyProtocol` de `tlsVersionRequired`. Clientes, ODBC o integraciones con TLS 1.0/1.1 dejan de conectar.
- **Detectar**: clientes de terceros, ODBC y sistemas antiguos por vatps://.
- **Acción**: actualizarlos a TLS ≥ 1.2; no se puede reactivar 1.0/1.1.
- **Fuente**: VELNEO-20200 · velneo-vserver/instalacion-y-configuracion/parametros-configurables-de-velneo-vserver

### 37.0-02 · HTTP/2 por defecto en Consumo servicio web y XMLHttpRequest
ALTA · Cambio de comportamiento · 37.0 · Plan: B4, B5, K3, P3
- **Cambio**: peticiones salientes en HTTP/2: cabeceras en minúsculas, sin texto de estado; `http2Supported` deja de funcionar.
- **Detectar**: Consumo servicio web; JS que pide o compara cabeceras con mayúsculas (`getResponseHeader("Content-Type")`); uso de `http2Supported`.
- **Acción**: tratar cabeceras sin distinguir mayúsculas. Si el servicio no admite HTTP/2, clave beta `disableHttp2` (valor FAE25622943A43D81F00A2D73B3F545D887C776E; cliente, servidor y Apache).
- **Fuente**: VELNEO-21001 · notas 37

### 37.0-03 · Eliminados los comandos del grupo Scripts
ALTA · Eliminado/obsoleto · 37.0 · Plan: B1
- **Cambio**: `Script: crear intérprete`, `evaluar intérprete`, `evaluar intérprete (filescript)` y `set property` (inoperantes desde la 36) desaparecen.
- **Detectar**: cualquier instrucción con esos comandos.
- **Acción**: reescribir como proceso o fórmula JavaScript (ECMA-262).
- **Fuente**: VELNEO-20058 · notas 37

### 37.0-04 · Claves beta retiradas
MEDIA · Eliminado/obsoleto · 37.0 · Plan: ENTORNO
- **Cambio**: `jsEngineNOConversions`, `noEjecutarScriptJSEngine`, `scriptEngine` y `disableAvoidMutexPackFechaHora` dejan de tener efecto.
- **Detectar**: claves beta configuradas en clientes, servidor y Apache.
- **Acción**: quitarlas y probar scripts JS y fecha/hora con el comportamiento estándar.
- **Fuente**: VELNEO-19070

### 37.0-05 · vLanzadera 37 obligatoria con vServer 37
ALTA · Requisito/entorno · 37.0 · Plan: ENTORNO
- **Cambio**: vLanzadera anterior no funciona con vServer 37.
- **Detectar**: instancias de vLanzadera del servidor.
- **Acción**: instalar vLanzadera 37, reiniciar la instancia, ejecutarla y dejar que migre.
- **Fuente**: notas 37

### 37.0-06 · OpenSSL 3.6.1; Android con Qt 6.5.10 (páginas 16 KB)
BAJA · Requisito/entorno · 37.0 · Plan: ENTORNO
- **Cambio/Acción**: probar certificados propios y HTTPS saliente (VATPS, XMLHttpRequest, servicio web, visor HTML).
- **Fuente**: VELNEO-21847, VELNEO-20993 · notas 37

### 37.0-07 · Nuevo servicio HTTPS de vServer (443 en local)
MEDIA · Requisito/entorno · 37.0 · Plan: ENTORNO
- **Cambio**: en local crea un virtual host en el 443 (choca con IIS/Apache). Las `location` de vModApache prevalecen. En Cloud con vModApache hay que reiniciar la URC.
- **Detectar**: puerto 443 ocupado; configuración de Apache.
- **Acción**: desactivar el 443 si hace falta (se respeta desde 37.3); en Cloud, reiniciar la URC.
- **Fuente**: VELNEO-20359, VELNEO-21595, VELNEO-22567 · notas 37

### 37.0-08 · Velneo Web: puerto WSS
MEDIA · Requisito/entorno · 37.0 · Plan: ENTORNO
- **Cambio**: servidores locales usados por Velneo Web necesitan el puerto WSS: 443 si VATP es 690; si no, puerto + 2 (6900 → 6902).
- **Acción**: abrir y redirigir ese puerto en firewall/router.
- **Fuente**: VELNEO-21385

### 37.0-09 · Renderizado por hardware en escritorio
MEDIA · Cambio de comportamiento · 37.0 · Plan: K1, ENTORNO
- **Cambio**: escritorio renderiza por hardware (web sigue por software). Funcionan módulos QML antes rotos (`QtQuick.Effects`, `QtWebSockets`); puede pintar distinto sin GPU/drivers o en escritorio remoto.
- **Detectar**: QML con `MultiEffect`/`QtWebSockets`; sobre todo puestos RDP, VDI o sin GPU.
- **Acción**: probar la interfaz en los puestos reales, sobre todo Terminal Server y VDI.
- **Fuente**: VELNEO-20746, VELNEO-19396

### 37.0-10 · Comandos JSON con índices de array en la ruta
MEDIA · Corrección que altera resultados · 37.0 · Plan: B3
- **Cambio**: rutas `a>b>c` con notación de array (`contents[0]>inlineData>data`) generaban JSON aplanado; ahora la jerarquía anidada correcta.
- **Detectar**: ruta con `[n]>` en funciones de fórmula JSON (p. ej. `jsonAddToObject(`) o en parámetros de instrucciones.
- **Acción**: revisar el JSON generado y quitar código que compensara el aplanado.
- **Fuente**: VELNEO-20859

### 37.0-11 · Caducidad estricta de tokens JWT
MEDIA · Seguridad · 37.0 · Plan: B6, K3
- **Cambio**: `exp` como cadena con decimales hacía que el token no caducara; ahora se exige número (RFC 7519).
- **Detectar**: código que genera JWT con `exp` como texto o con decimales.
- **Acción**: emitir `exp` como entero (segundos desde epoch).
- **Fuente**: VELNEO-20985

### 37.0-12 · Rejilla: Multiselección Avanzada
MEDIA · Cambio de comportamiento · 37.0 (regresión corregida en 37.1) · Plan: P1
- **Cambio**: `Multiselección` pasa a Desactivada/Activada/Avanzada (conserva selección al navegar con teclado). En 37.0, en rejillas editables, cursor arriba/abajo no entraba en edición.
- **Detectar**: rejillas con multiselección, sobre todo editables.
- **Acción**: elegir la opción adecuada; no desplegar 37.0 con rejillas editables.
- **Fuente**: VELNEO-20858, VELNEO-22224

### 37.0-13 · «Portapapeles: Get texto» con mimetype
BAJA · Corrección que altera resultados · 37.0 · Plan: B2
- **Cambio/Acción**: con mimetype devolvía vacío; ahora el contenido. Confirmar si el parámetro mimetype está informado y quitar workarounds.
- **Fuente**: VELNEO-21503

### 37.0-14 · VObjectInfo con índices complejos
BAJA · Corrección que altera resultados · 37.0 · Plan: B5, K3
- **Cambio/Acción**: `inputTable()`, `inputTableIdRef()`, `outputTable()`, `outputTableIdRef()` ya devuelven la tabla con índices complejos; revisar scripts que esquivaban esos casos.
- **Fuente**: VELNEO-19415

### 37.0-15 · Rejilla avanzada: saltos de línea en fórmulas alfabéticas
BAJA · Corrección que altera resultados · 37.0 · Plan: B7
- **Cambio/Acción**: ahora se muestran (puede cambiar el alto de fila). Solo cuenta si la fórmula está en columna de rejilla avanzada; revisar visualmente.
- **Fuente**: VELNEO-18523

### 37.0-16 · Firma con Azure Trusted Signing
BAJA · Requisito/entorno · 37.0 · Plan: ENTORNO
- **Cambio/Acción**: certificado de firma distinto (.exe, librerías, instaladores; desinstaladores desde 37.4/38). Actualizar reglas AppLocker/WDAC/antivirus basadas en certificado.
- **Fuente**: VELNEO-21319, VELNEO-23896 · notas 37

### 37.0-17 · Parada ordenada de vServer por señales
BAJA · Cambio de comportamiento · 37.0 (secuencia nueva en 38.0) · Plan: ENTORNO
- **Cambio/Acción**: vServer `-e` captura SIGINT/SIGTERM/Ctrl+C; en 38 cierra primero clientes y luego instancias, y tareas, colas y comunicaciones en paralelo. Revisar tiempos de parada y scripts con kill forzado.
- **Fuente**: VELNEO-21175, VELNEO-22552

### 37.1-01 · Informes nativos y árboles: agrupamientos vuelven a ordenar
MEDIA · Corrección que altera resultados · 37.1 (regresión solo en 37.0) · Plan: P2
- **Cambio**: en 37.0 no ordenaba por el campo agrupado (grupos repetidos); también algunas ordenaciones de rejilla avanzada.
- **Detectar**: informes y árboles con agrupamientos.
- **Acción**: no validar la migración con 37.0; comprobar los grupos en 38.
- **Fuente**: VELNEO-22374

## 3. Entradas (parte 2 de 3)
### 37.1-02 · «Fichero: Abrir»: OK dentro del subproceso
MEDIA · Corrección que altera resultados · 37.1 (regresión solo en 37.0) · Plan: B2
- **Cambio**: en 37.0 el retorno OK valía 0 dentro del subproceso; desde 37.1 vale 1.
- **Detectar**: `ficheroabrir` cuyo subproceso evalúa la variable de retorno, o parches de 37.0 (evaluación movida al padre).
- **Acción**: quitar esos parches.
- **Fuente**: VELNEO-22381

### 37.1-03 · Tareas programadas: siguiente disparo y zona horaria
MEDIA · Corrección que altera resultados · 37.1 (zona horaria en 38.0) · Plan: ENTORNO
- **Cambio**: tareas a la 1:00 peninsular en servidores UTC se ejecutaban en bucle; ahora una vez. En 38 vAdmin permite zona horaria por tarea.
- **Acción**: revisar horas y zona horaria de las tareas en vAdmin.
- **Fuente**: VELNEO-22410, VELNEO-22457

### 37.2-01 · Pie de rejilla con fórmula acumulable dependiente de otro total
MEDIA · Corrección que altera resultados · 37.2 · Plan: P1
- **Cambio**: el pie salía 0 hasta reordenar y en tercer plano no se calculaba; ahora se calcula desde la carga.
- **Detectar**: `Contenido pie` acumulable (p. ej. media ponderada) que usa el total de otra columna.
- **Acción**: quitar refrescos o reordenaciones forzadas usadas como workaround.
- **Fuente**: VELNEO-19473

### 37.2-02 · Servidor HTTP: symlinks, redirecciones y log
MEDIA · Seguridad · 37.2 · Plan: ENTORNO
- **Cambio**: ya no sigue enlaces simbólicos del docroot; la redirección a barra final conserva la query string; el log sanea `\r`/`\n`; corregido DoS en VATP.
- **Detectar**: docroots con symlinks; parsers del log de accesos.
- **Acción**: sustituir symlinks por ficheros reales o rutas configuradas.
- **Fuente**: VELNEO-22598, VELNEO-22478, VELNEO-22600, VELNEO-22596

### 37.3-01 · STATUS_TEXT vacío con HTTP/2
MEDIA · Corrección que altera resultados · 37.3 (fallaba en 37.0–37.2) · Plan: B4, P3
- **Cambio**: `STATUS_TEXT` llegaba vacío con HTTP/2; desde 37.3 tiene contenido.
- **Detectar**: procesos de respuesta de Consumo servicio web que leen `STATUS_TEXT`.
- **Acción**: basar la lógica en `STATUS` (código).
- **Fuente**: VELNEO-23705

### 37.3-02 · Desconexión/desenganche: el manejador suprime el mensaje por defecto
MEDIA · Cambio de comportamiento · 37.3 · Plan: B8
- **Cambio**: basta una conexión de evento con manejador a Desconexión, Reconexión, Desenganche o Reenganche para suprimir el diálogo por defecto (antes debía mostrar mensaje o notificación). En 37.0–37.2, con modos Preguntar y No se ignoraba el manejador y la app podía cerrarse.
- **Detectar**: marco/formularios con esas conexiones cuyo manejador no use `mensaje`, `pregunta` ni `interfaznotificacion`, ni abra un formulario propio de aviso.
- **Acción**: si se quiere avisar, hacerlo en el manejador.
- **Fuente**: VELNEO-23164

### 37.3-03 · Rejilla editable: Pierde foco y guardado al cambiar de fila
ALTA · Corrección que altera resultados · 37.3 (pérdida de datos corregida en 38.0) · Plan: B8, P1
- **Cambio**: desde la 37 Pierde foco no saltaba al cambiar de fila; ahora salta y se guarda al moverse con cursores. En 38 una ficha nueva no se descarta sola hasta que el desarrollador lo indique.
- **Detectar**: rejillas editables con conexión Pierde foco en columnas o controles; altas en línea.
- **Acción**: probar validaciones y cálculos al salir de celda y altas desde la rejilla.
- **Fuente**: VELNEO-23004, VELNEO-23694

### 37.3-04 · Informes personalizables: cabecera de grupo y resetear página
MEDIA · Corrección que altera resultados · 37.3 (pageno en 38.0) · Plan: K4
- **Cambio**: con `Imprimir cabecera en la siguiente página` y `Resetear número de página` no salía la cabecera de grupo; ahora sí. En 38 `pageno` numera 1, 2, 3 (antes 1, 1, 2).
- **Detectar**: informes vReport con resetear número de página en algún grupo.
- **Acción**: revisar paginación y cabeceras en vista previa.
- **Fuente**: VELNEO-22753, VELNEO-23241

### 37.4-01 · PKCS#12 con cifrado antiguo (proveedor legacy OpenSSL)
BAJA · Corrección que altera resultados · 37.4 / 38.0 · Plan: B5, K3
- **Cambio/Acción**: `VSSLCertificate.importPkcs12` ya carga .p12/.pfx RC2 (Verifactu, TicketBAI) en Linux (y vModApache), Android y macOS. Quitar workarounds como reconvertir certificados.
- **Fuente**: VELNEO-23418, VELNEO-23141

### 38.0-01 · Qt 6.8, OpenSSL 3.5 LTS y mínimos de sistema operativo
ALTA · Requisito/entorno · 38.0 · Plan: ENTORNO
- **Cambio**: mínimo macOS 12 (binarios universales); vClient iOS exige iOS 16 (con 14/15 no se instala ni actualiza). Windows 10 y Server 2019 dejarán de soportarse en 39 o 40.
- **Detectar**: SO de usuarios y servidores.
- **Acción**: actualizar dispositivos antes de migrar; planificar Windows 11 / Server 2022.
- **Fuente**: VELNEO-22267, VELNEO-23195, VELNEO-23807 · 38/velneo/requerimientos-de-velneo

### 38.0-02 · Rejilla estándar: panel de configuración
MEDIA · Cambio de comportamiento · 38.0 · Plan: B9, P1
- **Cambio**: propiedades nuevas `Permitir configurar rejilla`, `Permitir mover columnas` (pasa a fórmula), `Permitir filtros avanzados`, ocultar/añadir/agrupar columnas, guardar configuración. Al migrar, mover columnas y filtros avanzados quedan a 0; el resto quedan permitidas (fórmula vacía) y se activan en cuanto la app incluya la acción `Rejilla: Mostrar/Ocultar panel de configuración`. Nuevos comandos `Interfaz: guardar/aplicar configuración de usuario de rejilla`.
- **Detectar**: rejillas estándar y acciones con ese comando.
- **Acción**: poner a 0 las «Permitir…» en rejillas no personalizables (masivo: menú Objetos).
- **Fuente**: VELNEO-24266, VELNEO-22797 · 38/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla

### 38.0-03 · API JS de edición: renumeración de propiedades de Rejilla y Columna
ALTA · Cambio de comportamiento · 38.0 · Plan: B5, K3
- **Cambio**: el enum de Rejilla se reordena entero; en Columna se inserta el 10, los 10–21 pasan a 11–22 y los 22–51 a 25–54. Los proyectos migran solos, pero índices fijos en `VObjectEdit.setProperty(N,…)`/`propertyData(N)` apuntan a otra propiedad. `setProperty` rechaza propiedades ocultas o deshabilitadas en el inspector (false + `lastError()`). Sin confirmar: si la 38 final mantiene esa validación desde JS o solo en MCP (VELNEO-24240).
- **Detectar**: índices numéricos sobre objetos Rejilla/Columna en extensiones o scripts.
- **Acción**: usar constantes por nombre o actualizar índices; comprobar el retorno; asignar en orden (tabla antes que Origen).
- **Fuente**: VELNEO-23883, VELNEO-24240

### 38.0-04 · La rueda no cambia controles sin foco
MEDIA · Cambio de comportamiento · 38.0 · Plan: B5, K3, P5
- **Cambio**: en Edición numérica, Combobox, Fecha/Hora, Rueda, `dataCatcherEdit` y similares, la rueda solo cambia el valor con foco; si no, desplaza el formulario. Sin confirmar: no consta que existan `setWheelEnabled` ni un comando para la rueda.
- **Detectar**: scripts que ponían `buttonSymbols` a `VBoundFieldEdit.NoButtons` contra la rueda.
- **Acción**: retirar esos workarounds y avisar a los usuarios.
- **Fuente**: VELNEO-22032

## 4. Entradas (parte 3 de 3)
### 38.0-05 · Clic en cabecera vertical lanza «Item: cambio de seleccionado»
MEDIA · Cambio de comportamiento · 38.0 · Plan: B8, P1
- **Cambio**: la fila pasa a actual y se ejecuta el manejador; antes, con multiselección, solo conmutaba la selección.
- **Detectar**: rejilla estándar con multiselección, cabecera vertical y esa conexión, en la propia rejilla o en el formulario que la muestra (conexión cuyo «Control» es el control de vista de datos con esa rejilla).
- **Acción**: comprobar que el manejador tolera ejecuciones extra.
- **Fuente**: VELNEO-24093

### 38.0-06 · Variables especiales nuevas de procesos accesibles web nacen privadas
BAJA · Seguridad · 38.0 · Plan: P4
- **Cambio/Acción**: las creadas (o recreadas) en 38 desde «Variables especiales» nacen Privado y no salen en la API REST de instancia; las existentes no cambian. Desmarcar Privado si deben publicarse.
- **Fuente**: VELNEO-23257

### 38.0-07 · Fuentes Roboto registradas siempre
BAJA · Cambio de comportamiento · 38.0 · Plan: B10, K2
- **Cambio/Acción**: se cargan siempre; sin Roboto instalada el aspecto cambia (antes, sustituta). Revisar maquetación de CSS con `font-family: Roboto`; volver atrás con la clave beta `disableCargaFuentesRoboto` (cliente).
- **Fuente**: VELNEO-23869

### 38.0-08 · `-platform vnc` solo escucha en 127.0.0.1
MEDIA · Seguridad · 38.0 · Plan: ENTORNO
- **Cambio**: antes escuchaba en todas las interfaces (Linux); ahora solo local (VNC no tiene autenticación ni cifrado). Disponible también en Windows y macOS.
- **Detectar**: scripts de arranque con `-platform vnc`.
- **Acción**: túnel SSH o VPN; en último caso `-platform vnc:listen=any`.
- **Fuente**: 38/velneo-vclient/funcionalidades-especificas/accesos-directos-y-vrl

### 38.0-09 · Instaladores Windows cambian parámetros de red
BAJA · Requisito/entorno · 38.0 · Plan: ENTORNO
- **Cambio/Acción**: instaladores para todos los usuarios amplían puertos dinámicos y reducen TIME_WAIT. Quitar `netsh int ipv4 set dynamicport` de los despliegues y reiniciar los Windows Server tras instalar.
- **Fuente**: VELNEO-20237 · 38/velneo/requerimientos-de-velneo

### 38.0-10 · vLanzadera: botones sin HTML y assets web servidos por vServer
MEDIA · Cambio de comportamiento · 38.0 · Plan: ENTORNO
- **Cambio**: el texto del botón de proveedor sale literal (`<b>Entrar</b>` con etiquetas); los `*SECRET*` no se muestran. Con vModApache hay que reenviar `/login` y `/velneoWASM` a vServer y quitar configuración antigua.
- **Detectar**: parámetros de proveedores en vLanzadera con `<[a-z]+>`; configuración de Apache.
- **Acción**: quitar el HTML; actualizar Apache según el anexo.
- **Fuente**: VELNEO-22789, VELNEO-23649 · 38/aplicacion-vlanzadera-y-login-social

### 38.0-11 · web.velneo.com obsoleto: lo sustituye /login de vServer
MEDIA · Eliminado/obsoleto · 38.0 · Plan: B10, K2
- **Cambio**: web.velneo.com desaparecerá; lo sustituye `/login` del servicio HTTPS (parámetros `instancia`, `appArgs`, `#run`).
- **Detectar**: URLs `web.velneo.com|net` en fórmulas, CSS o HTML (no comentarios).
- **Acción**: migrar a `https://<servidor>/login`.
- **Fuente**: 38/velneo/velneo-web

### 38.0-12 · VRL a minúsculas en conexiones seguras
BAJA · Cambio de comportamiento · 38.0 (Jira dice «desde la 37») · Plan: B10
- **Cambio/Acción**: la VRL `vatps://` se pasa a minúsculas para validar el certificado por dominio. La búsqueda no distingue mayúsculas: revisar a ojo los snippets con mayúsculas en el host; usar hosts en minúsculas cubiertos por el certificado. Si la VRL sale de un campo o de una variable, el host está en los datos: revisarlo allí.
- **Fuente**: VELNEO-21629

### 38.0-13 · Retirados Generador IA, «Generar objetos para ChatGpt», Documentador y Pomodoro
BAJA · Eliminado/obsoleto · 38.0 · Plan: B12
- **Cambio/Acción**: los sustituyen API REST de instancia, Asistente IA y Ver > Utilidades. Si hay objetos generados para ChatGpt (procesos o búsquedas accesibles web), valorar retirarlos y publicar con una ruta «Apirest instancia».
- **Fuente**: VELNEO-24369 · notas 38

### 38.0-14 · Velneo Web: correcciones que cambian resultados
MEDIA · Corrección que altera resultados · 38.0 · Plan: B11
- **Cambio**: en WASM, `currentDate()` ya no se queda en el día anterior pasada la medianoche; funciones remotas devuelven valor; numéricos leídos por puntero a singular de un plural ya no salen vacíos; servicio web con cuerpo funciona; `theMainWindow.setTitle()` corregido.
- **Detectar**: solo si la app se despliega en Velneo Web.
- **Acción**: quitar workarounds específicos de web y volver a probar.
- **Fuente**: VELNEO-24162, VELNEO-20968, VELNEO-23700, VELNEO-24175, VELNEO-23866
