---
name: migracion-velneo-v22-27
description: Catálogo de cambios de comportamiento, correcciones, obsolescencias y requisitos de Velneo 22.0–27.x con su plan de búsquedas. Uso interno de la skill migracion-velneo; no usar por sí sola.
when-to-use: Solo cuando la skill migracion-velneo indique cargar el bloque 22.0–27.x.
---

# Catálogo 22.0–27.x

Aplica solo las entradas cuya versión sea posterior a la de origen. Fuentes: notas de versión 25, 26 y 27 (`/NN/velneo/notas-de-la-version`) y registro de incidencias resueltas de 22.0–27.2 (las 22–24 no tienen notas de versión online).

## 1. Plan de búsquedas

- **B1** [22-01, 24-01, 25-04] · searchObjectsProperties({query:'\\b(tan|cosh|calcMD4|calcMD5|calcSHA1|calcSHA2|calcSHA3|getArraySize|getBoxName|getBoxVersion)\\s*\\(', regex:true, in:['properties'], limit:200})
- **B2** [24-03, 25-03, 27-03] · searchObjectsProperties({query:'sysSerie(Value|Total)|[oO]bject[nN]ame\\s*\\|=|QMYSQL', regex:true, in:['properties'], limit:200})
- **B3** [23-01, 24-01, 25-08, 27-03, 27-04] · searchObjectsProperties({query:'calculateHash|theRequest\\.(raw)?body\\s*\\(|QMYSQL|grabToImage|[\'"]use strict[\'"]|\\b(alert|confirm)\\s*\\(', regex:true, in:['script'], limit:200})
- **B4** [23-01, 24-03, 25-06, 26-04, 27-08, 27-09] · searchObjectsProperties({query:'^(mensaje|pregunta|interfazsetstylesheet|interfazsetstylesheet_tofilescript|configurarimpresoralogica|limpiarconfiguracionimpresoralogica|interfazprocesarpvc|interfazgetvariablelocal|interfazsetvariablelocal|interfazgetvariablelocal_itemarray|interfazsetvariablelocal_itemarray|ejecutarscript)$', regex:true, in:['properties'], limit:200})
- **B5** [25-01] · searchObjectsProperties({query:'^(cargarlista|ordenarlista|filtrarlista|seleccionarfichaporposicion|leerfichaseleccionada)$', regex:true, in:['properties'], limit:200})
- **B6** [26-03] · searchObjectsProperties({query:'^(interfazcancelar|interfazaceptar)$', regex:true, in:['properties'], limit:200})
- **B7** [27-05, 27-07] · searchObjectsProperties({query:'^(ejecutarproceso|dispararobjeto)$', regex:true, in:['properties'], limit:200}) → quedarse con las que cuelgan de triggers (`raizType`) o de procesos en 3º/4º plano.
- **B8** [24-02, 25-10, 27-09] · searchObjectsProperties({query:'^(tecla (pulsada|soltada)|key.?(press|release)|tap.?&?.?hold|hide|post.?ini)', regex:true, in:['properties'], limit:200}) → solo conexiones de evento (confirmar el valor exacto de la señal en los snippets).
- **B9** [27-11] · searchObjectsProperties({query:'^""$', regex:true, in:['properties'], limit:200}) → solo la propiedad Contenido de controles Visor HTML.
- **K1** [24-03] · BANCO: ficheros *.css, *.qss → buscar `[oO]bject[nN]ame\s*\|=`
- **K2** [24-04, 27-04] · BANCO: ficheros *.qml, *.js → buscar `import\s+QtQuick\.Controls\s+1\.|['"]use strict['"]|grabToImage`
- **K3** [23-01, 24-01, 25-08, 27-03] · BANCO: ficheros *.js → buscar `calculateHash|theRequest\.(raw)?body\s*\(|QMYSQL|\b(alert|confirm)\s*\(`
- **P1** [22-02] · PROPIEDAD: objetos tipo control → comprobar Formato local = Ninguno en controles de edición numérica (listar con searchObjectsProperties({type:'control', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P2** [25-02] · PROPIEDAD: objetos tipo lupa → comprobar Público = Sí; y rejillas, rejillas avanzadas y árboles con menú de contexto = por defecto / por defecto extendido (listar con searchObjectsProperties({type:'lupa', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P3** [25-05, 27-13] · PROPIEDAD: objetos tipo control → comprobar Seleccionable con tab = No en cajas de texto, cajas de texto enriquecido y controles con microscroller (listar con searchObjectsProperties({type:'control', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P4** [26-02, 27-11] · PROPIEDAD: objetos tipo control → Visor HTML sin toolbar con layout de ancho/alto por defecto (listar con searchObjectsProperties({type:'control', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P5** [26-05] · PROPIEDAD: objetos tipo campo → comprobar tipo = Tiempo (listar con searchObjectsProperties({type:'campo', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P6** [27-03] · PROPIEDAD: objetos tipo base de datos externa → comprobar driver = MySQL (listar con searchObjectsProperties({type:'base de datos externa', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P7** [27-05] · PROPIEDAD: objetos tipo proceso → comprobar plano = 4º y si pertenecen a proyectos heredados (listar con searchObjectsProperties({type:'proceso', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P8** [27-06] · PROPIEDAD: objetos tipo tabla → comprobar Reside en = Memoria (listar con searchObjectsProperties({type:'tabla', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P9** [27-12] · PROPIEDAD: objetos tipo rejilla → comprobar estilo Optimizado activado (listar con searchObjectsProperties({type:'rejilla', query:'.*', regex:true}) y abrir como mucho 3–4)
- **ENTORNO** [22-03, 25-06, 25-07, 25-09, 25-10, 26-01, 27-01, 27-02, 27-10] · no detectable en código → checklist de infraestructura.

## 2. Entradas (parte 1 de 3)
### 22-01 · tan() y cosh() devolvían valores incorrectos
ALTA · Corrección que altera resultados · 22.0 · Plan: B1
- **Cambio**: `tan` y `cosh` devolvían valores erróneos; desde la 22 dan el valor matemático correcto, así que los cálculos cambian.
- **Detectar**: llamadas reales `tan(`/`cosh(` en fórmulas de campos, columnas, procesos y propiedades; descartar identificadores que solo contienen el texto.
- **Acción**: revisar cálculos y datos persistidos con esas funciones; quitar compensaciones manuales si las hubo.

### 22-02 · Formato local de controles numéricos a "ninguno" al migrar desde la 21
ALTA · Corrección que altera resultados · 22.0 (corregido en 22.1) · Plan: P1
- **Cambio**: al editar con vDevelop 22.0 un proyecto de la 21, el formato local de los controles numéricos quedaba en "ninguno" (sin separadores de miles/decimales). La 22.1 corrige la migración 21 → 22.1 (y los proyectos de la 21 no editados con vDevelop 22.0), pero no repara lo ya guardado con la 22.0.
- **Detectar**: controles de edición numérica con Formato local = Ninguno en proyectos que pasaron por la 22.0. Velneo ofrecía la extensión "Localizador de formato local en controles de formulario" (localiza esos controles en proyectos 21 o 22).
- **Acción**: migrar directamente a 22.1 o superior sin pasar por vDevelop 22.0; si ya pasó, comprobar el formato local de cada control numérico y restablecerlo donde haga falta.

### 22-03 · vClient personalizado de Windows solo 64 bits
BAJA · Requisito/entorno · 22.0 · Plan: ENTORNO
- **Cambio**: el instalador de vClient personalizado instala 64 bits; en equipos de 32 bits (antes copiaba el resto de ficheros pero no vClient, sin avisar) o con Windows anterior a Vista avisa en lugar de instalar.
- **Detectar**: puestos con Windows de 32 bits o anterior a Vista.
- **Acción**: inventariarlos y planificar su sustitución o paso a 64 bits.

### 23-01 · Título por defecto de los mensajes = nombre de la aplicación
BAJA · Cambio de comportamiento · 23.0 · Plan: B4
- **Cambio**: los mensajes sin título (`Mensaje`/`Pregunta`, `alert`/`confirm` del API JavaScript y avisos internos de vClient, como clave duplicada o "La ficha tiene cambios") ya no muestran "Velneo vClient", sino el nombre de la aplicación del marco.
- **Detectar**: instrucciones `mensaje`/`pregunta` con el parámetro título vacío; `alert(`/`confirm(` en scripts.
- **Acción**: revisar manuales, capturas y automatizaciones que identifiquen ventanas por su título.

### 24-01 · Hash: SHA-3 estándar en lugar de Keccak; calc* obsoletas
ALTA · Cambio de comportamiento / Eliminado-obsoleto · 24.0 · Plan: B1, B3, K3
- **Cambio**: con Qt 5.9 se vio que el SHA-3 anterior era Keccak. Las nuevas `hashMD4/MD5/SHA1/SHA2/SHA3` devuelven valores estándar en minúsculas (`hashSHA3` ya no da lo mismo que la 23). `theApp.calculateHash()` (VApp) devuelve por defecto el mismo SHA-3 Keccak que la 23 y el estándar con los valores `VApp.Real_*` del enum de algoritmos (p. ej. `VApp.Real_Sha3_224`). `calcMD4/MD5/SHA1/SHA2/SHA3` quedan obsoletas; se mantuvieron para no romper la migración, es decir, conservan el resultado anterior (Keccak en SHA-3).
- **Detectar**: llamadas `calc*(` en fórmulas y `calculateHash` en JS; valorar si hay hashes guardados en tablas (contraseñas, firmas). Durante el desarrollo de la 24 hubo builds en las que `calcSHA3` daba SHA-3 estándar; comprobar con un valor conocido que la versión destino da Keccak antes de comparar con hashes guardados.
- **Acción**: migrar a `hash*()`; recalcular los SHA-3 almacenados o validarlos con `calculateHash()` en Keccak. Ojo: salida en minúsculas.

### 24-02 · "Tecla pulsada"/"Tecla soltada" empiezan a dispararse en objetos QML
MEDIA · Corrección que altera resultados · 24.0 · Plan: B8
- **Cambio**: estas señales no llegaban a los objetos QML que importan QtQuick 2.x (con QtQuick 1.1 sí); desde la 24 (Qt 5.9) sí, y manejadores que nunca se ejecutaban empiezan a hacerlo.
- **Detectar**: conexiones de evento a esas señales cuyo origen es un objeto QML con `import QtQuick 2.x` (descartar las de otros objetos).
- **Acción**: revisar que los manejadores hacen lo esperado o eliminar las conexiones sin uso.

### 24-03 · Selector CSS `objectName|=` deja de aplicar a los controles que empiezan por la cadena
MEDIA · Corrección que altera resultados · 24.0 · Plan: B2, B4, K1
- **Cambio**: hasta la 23 (Qt 5.6), `[objectName|='BTN_ACE']` funcionaba como prefijo (`^=`) y aplicaba a BTN_ACE, BTN_ACE_1, BTN_ACE_2…; desde la 24 (Qt 5.9) sigue el estándar CSS y solo aplica al identificador exacto (o seguido de guion), así que esos controles pierden el estilo.
- **Detectar**: `objectName\s*|=` (cualquier capitalización) en .css/.qss del banco o en fórmulas de hoja de estilo (`interfazsetstylesheet*`).
- **Acción**: sustituir `|=` por `^=` cuando se quiera filtrar por prefijo; comprobar visualmente los formularios afectados.

### 24-04 · Qt 5.9 y QtQuick Controls 2: Controls 1 en vía de obsolescencia
MEDIA · Eliminado/obsoleto · 24.0 · Plan: K2
- **Cambio**: llegan Qt 5.9.5 (Windows, Linux, macOS, Android e iOS) y QQC2 (estilos Default, Material y Universal); QQC1 se anuncia obsoleto (declarado en la 27, ver 27-04). QML guarda caché precompilada .qmlc/.jsc en disco.
- **Detectar**: `import QtQuick.Controls 1.x` en ficheros .qml del banco.
- **Acción**: planificar la migración a QtQuick.Controls 2.

### 25-01 · Leer campos en subproceso de lista sin seleccionar ni leer la ficha
ALTA · Cambio de comportamiento · 25.0 · Plan: B5
- **Cambio**: leer `#CAMPO` directamente en el subproceso de un comando de lista es erróneo y a veces funcionaba por casualidad (tras ordenar o filtrar). Con la ordenación en tercer plano de la 25 devuelve vacíos o valores incorrectos.
- **Detectar**: abrir el proceso de cada comando de lista y confirmar que su subproceso lee `#CAMPO` sin `seleccionarfichaporposicion` + `leerfichaseleccionada` previos; si los tiene, es falso positivo.
- **Acción**: insertar `Seleccionar ficha por posición (n)` + `Leer ficha seleccionada` antes de leer campos.
- **Fuente**: notas 25

### 25-02 · Lupas públicas añadidas automáticamente a menús de contexto y menú Filtros
MEDIA · Cambio de comportamiento · 25.0 · Plan: P2
- **Cambio**: las lupas públicas aparecen solas en los menús de contexto `por defecto`/`por defecto extendido` de rejillas, rejillas avanzadas y árboles, y en el nuevo menú en stock `Filtros`. En los menús en stock Lista y Lista extendida (y en vDataClient) la opción `Filtrar` se sustituye por el submenú `Filtros` (Igual a los seleccionados, Filtro por columna, Filtro por fórmula —el filtro anterior—, Quitar seleccionados, lupas públicas del origen y Deshacer filtro); los filtros por valor solo funcionan en rejillas y rejillas avanzadas.
- **Detectar**: lupas con Público activado y listas que usan esos menús por defecto.
- **Acción**: hacer privadas las lupas que no deba ver el usuario o usar menús de contexto propios; actualizar manuales que citen la opción Filtrar.
- **Fuente**: notas 25

### 25-03 · sysSerieValue y sysSerieTotal devuelven decimales
MEDIA · Cambio de comportamiento · 25.0 · Plan: B2
- **Cambio**: antes devolvían solo la parte entera (truncada) del valor de la serie; ahora incluyen los decimales. El texto de categoría de los gráficos de tarta puede mostrar muchos decimales.
- **Detectar**: uso en fórmulas de gráficos.
- **Acción**: formatear con `numberToString()`; revisar fórmulas que contaban con un entero.
- **Fuente**: notas 25

### 25-04 · Funciones de fórmula obsoletas ocultas en el asistente
MEDIA · Eliminado/obsoleto · 25.0 · Plan: B1
- **Cambio**: `getArraySize`, `getBoxName`, `getBoxVersion` y `calcMD4/MD5/SHA1/SHA2/SHA3` se ocultan del asistente y el autocompletado; siguen funcionando pero se eliminarán.
- **Detectar**: llamadas reales a esas funciones (no comentarios).
- **Acción**: sustituirlas: `hash*()` para las calc* (ver 24-01) y sus equivalentes actuales para el resto.

### 25-05 · "Seleccionable con tab" se respeta en cajas de texto
MEDIA · Corrección que altera resultados · 25.0 · Plan: P3
- **Cambio**: Caja de texto y Caja de texto enriquecido se tabulaban aunque la propiedad fuera 0; ahora el tabulador las salta y cambia el orden de navegación.
- **Detectar**: esos controles con Seleccionable con tab = No.
- **Acción**: activar la propiedad donde el usuario deba seguir llegando con el tabulador.

## 3. Entradas (parte 2 de 3)
### 25-06 · Configuración de impresora lógica no se guardaba en disco (25.0 y 25.1)
MEDIA · Corrección que altera resultados · 25.0 (corregido en 25.2) · Plan: B4, ENTORNO
- **Cambio**: en 25.0/25.1 la configuración de impresora lógica no persistía en el fichero de configuración.
- **Detectar**: uso de `configurarimpresoralogica`; además, versión de vClient desplegada.
- **Acción**: no desplegar 25.0 ni 25.1; reconfigurar las impresoras lógicas configuradas con ellas.
- **Fuente**: notas 25

### 25-07 · vModApache: modo SERVER multiinstancia y location
MEDIA · Cambio de comportamiento · 25.0 · Plan: ENTORNO
- **Cambio**: nuevo `VelneoMode SERVER` en la directiva location: las peticiones van directamente al servidor, que distingue instancias, y permite servir varias instancias de la misma aplicación (antes se confundían: `Cargar plurales`, variables globales, etc. devolvían datos de otra instancia o vacíos). Se corrige que el modo se aplicara a todos los location aunque estuviera en uno solo y que respondiera sin error a URL inexistentes.
- **Detectar**: `VelneoMode` en httpd.conf / configuración de vModApache; varios location contra instancias de la misma aplicación.
- **Acción**: declarar `VelneoMode` en cada location que lo necesite, usar SERVER para multiinstancia y probar las URL de la API (las rutas inexistentes ya dan error).

### 25-08 · theRequest.body() con POST de más de 8 KB
MEDIA · Corrección que altera resultados · 24.0 (HTTP) / 25.0 (HTTPS) · Plan: B3, K3
- **Cambio**: los cuerpos POST de más de 8 KB llegaban corruptos en vModApache (el inicio se sobrescribía con lo que pasaba de 8 KB, p. ej. JSON mal formado); corregido en 24.0 (HTTP) y 25.0 (HTTPS). Desde la 25.0 no hay límite si la petición trae `Content-Length`; sin ella, el máximo es 30 MB.
- **Detectar**: `theRequest.body()`/`theRequest.rawbody()` en scripts de servicios web, y apaños de troceo/reintento alrededor.
- **Acción**: retirar los apaños y probar con cuerpos grandes; enviar `Content-Length` si se superan 30 MB.

### 25-09 · ODBC Driver: numéricos de 5+ bytes e índices enlazados
MEDIA · Corrección que altera resultados · 25.0 · Plan: ENTORNO
- **Cambio**: en Velneo ODBC Driver, filtros (`WHERE campo > n`) por numéricos con signo de 5 o más bytes sin índice no devolvían nada (sin signo o con índice sí funcionaban); tablas con índices de campos enlazados a maestro cuyo id iba alfabéticamente antes que ID devolvían registros erróneos al vincularlas (p. ej. desde Access).
- **Detectar**: integraciones ODBC externas (p. ej. Access) y apaños como quitar el signo o crear índices solo para el ODBC.
- **Acción**: revalidar informes y vínculos externos por ODBC; retirar los apaños.

### 25-10 · Android 64 bits (beta) y API level 28
MEDIA · Requisito/entorno · 25.0 / 25.1 · Plan: B8, ENTORNO
- **Cambio**: vClient Android 64 bits (Android 8 y 9, beta, Qt 5.12) en la 25.0; en la 25.1 target API level 28 (exigido por Google Play), también en el instalador de vClient personalizado y en armv7. Incidencia: tap&hold (editar registro con el formulario asociado) no funcionaba en rejillas estándar en 64 bits hasta la 26.0.
- **Detectar**: conexiones de evento tap&hold en rejillas; dispositivos Android de 64 bits; apps publicadas en Google Play.
- **Acción**: probar en 64 bits, ofrecer clic/doble clic como alternativa antes de la 26.0 y regenerar con 25.1 o superior lo que se publique en Google Play.
- **Fuente**: notas 25

### 26-01 · Firma de ejecutables solo SHA-256: Windows 7 actualizado
MEDIA · Requisito/entorno / Seguridad · 26.0 · Plan: ENTORNO
- **Cambio**: desde la 22.0 los ejecutables de Windows llevan doble firma SHA-256 + SHA-1 (la SHA-1 para Windows 7/2008); en la 26.0 desaparece la SHA-1 y Windows 7/2008 sin actualizar no valida la SHA-256 de instalables y ejecutables.
- **Detectar**: equipos Windows 7, Windows Server 2008 o sin actualizar.
- **Acción**: actualizarlos o, mejor, migrar a un sistema soportado (ver 27-01).
- **Fuente**: notas 26

### 26-02 · Visor HTML ocupa todo el contenedor con layout por defecto (solo 26)
MEDIA · Cambio de comportamiento · 26.0 (revertido en 27.0) · Plan: P4
- **Cambio**: en la 26 el Visor HTML sin toolbar con layout por defecto ocupaba todo el contenedor; antes (Qt 5.6) y desde la 27 se expande solo hasta un tamaño mínimo por defecto, menor que el formulario si este es mayor. Con toolbar (siempre se expande) o layout Proporcional/Fijo no cambia. Comprobado en Windows y Linux.
- **Detectar**: Visores HTML sin toolbar con layout de ancho/alto por defecto.
- **Acción**: fijar layout Proporcional o Fijo.
- **Fuente**: notas 27

### 26-03 · "Interfaz: Cancelar" en el evento pre de un botón Aceptar
MEDIA · Cambio de comportamiento · 26.0 · Plan: B6
- **Cambio**: ejecutar `Interfaz: Cancelar` en el manejador pre de un botón cuyo comando es Aceptar provoca "Error al modificar la ficha de: …" (le pasó a vERP en ENT_M).
- **Detectar**: `interfazcancelar` dentro de manejadores conectados al evento pre de botones con comando Aceptar; en otros contextos es falso positivo.
- **Acción**: que el botón dispare un manejador propio que decida con If/Else entre `Interfaz: Cancelar` e `Interfaz: Aceptar`, y eliminar la conexión pre.
- **Fuente**: notas 26

### 26-04 · Limpiar impresora lógica limpia también el disco
BAJA · Corrección que altera resultados · 26.0 / 26.1 · Plan: B4
- **Cambio**: en la 26.1, `Limpiar impresora lógica` deja de limpiar a veces solo la memoria: ahora limpia siempre también el disco y la impresora no reaparece conectada al reiniciar. Desde la 26.0, `Limpiar` y `Configurar impresora lógica` ya no fallan con "el comando no se ejecuta en este contexto" cuando la impresora lógica no tiene impresora física asignada.
- **Detectar**: uso de `limpiarconfiguracionimpresoralogica` y `configurarimpresoralogica`.
- **Acción**: verificar que nada depende de que la configuración en disco sobreviva ni de aquel error; retirar apaños para impresoras lógicas sin impresora física.

### 26-05 · Campos tiempo anulables
BAJA · Cambio de comportamiento · 26.0 · Plan: P5
- **Cambio**: un campo Tiempo con valor puede volver a nulo; antes no.
- **Detectar**: campos Tiempo y código que les asigna vacío o nulo (`Modificar campo`).
- **Acción**: revisar fórmulas que comparan tiempos y nunca recibían nulo.

### 27-01 · Requisitos mínimos de sistema operativo y OpenSSL 1.1
ALTA · Requisito/entorno · 27.0 · Plan: ENTORNO
- **Cambio**: mínimos Windows 2012, macOS 10.12, Linux glibc 2.27 (Ubuntu 18, 64 bits) y Android 4.4 (32 y 64 bits). OpenSSL 1.1 en Windows, Linux y Android (TLS 1.3 en VATPS); la 1.0 ya no hace falta.
- **Detectar**: versiones de SO de servidores y puestos.
- **Acción**: actualizarlos antes de migrar e instalar OpenSSL 1.1 donde corresponda.
- **Fuente**: notas 27

### 27-02 · Apache 2.4.39 o superior para vModApache
ALTA · Requisito/entorno · 27.0 · Plan: ENTORNO
- **Cambio**: se requiere Apache 2.4.x con OpenSSL 1.1, es decir 2.4.39 como mínimo.
- **Detectar**: `httpd -v`.
- **Acción**: actualizar Apache antes de desplegar vModApache 27.
- **Fuente**: notas 27

### 27-03 · Ya no se distribuyen los plugins de MySQL
ALTA · Eliminado/obsoleto · 27.0 · Plan: B2, B3, K3, P6
- **Cambio**: por la licencia GPL, los instalables no incluyen QMYSQL; las conexiones a MySQL (bases de datos externas, `VSqlDataBase`/`VSqlQuery`) fallan.
- **Detectar**: bases de datos externas con driver MySQL y `QMYSQL` en scripts y fórmulas.
- **Acción**: compilar el plugin con las instrucciones de Qt 5.12 ("SQL Database Drivers") y desplegarlo junto a los ejecutables (Windows, Linux y macOS), o pedirlo a soporte.
- **Fuente**: notas 27

### 27-04 · QtQuick 2.12: Controls 1 obsoletos y nuevo motor JS
MEDIA · Eliminado/obsoleto / Cambio de comportamiento · 27.0 · Plan: B3, K2
- **Cambio**: QtQuick y Controls 2.12 con JIT y ECMAScript 7; QQC1 obsoleto (sigue funcionando de momento). Con Qt 5.12 `'use strict'` puede dar errores (al menos con WorkerScript) y `grabToImage()` falla si el ítem no está en el contenido de una ventana.
- **Detectar**: en .qml/.js, `import QtQuick.Controls 1.x`, `'use strict'` y `grabToImage`.
- **Acción**: migrar a Controls 2; probar los scripts con `'use strict'`; para `grabToImage`, reparentizar temporalmente el ítem en una ventana.
- **Fuente**: notas 27

### 27-05 · Procesos en 4º plano que antes no llegaban a ejecutarse
ALTA · Corrección que altera resultados · 27.0 · Plan: B7, P7
- **Cambio**: se ejecutan en contextos donde antes se ignoraban sin aviso (aparecían como ejecutados pero no hacían nada): proceso en 3º/4º plano que da de alta una ficha cuyo trigger de alta lanza un proceso en 4º (incluido un proceso del propio proyecto de datos lanzado desde una app); proceso en 3º/4º plano que ejecuta otro en 4º que a su vez lanza en 4º un proceso de un proyecto heredado.
- **Detectar**: `ejecutarproceso`/`dispararobjeto` con plano 4º dentro de triggers o de procesos en 3º/4º plano, y procesos en 4º de proyectos heredados.
- **Acción**: revisar si esos procesos producen efectos indeseados (duplicados, envíos).

## 4. Entradas (parte 3 de 3)
### 27-06 · Tablas en memoria sin comunicación ni transacción en el servidor
MEDIA · Cambio de comportamiento · 27.0 · Plan: P8
- **Cambio**: las operaciones sobre tablas en memoria (altas, bajas y edición en línea en rejillas editables, y comandos de proceso) ya no van al servidor ni abren transacción; hasta 4 veces más rápidas y funcionan en desconexiones puntuales (antes, con vClient desconectado, la rejilla no podía dar altas ni bajas). Esas transacciones nunca deshacían las operaciones en memoria.
- **Detectar**: tablas con Reside en = Memoria y procesos o rejillas editables (altas/bajas) sobre ellas.
- **Acción**: no depender de la transacción del servidor para sincronizarlas ni para deshacerlas; revisar lógica que contaba con un error de desconexión. Para trabajar más tiempo desconectado, ajustar el timeout de expulsión de enganches inactivos de vServer.

### 27-07 · Ejecutar proceso vs Disparar objeto desde un trigger
MEDIA · Cambio de comportamiento · 27.0 · Plan: B7
- **Cambio**: con `Ejecutar proceso` el proceso (origen ficha) recibe la ficha en memoria del trigger, con los cambios ya hechos en él, y `Modificar campo` la cambia; al terminar, el trigger continúa con esos cambios. Con `Disparar objeto` (manejador) recibe otra ficha y los cambios no llegan al trigger.
- **Detectar**: `dispararobjeto` en triggers sobre procesos con origen ficha que hacen `modificarcampo`.
- **Acción**: usar `Ejecutar proceso` cuando deba modificarse la ficha del trigger.

### 27-08 · Interfaz: Procesar y variables locales de vistas en dock (solo 27.0)
MEDIA · Corrección que altera resultados · 27.0 (corregido en 27.1) · Plan: B4
- **Cambio**: en 27.0 `Interfaz: Procesar` y Get/Set variable local de vista de datos no funcionaban si la vista estaba incrustada en un formulario declarado dock del marco y el comando se había editado con vDevelop 27.0 (cambia cómo se resuelve el identificador de control); los migrados de la 26 sin tocar seguían funcionando.
- **Detectar**: esos comandos dirigidos a vistas mostradas como dock del marco.
- **Acción**: no usar la 27.0; desplegar 27.1 o superior y revisar los comandos editados con vDevelop 27.0.
- **Fuente**: notas 27

### 27-09 · Script en Post inicializado de formulario abierto desde On hide (solo 27.0)
BAJA · Corrección que altera resultados · 27.0 (corregido en 27.1) · Plan: B4, B8
- **Cambio**: en 27.0, `Ejecutar script` en un manejador de Post inicializado (también en subformularios), en un formulario abierto con `Disparar objeto` desde un manejador de On hide, daba error o rompía vClient en Windows y Linux (no en macOS) (vERP ENT_M_ALT*).
- **Detectar**: formularios abiertos desde manejadores de On hide cuyo destino tiene manejador de Post inicializado con `ejecutarscript`.
- **Acción**: usar 27.1 o superior, o ejecutar el manejador antes de `Interfaz: Aceptar` en vez de en On hide.
- **Fuente**: notas 27

### 27-10 · VATPS en Android anterior a 6
MEDIA · Requisito/entorno / Seguridad · 27.0 (corregido en 27.1 para Android 4.4 y 5, 32 bits) · Plan: ENTORNO
- **Cambio**: con OpenSSL 1.1, Android < 6.0 no conectaba por VATPS en 27.0; la 27.1 lo restablece para Android 4.4 y 5 de 32 bits.
- **Detectar**: versión de Android de los dispositivos.
- **Acción**: desplegar 27.1 o superior y actualizar dispositivos antiguos.
- **Fuente**: notas 27

### 27-11 · Visor HTML con Contenido `""` y contenido asignado por JS
BAJA · Cambio de comportamiento · 27.0 · Plan: B9, P4
- **Cambio**: si Contenido es `""` (comillas literales) y luego se asigna contenido por JavaScript, el visor no muestra nada.
- **Detectar**: Visores HTML cuya fórmula de contenido es exactamente `""`; en otras propiedades es falso positivo.
- **Acción**: dejar Contenido vacío, sin comillas.
- **Fuente**: notas 27

### 27-12 · Rejillas nuevas con estilo Optimizado
BAJA · Cambio de comportamiento · 27.0 · Plan: P9
- **Cambio**: las rejillas y rejillas avanzadas nuevas se crean con estilo Optimizado (existe desde la 26), que calcula punteros y fórmulas en otro hilo; las existentes no cambian.
- **Detectar**: rejillas con Optimizado activo y fórmulas de columna que dependen del hilo principal (p. ej. variables locales de la vista).
- **Acción**: desactivar la optimización en esas rejillas.

### 27-13 · Shift+Tab en controles con microscrollers
BAJA · Cambio de comportamiento · 27.0 · Plan: P3
- **Cambio**: incidencia conocida: al retroceder con Shift+Tab no se respeta Seleccionable con tab = falso en los microscrollers.
- **Detectar**: controles con microscroller y Seleccionable con tab = No.
- **Acción**: probar el orden de tabulación inverso en esos formularios.
- **Fuente**: notas 27
