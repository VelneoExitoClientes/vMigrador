---
name: migracion-velneo-v37-38
description: Catálogo de cambios de comportamiento, correcciones, obsolescencias y requisitos de Velneo 37.0–38.x con su plan de búsquedas. Uso interno de la skill migracion-velneo; no usar por sí sola.
when-to-use: Solo cuando la skill migracion-velneo indique cargar el bloque 37.0–38.x.
---

# Catálogo 37.0–38.x
Aplica solo las entradas cuya versión sea posterior a la de origen. Fuentes: notas 37 y 38, documentación oficial, textos de resolución de las incidencias corregidas (37.0–37.4, 38.0) y código fuente.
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
- **B11** [38.0-14] · searchObjectsProperties({query:'\bcurrentDate\s*\(|setTitle\s*\(|\brfc:', regex:true, in:['properties','script'], limit:200})
- **B12** [38.0-13] · searchObjectsProperties({query:'chatgpt', regex:true, in:['id','name','properties'], limit:200})
- **K1** [37.0-09] · BANCO: ficheros *.qml → buscar `QtQuick\.Effects|MultiEffect|QtWebSockets`
- **K2** [38.0-07, 38.0-11] · BANCO: ficheros *.css/*.qss → buscar `font-family\s*:\s*[^;]*Roboto|web\.velneo\.(com|net)`
- **K3** [37.0-02, 37.0-11, 37.0-14, 37.4-01, 38.0-03, 38.0-04] · BANCO: ficheros *.js → mismo patrón que B5 y B6
- **K4** [37.3-04] · BANCO: ficheros de informe personalizable (.ncr) → buscar grupos con resetear número de página y `pageno`
- **P1** [37.0-12, 37.1-01, 37.2-01, 37.3-03, 38.0-02, 38.0-05] · PROPIEDAD: objetos tipo rejilla → comprobar Multiselección = Activada/Avanzada; Editable = sí con Pierde foco; Contenido pie acumulable que usa otro total; Permitir configurar/mover columnas/filtros avanzados; Cabecera vertical; orden inicial dentro de alternador (listar con searchObjectsProperties({type:'rejilla', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P2** [37.1-01] · PROPIEDAD: objetos tipo informe y árbol → comprobar agrupamientos (listar con searchObjectsProperties({type:'informe', query:'.*', regex:true}), ídem 'arbol', y abrir como mucho 3–4)
- **P3** [37.0-02, 37.3-01] · PROPIEDAD: objetos tipo consumo de servicio web → existencia y procesos de respuesta (listar con searchObjectsProperties({type:'consumo servicio web', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P4** [38.0-06] · PROPIEDAD: objetos tipo proceso → comprobar Accesible web = sí y variables especiales Privado (listar con searchObjectsProperties({type:'proceso', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P5** [38.0-04] · PROPIEDAD: objetos tipo control → Edición numérica, Combobox, Fecha/Hora, Rueda (listar con searchObjectsProperties({type:'control', query:'.*', regex:true}) y abrir como mucho 3–4)
- **ENTORNO** [37.0-01, 37.0-04, 37.0-05, 37.0-06, 37.0-07, 37.0-08, 37.0-09, 37.0-16, 37.0-17, 37.1-03, 37.2-02, 38.0-01, 38.0-08, 38.0-09, 38.0-10] · no detectable en código → checklist de infraestructura.

## 2. Entradas (parte 1 de 3)
### 37.0-01 · TLS 1.0 y 1.1 desactivados en vServer
ALTA · Seguridad · 37.0 · Plan: ENTORNO
- **Cambio**: VATPS solo acepta TLS 1.2/1.3 (por defecto, 1.2 o superior); desaparece `AnyProtocol` de `tlsVersionRequired`, que solo admite fijar 1.2 o 1.3. Clientes, ODBC o integraciones con TLS 1.0/1.1 dejan de conectar.
- **Detectar**: clientes de terceros, ODBC y sistemas antiguos por vatps://; `tlsVersionRequired` con `AnyProtocol` o versiones < 1.2.
- **Acción**: actualizarlos a TLS ≥ 1.2; no se puede reactivar 1.0/1.1.
- **Fuente**: velneo-vserver/instalacion-y-configuracion/parametros-configurables-de-velneo-vserver

### 37.0-02 · HTTP/2 por defecto en Consumo servicio web y XMLHttpRequest
ALTA · Cambio de comportamiento · 37.0 · Plan: B4, B5, K3, P3
- **Cambio**: peticiones salientes en HTTP/2: cabeceras en minúsculas, sin texto de estado; `http2Supported` deja de funcionar.
- **Detectar**: Consumo servicio web; JS que pide o compara cabeceras con mayúsculas (`getResponseHeader("Content-Type")`); uso de `http2Supported`.
- **Acción**: tratar cabeceras sin distinguir mayúsculas. Si el servicio no admite HTTP/2, clave beta `disableHttp2` (valor FAE25622943A43D81F00A2D73B3F545D887C776E; cliente, servidor y Apache).
- **Fuente**: notas 37

### 37.0-03 · Eliminados los comandos del grupo Scripts
ALTA · Eliminado/obsoleto · 37.0 · Plan: B1
- **Cambio**: `Script: crear intérprete`, `evaluar intérprete`, `evaluar intérprete (filescript)` y `set property` (inoperantes desde la 36) desaparecen del árbol y del combo de comandos de instrucción.
- **Detectar**: cualquier instrucción con esos comandos.
- **Acción**: reescribir como proceso o fórmula JavaScript (ECMA-262).
- **Fuente**: notas 37

### 37.0-04 · Claves beta retiradas
MEDIA · Eliminado/obsoleto · 37.0 · Plan: ENTORNO
- **Cambio**: `jsEngineNOConversions`, `noEjecutarScriptJSEngine`, `scriptEngine` y `disableAvoidMutexPackFechaHora` dejan de tener efecto.
- **Detectar**: claves beta configuradas en clientes, servidor y Apache.
- **Acción**: quitarlas y probar scripts JS y fecha/hora con el comportamiento estándar.

### 37.0-05 · vLanzadera 37 obligatoria con vServer 37
ALTA · Requisito/entorno · 37.0 · Plan: ENTORNO
- **Cambio**: vLanzadera anterior no funciona con vServer 37.
- **Detectar**: instancias de vLanzadera del servidor.
- **Acción**: instalar vLanzadera 37, reiniciar la instancia, ejecutarla y dejar que migre.
- **Fuente**: notas 37

### 37.0-06 · OpenSSL 3.6.1; Android con Qt 6.5.10 (páginas 16 KB)
BAJA · Requisito/entorno · 37.0 · Plan: ENTORNO
- **Cambio/Acción**: Windows pasa a OpenSSL 3.6.1; vClient Android se compila con Qt 6.5.10 (alineamiento de 16 KB exigido por Google Play para publicar o actualizar apps) y actualiza su OpenSSL. Probar certificados propios y HTTPS saliente (VATPS, XMLHttpRequest, servicio web, visor HTML) y, en Android, una app compleja (JS, QML y nativo).
- **Fuente**: notas 37

### 37.0-07 · Nuevo servicio HTTPS de vServer (443 en local)
MEDIA · Requisito/entorno · 37.0 · Plan: ENTORNO
- **Cambio**: servidor HTTPS nativo (equivalente a vModApache): sirve estáticos de `Velneo/httpserver/htdocs`, WebSockets por el mismo puerto (`/ws`), cabeceras COEP/COOP para WASM; puerto con `/porthttp=`. En local, si no hay ningún virtual host SSL activo, crea uno en el 443 al arrancar (choca con IIS/Apache: «Error Inicio Servidor HTTP puerto 443 en uso»); en Cloud no se crea si no se parametriza. Las `location` de vModApache prevalecen. En Cloud con vModApache hay que reiniciar la URC.
- **Detectar**: puerto 443 ocupado; ese error en el log de arranque; configuración de Apache.
- **Acción**: en vAdmin, desactivar el virtual host del 443 (se respeta desde 37.3; en 37.0–37.2 se recreaba y había que cambiarle el puerto) o tener un virtual host SSL activo en otro puerto; en Cloud, reiniciar la URC.
- **Fuente**: notas 37

### 37.0-08 · Velneo Web: puerto WSS
MEDIA · Requisito/entorno · 37.0 · Plan: ENTORNO
- **Cambio**: servidores locales usados por Velneo Web necesitan el puerto WSS: 443 si VATP es 690 (y entonces VATP también debe atenderse en 443); si no, puerto + 2 (6900 → 6902). Contra vServer 36 o anterior, Velneo Web sigue usando puerto + 9.
- **Acción**: abrir y redirigir ese puerto en firewall/router.

### 37.0-09 · Renderizado por hardware en escritorio
MEDIA · Cambio de comportamiento · 37.0 · Plan: K1, ENTORNO
- **Cambio**: escritorio renderiza por hardware (web sigue por software). Funcionan en escritorio módulos QML antes rotos (`QtQuick.Effects`, `QtWebSockets`; la corrección no cubre iOS/Android); puede pintar distinto sin GPU/drivers o en escritorio remoto.
- **Detectar**: QML con `MultiEffect`/`QtWebSockets`; sobre todo puestos RDP, VDI o sin GPU.
- **Acción**: probar la interfaz en los puestos reales, sobre todo Terminal Server y VDI.

### 37.0-10 · Comandos JSON con índices de array en la ruta
MEDIA · Corrección que altera resultados · 37.0 · Plan: B3
- **Cambio**: al escribir con rutas `a>b>c` con notación de array (`contents[0]>inlineData>data`) se generaba JSON aplanado (`data` dentro del elemento, sin `inlineData`); ahora la jerarquía anidada correcta. La lectura ya funcionaba. El elemento del array debe existir y ser objeto: con `"contents": []` no se añade nada.
- **Detectar**: ruta con `[n]>` en funciones de fórmula JSON de escritura (p. ej. `jsonAddToObject(`) o en parámetros de instrucciones.
- **Acción**: revisar el JSON generado y quitar código que compensara el aplanado.

### 37.0-11 · Caducidad estricta de tokens JWT
MEDIA · Seguridad · 37.0 · Plan: B6, K3
- **Cambio**: `exp` como cadena (`"1672531199"` o `"1672531199.00"`) se convertía a 0 y el token no caducaba nunca; ahora se exige número (RFC 7519) y un `exp` no válido invalida el JWT.
- **Detectar**: código que genera JWT con `exp` entre comillas o calculado como texto.
- **Acción**: emitir `exp` como número JSON sin comillas (entero, segundos desde epoch).

### 37.0-12 · Rejilla: Multiselección Avanzada
MEDIA · Cambio de comportamiento · 37.0 (regresión corregida en 37.1) · Plan: P1
- **Cambio**: `Multiselección` pasa de booleana a Desactivada/Activada/Avanzada (Desactivada/Activada = antiguo No/Sí, migración automática; Avanzada conserva la selección al navegar con teclado). En 37.0, en rejillas editables, cursor arriba/abajo (y RePág/AvPág/Inicio/Fin) no entraba en edición en la fila nueva.
- **Detectar**: rejillas con multiselección, sobre todo editables.
- **Acción**: elegir la opción adecuada; no desplegar 37.0 con rejillas editables.

### 37.0-13 · «Portapapeles: Get texto» con mimetype
BAJA · Corrección que altera resultados · 37.0 · Plan: B2
- **Cambio/Acción**: con mimetype informado devolvía vacío, pero solo en compilaciones previas de la 37 (36.x funcionaba). Sin impacto al migrar desde versiones publicadas; solo quitar workarounds si se hicieron con una compilación previa.

### 37.0-14 · VObjectInfo con índices complejos
BAJA · Corrección que altera resultados · 37.0 · Plan: B5, K3
- **Cambio/Acción**: `inputTable()`, `inputTableIdRef()`, `outputTable()`, `outputTableIdRef()` devolvían vacío (`/`) con objetos `VObjectInfo.TypeComplexIndex`; ya devuelven la tabla. Revisar scripts que esquivaban esos casos.

### 37.0-15 · Rejilla avanzada: saltos de línea en fórmulas alfabéticas
BAJA · Corrección que altera resultados · 37.0 · Plan: B7
- **Cambio/Acción**: ahora se muestran, como en la rejilla estándar (puede cambiar el alto de fila); también si la fórmula usa un campo Objeto texto. Solo cuenta si la fórmula está en columna de rejilla avanzada; revisar visualmente.

### 37.0-16 · Firma con Azure Artifact Signing (antes Trusted Signing)
BAJA · Requisito/entorno · 37.0 · Plan: ENTORNO
- **Cambio/Acción**: certificado de firma distinto (.exe, librerías, instaladores; el sujeto pasa a «VELNEO SA» en mayúsculas). Los desinstaladores (`uninstall-win64-*.exe`) de la 37.3 salieron sin firma; se firman desde 37.4/38. Algunas librerías de terceros no van firmadas. Actualizar reglas AppLocker/WDAC/antivirus basadas en certificado o editor (comparar sin distinguir mayúsculas).
- **Fuente**: notas 37

### 37.0-17 · Parada ordenada de vServer por señales
BAJA · Cambio de comportamiento · 37.0 (secuencia nueva en 38.0) · Plan: ENTORNO
- **Cambio/Acción**: vServer arrancado como ejecutable (`-e`/`-exec`, no como servicio) captura SIGINT/SIGTERM/Ctrl+C y para de forma ordenada; una segunda señal antes de terminar fuerza la salida inmediata. En 38 (por defecto, en todos los modos) cierra primero las conexiones de clientes y luego las instancias, y en `-e` para tareas, colas y comunicaciones en paralelo. Revisar tiempos de parada y scripts u orquestadores con kill forzado.

### 37.1-01 · Informes nativos y árboles: agrupamientos vuelven a ordenar
MEDIA · Corrección que altera resultados · 37.1 (regresión solo en 37.0) · Plan: P1, P2
- **Cambio**: en 37.0 no ordenaba por el campo agrupado (grupos repetidos) y fallaban ordenaciones dentro de alternadores o multivistas: orden inicial de árboles y rejillas, clic en cabecera de rejilla avanzada o casillero, `Lista: Ordenar` en procesos de vista alternativa, campos de orden en subinformes de informes personalizables.
- **Detectar**: informes y árboles con agrupamientos; listas con orden inicial dentro de alternadores.
- **Acción**: no validar la migración con 37.0; comprobar grupos y ordenaciones en 38.

## 3. Entradas (parte 2 de 3)
### 37.1-02 · «Fichero: Abrir»: OK dentro del subproceso
MEDIA · Corrección que altera resultados · 37.1 (regresión solo en 37.0) · Plan: B2
- **Cambio**: en 37.0 el retorno OK valía 0 dentro del subproceso; desde 37.1 vale 1.
- **Detectar**: `ficheroabrir` cuyo subproceso evalúa la variable de retorno, o parches de 37.0 (evaluación movida al padre).
- **Acción**: quitar esos parches.

### 37.1-03 · Tareas programadas: siguiente disparo y zona horaria
MEDIA · Corrección que altera resultados · 37.1 (zona horaria en 38.0) · Plan: ENTORNO
- **Cambio**: tareas a la 1:00 peninsular en servidores UTC (fallaba también en 36) se ejecutaban en bucle; ahora una vez. En 38 vAdmin permite zona horaria por tarea (no en el plan periódico).
- **Acción**: revisar horas y zona horaria de las tareas en vAdmin.

### 37.2-01 · Pie de rejilla con fórmula acumulable dependiente de otro total
MEDIA · Corrección que altera resultados · 37.2 · Plan: P1
- **Cambio**: el pie salía 0 hasta reordenar (optimizada o no) y en tercer plano no se calculaba; ahora se calcula desde la carga.
- **Detectar**: `Contenido pie` acumulable (p. ej. media ponderada) que usa el total de otra columna.
- **Acción**: quitar refrescos o reordenaciones forzadas usadas como workaround.

### 37.2-02 · Servidor HTTP: symlinks, redirecciones y log
MEDIA · Seguridad · 37.2 (symlinks y DoS también en 36.6) · Plan: ENTORNO
- **Cambio**: ya no sigue enlaces simbólicos del docroot; la redirección automática de una ruta sin barra final (p. ej. `/auth?m=TOKEN` → `/auth/`) conserva la query string (antes se perdía, rompiendo los enlaces `?m=` de vLanzadera); el log de accesos sustituye por espacio los caracteres de control (tab, `\r`, `\n`…); corregido DoS en VATP.
- **Detectar**: docroots con symlinks; rutas del servicio HTTP sin barra final que reciben parámetros; parsers del log de accesos.
- **Acción**: sustituir symlinks por ficheros reales o rutas configuradas; quitar el workaround de declarar la ruta con barra final si solo era por esto.

### 37.3-01 · STATUS_TEXT vacío con HTTP/2
MEDIA · Corrección que altera resultados · 37.3 (fallaba en 37.0–37.2) · Plan: B4, P3
- **Cambio**: `STATUS_TEXT` llegaba vacío con HTTP/2; desde 37.3 tiene contenido sea cual sea el protocolo.
- **Detectar**: procesos de respuesta de Consumo servicio web que leen `STATUS_TEXT`.
- **Acción**: basar la lógica en `STATUS` (código).

### 37.3-02 · Desconexión/desenganche: el manejador suprime el mensaje por defecto
MEDIA · Cambio de comportamiento · 37.3 · Plan: B8
- **Cambio**: basta una conexión de evento con manejador a Desconexión, Reconexión, Desenganche o Reenganche para suprimir el diálogo por defecto (antes debía mostrar mensaje o notificación). En 37.0–37.2, con modos Preguntar y No se ignoraba el manejador y en desenganche la app se cerraba; sin instrucción «Modo reconexión», el modo por defecto es No.
- **Detectar**: marco/formularios con esas conexiones cuyo manejador no use `mensaje`, `pregunta` ni `interfaznotificacion`, ni abra un formulario propio de aviso.
- **Acción**: si se quiere avisar, hacerlo en el manejador.

### 37.3-03 · Rejilla editable: Pierde foco y guardado al cambiar de fila
ALTA · Corrección que altera resultados · 37.3 (pérdida de datos corregida en 38.0) · Plan: B8, P1
- **Cambio**: desde la 37 Pierde foco no saltaba al cambiar de fila (solo al salir de la rejilla); ahora salta y se guarda al moverse con cursores. Hasta 38, al navegar rápido entre filas editando, el dato tecleado podía perderse y una ficha nueva en alta descartarse sola; en 38 se conserva y la ficha nueva no se descarta hasta que el desarrollador lo indique.
- **Detectar**: rejillas editables con conexión Pierde foco en columnas o controles; altas en línea.
- **Acción**: probar validaciones y cálculos al salir de celda y altas desde la rejilla.

### 37.3-04 · Informes personalizables: cabecera de grupo y resetear página
MEDIA · Corrección que altera resultados · 37.3 (pageno en 38.0) · Plan: K4
- **Cambio**: con `Imprimir cabecera en la siguiente página` y `Resetear número de página` no salía la cabecera de grupo; ahora sí. En 38 `pageno` numera 1, 2, 3 (antes 1, 1, 2), también al imprimir un rango de páginas.
- **Detectar**: informes vReport con resetear número de página en algún grupo.
- **Acción**: revisar paginación y cabeceras en vista previa.

### 37.4-01 · PKCS#12 con cifrado antiguo (proveedor legacy OpenSSL)
BAJA · Corrección que altera resultados · 37.4 / 38.0 · Plan: B5, K3
- **Cambio/Acción**: `VSSLCertificate.importPkcs12` ya carga .p12/.pfx RC2 (Verifactu, TicketBAI) en Linux (incluido vModApache) y Android, donde antes fallaba con «Falló la importación del fichero...». En macOS ya funcionaba (solo se endurece la carga). iOS no usa OpenSSL y no se garantiza. Quitar workarounds como reconvertir certificados; vModApache en Linux ya no necesita `QT_PLUGIN_PATH`.

### 38.0-01 · Qt 6.8, OpenSSL 3.5 LTS y mínimos de sistema operativo
ALTA · Requisito/entorno · 38.0 · Plan: ENTORNO
- **Cambio**: todos los componentes y plataformas pasan a Qt 6.8 LTS y OpenSSL 3.5 LTS (baja de la serie 3.6, misma ABI; iOS y web no usan OpenSSL). Mínimo macOS 12 (binarios universales); vClient iOS exige iOS 16 (con 14/15 no se instala ni actualiza). Windows 10 y Server 2019 dejarán de soportarse en 39 o 40.
- **Detectar**: SO de usuarios y servidores.
- **Acción**: actualizar dispositivos antes de migrar; planificar Windows 11 / Server 2022.
- **Fuente**: 38/velneo/requerimientos-de-velneo

### 38.0-02 · Rejilla estándar: panel de configuración
MEDIA · Cambio de comportamiento · 38.0 · Plan: B9, P1
- **Cambio**: propiedades nuevas de tipo fórmula (vacía = permitido) `Permitir configurar rejilla`, `Permitir mover columnas` (pasa de booleana a fórmula), `Permitir ocultar columnas`, `Permitir añadir columnas de campo`, `Permitir filtros avanzados`, `Permitir agrupación`, `Permitir guardar configuración por usuario`, `Ocultar columna agrupada` y `Agrupaciones colapsadas por defecto` (vacías = se oculta / colapsadas). Se evalúan una vez al abrir la lista, tras el pre-init; solo limitan al usuario: una configuración guardada se sigue aplicando y los comandos del programador no cambian. Al migrar: `Permitir mover columnas` = 0 si no estaba activada (vacía si lo estaba), `Permitir filtros avanzados` = 0; el resto quedan permitidas y se activan en cuanto la app incluya la acción `Rejilla: Mostrar/Ocultar panel de configuración`. Nuevos comandos `Interfaz: guardar/aplicar configuración de usuario de rejilla` (el de aplicar también convierte la configuración de una rejilla avanzada a estándar). Columna: nuevas `Ordenar como` (Automático al migrar), `Formato imagen cuerpo` y `Permitir filtros avanzados/agrupación`; `Radio círculo` pasa a fórmula (0 → vacía, se ajusta a la celda). Un proyecto guardado tras migrar no se abre con versiones anteriores.
- **Detectar**: rejillas estándar y acciones con ese comando.
- **Acción**: poner a 0 las «Permitir…» en rejillas no personalizables (masivo: menú Objetos); guardar copia del proyecto antes de guardarlo en 38.
- **Fuente**: 38/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla

### 38.0-03 · API JS de edición: renumeración de propiedades de Rejilla y Columna
ALTA · Cambio de comportamiento · 38.0 · Plan: B5, K3
- **Cambio**: los enums de propiedades de Rejilla y de Columna se reordenan enteros (Columna inserta además `Ordenar como` en el 14; p. ej. el 16 es ahora la fuente del cuerpo y el color del cuerpo pasa al 17). Los proyectos migran solos, pero índices fijos en `VObjectEdit.setProperty(N,…)`/`propertyData(N)` apuntan a otra propiedad. Desde JS, `setProperty` no aplica el criterio del inspector (se puede asignar en cualquier orden, como en 37); solo rechaza si el proyecto está bloqueado o heredado, o al cambiar el tipo de una tabla con datos. Por MCP/API REST/Asistente IA sí rechaza propiedades ocultas o deshabilitadas en el inspector (false + `lastError()`).
- **Detectar**: índices numéricos sobre objetos Rejilla/Columna en extensiones o scripts.
- **Acción**: usar constantes por nombre (`epRejilla_*`, `epColumna_*`) en vez de números; comprobar el retorno; por MCP, asignar en orden (tabla antes que Origen).

### 38.0-04 · La rueda no cambia controles sin foco
MEDIA · Cambio de comportamiento · 38.0 · Plan: B5, K3, P5
- **Cambio**: en Edición numérica, edición de maestro, Combobox, Fecha/Hora, Rueda, CoverFlow, `dataCatcherEdit` y similares, la rueda solo cambia el valor con foco; si no, desplaza el formulario. No hay API JS (`setWheelEnabled`) ni comando para cambiarlo.
- **Detectar**: scripts que ponían `buttonSymbols` a `VBoundFieldEdit.NoButtons` contra la rueda.
- **Acción**: retirar esos workarounds y avisar a los usuarios.

## 4. Entradas (parte 3 de 3)
### 38.0-05 · Clic en cabecera vertical lanza «Item: cambio de seleccionado»
MEDIA · Cambio de comportamiento · 38.0 · Plan: B8, P1
- **Cambio**: la fila pasa a actual y se ejecuta el manejador una vez, igual que al pulsar la fila; antes no se lanzaba (con multiselección solo conmutaba la selección).
- **Detectar**: rejilla estándar con cabecera vertical visible (Modo ver cabeceras = Horizontal y vertical), con o sin multiselección, y esa conexión, en la propia rejilla o en el formulario que la muestra (conexión cuyo «Control» es el control de vista de datos con esa rejilla).
- **Acción**: comprobar que el manejador tolera ejecuciones extra.

### 38.0-06 · Variables especiales nuevas de procesos accesibles web nacen privadas
BAJA · Seguridad · 38.0 · Plan: P4
- **Cambio/Acción**: las creadas (o recreadas) en 38 desde «Variables especiales» nacen Privado y no salen en la API REST de instancia; las existentes no cambian. Desmarcar Privado si deben publicarse.

### 38.0-07 · Fuentes Roboto registradas siempre
BAJA · Cambio de comportamiento · 38.0 · Plan: B10, K2
- **Cambio/Acción**: se cargan siempre, en web y escritorio; antes en web nunca (salvo estilo por defecto) y en escritorio solo si estaba instalada (si no, sustituta). Revisar maquetación de CSS con `font-family: Roboto`; volver atrás solo en escritorio con la clave beta `disableCargaFuentesRoboto` (valor 5C2651064FD513925D32059BD1D3977532B58AB8; reiniciar el componente).

### 38.0-08 · `-platform vnc` solo escucha en 127.0.0.1
MEDIA · Seguridad · 38.0 · Plan: ENTORNO
- **Cambio**: antes escuchaba en todas las interfaces (Linux); ahora solo local (VNC no tiene autenticación ni cifrado). Disponible también en Windows y macOS.
- **Detectar**: scripts de arranque con `-platform vnc`.
- **Acción**: túnel SSH o VPN; en último caso `-platform vnc:listen=any`.
- **Fuente**: 38/velneo-vclient/funcionalidades-especificas/accesos-directos-y-vrl

### 38.0-09 · Instaladores Windows cambian parámetros de red
BAJA · Requisito/entorno · 38.0 · Plan: ENTORNO
- **Cambio/Acción**: los instaladores de vClient, vDataClient, vModApache y vServer para todos los usuarios amplían puertos dinámicos y reducen TIME_WAIT (`TcpTimedWaitDelay`, `StrictTimeWaitSeqCheck` en `Tcpip\Parameters`); no aplica a instalaciones por usuario y no bloquea las silenciosas. Quitar `netsh int ipv4 set dynamicport` y esos ajustes manuales de los despliegues y reiniciar los Windows Server tras instalar.
- **Fuente**: 38/velneo/requerimientos-de-velneo

### 38.0-10 · vLanzadera: botones sin HTML y assets web servidos por vServer
MEDIA · Cambio de comportamiento · 38.0 · Plan: ENTORNO
- **Cambio**: la vLanzadera 38 solo funciona con vServer 38. El texto del botón de proveedor sale literal (`<b>Entrar</b>` con etiquetas); las variables de proveedor con `SECRET` en el nombre se muestran enmascaradas y, si se dejan vacías al editar, se conserva el valor. Los assets WASM los sirve vServer (`/login/<X.Y.Z>/`, `/velneoWASM/<X.Y.Z>/`) sin descargar nada al arrancar; actualizar vClient web es un importador explícito (URL en `CUS_URL_PKG`, que sustituye a `CUS_URL_DES_WASM` y `CUS_URL_DES_HTTP`, o zip local); el paquete importado deja de usarse al actualizar vServer salvo «Fijar versión importada». Con vModApache hay que reenviar `/login` y `/velneoWASM` a vServer (arrancado con `/portHttp=`) y quitar `vLanzadera-rewrites.conf`, `vLanzadera-assets.conf`, el `LocationMatch` de assets y los assets del DocumentRoot.
- **Detectar**: parámetros de proveedores en vLanzadera con `<[a-z]+>`; parámetros `CUS_URL_DES_*`; configuración de Apache.
- **Acción**: quitar el HTML; actualizar Apache según el anexo; pasar la URL de descarga a `CUS_URL_PKG`.
- **Fuente**: 38/aplicacion-vlanzadera-y-login-social

### 38.0-11 · web.velneo.com obsoleto: lo sustituye /login de vServer
MEDIA · Eliminado/obsoleto · 38.0 · Plan: B10, K2
- **Cambio**: web.velneo.com desaparecerá; lo sustituye `/login` del servicio HTTPS (parámetros `instancia`, `appArgs`, `#run`).
- **Detectar**: URLs `web.velneo.com|net` en fórmulas, CSS o HTML (no comentarios).
- **Acción**: migrar a `https://<servidor>/login`.
- **Fuente**: 38/velneo/velneo-web

### 38.0-12 · VRL a minúsculas en conexiones seguras
BAJA · Cambio de comportamiento · 38.0 (la nota de resolución dice «desde la 37») · Plan: B10
- **Cambio/Acción**: la VRL `vatps://` se pasa a minúsculas para validar el certificado por dominio. Desde la 36, un host con mayúsculas podía dar error de huella digital o conectar con pantallas en blanco y vDataClient sin registros; la VRL guardada en el registro del SO se restauraba con sus mayúsculas. La búsqueda no distingue mayúsculas: revisar a ojo los snippets con mayúsculas en el host; usar hosts en minúsculas cubiertos por el certificado. Si la VRL sale de un campo o de una variable, el host está en los datos: revisarlo allí.

### 38.0-13 · Retirados Generador IA, «Generar objetos para ChatGpt», Documentador y Pomodoro
BAJA · Eliminado/obsoleto · 38.0 · Plan: B12
- **Cambio/Acción**: los sustituyen API REST de instancia, Asistente IA y Ver > Utilidades (Documentar proyecto, Pomodoro). Las extensiones Documentador y Pomodoro salen del catálogo, pero quien las tenga instaladas las conserva. Si hay objetos generados para ChatGpt (procesos o búsquedas accesibles web), valorar retirarlos y publicar con una ruta «Apirest instancia».
- **Fuente**: notas 38

### 38.0-14 · Velneo Web: correcciones que cambian resultados
MEDIA · Corrección que altera resultados · 38.0 (servicio web con cuerpo también en 37.4) · Plan: B11
- **Cambio**: en WASM, `currentDate()` ya no se queda en el día anterior pasada la medianoche (`currentTime()`/`currentDateTime()` ya iban bien); funciones remotas devuelven valor (la VRL debe usar el puerto web/WSS del servidor destino); numéricos leídos por puntero a singular de un plural ya no salen vacíos (las fechas sí salían); servicio web con cuerpo (POST/PUT/PATCH, form-data, parámetros en el cuerpo, también XMLHttpRequest de extensiones) ya se envía (antes error `'HEAPU8' was not exported`); `theMainWindow.setTitle()` y el título inicial ya cambian la pestaña del navegador.
- **Detectar**: solo si la app se despliega en Velneo Web.
- **Acción**: quitar workarounds específicos de web (p. ej. leer la fecha con `currentDateTime()`, recargar la página, GET en vez de POST) y volver a probar.
