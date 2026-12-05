---
name: migracion-velneo-v32-34
description: Catálogo de cambios de comportamiento, correcciones, obsolescencias y requisitos de Velneo 32.0–34.x con su plan de búsquedas. Uso interno de la skill migracion-velneo; no usar por sí sola.
when-to-use: Solo cuando la skill migracion-velneo indique cargar el bloque 32.0–34.x.
---

# Catálogo 32.0–34.x
Aplica solo las entradas cuya versión sea posterior a la de origen. Fuentes: notas de versión y requerimientos 32, 33 y 34 (doc.velneo.com) y Jira VELNEO (fixVersion 32.0–34.2, texto público de resolución).

## 1. Plan de búsquedas
- **B1** [32.0-01, 32.0-03, 32.0-07, 33.0-12, 33.0-14, 34.0-29, 34.0-30, 34.0-33] · searchObjectsProperties({query:'vatp://|[?&]param=|theServerAdmin\.|AdminApi|libcrypto|libssl|\.dll\b|enableRetrocompatibildad|jsEngine|enableCustomPackSize|enableSombrasJSClass|optimizar(RejillasClient|FormulariosClientFormulas|Instruccion)', regex:true, in:['properties','script'], limit:200})
- **B2** [34.0-28] · searchObjectsProperties({query:'\b(readRegister|isFieldEmpty|loadFromData|findField)\s*\(', regex:true, in:['script'], limit:200})
- **B3** [32.0-06, 32.1-10, 32.1-11, 33.0-14, 33.0-15] · searchObjectsProperties({query:'^(crearmodificarfichadesdejson|crearmodificarlistadesdejson|compactartabla|vaciartabla|crearnuevafichamemoria|cambiopassword)$', regex:true, in:['properties'], limit:200})
- **B4** [33.0-13] · searchObjectsProperties({query:'^4º plano', regex:true, in:['properties'], limit:200}) → solo los lanzamientos en 4.º plano (el plano es un parámetro de la instrucción que lanza); `raizType`/`raizId` dicen desde dónde se lanzan, incluidos triggers.
- **B5** [32.1-11, 34.0-21] · searchObjectsProperties({query:'\bgetClientIP\s*\(|EVENT_PARAMS\s*\[\s*2\s*\]', regex:true, in:['properties'], limit:200})
- **B6** [33.0-18, 34.0-20, 34.0-26] · searchObjectsProperties({query:'^(gana\s*foco|ventana\s*(movida|redimensionada)|posterior\s*a\s*la\s*ejecuci.n)$', regex:true, in:['properties'], limit:200}) (señales, ancladas a su valor entero para no casar con textos como «Gana foco PVP»; «Posterior a la ejecución» es muy frecuente: si se trunca, lánzala aparte).
- **B7** [32.0-05, 33.0-17, 34.2-34] · searchObjectsProperties({query:'^(interfazsetstylesheet|interfazsetstylesheet_tofilescript)$|::item|:selected|word-?wrap', regex:true, in:['properties'], limit:200})
- **K1** [32.0-05, 33.0-17, 34.2-34] · BANCO: ficheros *.css / *.qss → buscar `::item|:selected|word-?wrap|color\s*:`
- **K2** [32.0-01, 33.0-14, 34.0-28, 34.0-29, 34.0-30] · BANCO: ficheros *.js → buscar `vatp://|[?&]param=|theServerAdmin\.|AdminApi|\b(readRegister|isFieldEmpty|loadFromData|findField)\s*\(`
- **P1** [32.0-08, 33.0-16, 33.0-17, 34.0-22, 34.0-23, 34.0-24, 34.0-25, 34.2-34] · PROPIEDAD: objetos tipo rejilla avanzada → comprobar estilo = Optimizado con columnas de fórmula, editable sin columna ID, Alto de grupos ≠ defecto, Estilo líneas de rejilla, Auto anchura = sí o columnas «Máximo disponible», Color texto cuerpo en columnas, menú de contexto propio (listar con searchObjectsProperties({type:'rejilla avanzada', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P2** [32.0-05, 32.0-07, 34.0-22, 34.0-23] · PROPIEDAD: objetos tipo rejilla → comprobar Tipo contenido pie = «Suma acumulada de toda la columna», estilo = Optimizado con columnas de fórmula, columnas de objeto texto enriquecido/dibujo (listar con searchObjectsProperties({type:'rejilla', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P3** [32.0-09, 33.0-18, 34.0-20] · PROPIEDAD: objetos tipo control → comprobar edición de maestro con botón menú que lanza localizador; botón con comando = Localizar maestro; controles dibujo/objeto dibujo (listar con searchObjectsProperties({type:'control', query:'.*', regex:true}) y abrir como mucho 3–4)
- **ENTORNO** [32.0-01, 32.0-02, 32.0-03, 32.0-04, 32.0-09, 33.0-12, 33.0-14, 33.1-19, 34.0-27, 34.0-29, 34.0-30, 34.0-31, 34.0-32] · no detectable en código → checklist de infraestructura.

## 2. Entradas (parte 1 de 3)
### 32.0-01 · VATPS (TLS/SSL) obligatorio por defecto en vServer
ALTA · Requisito/entorno · 32.0 · Plan: B1, K2, ENTORNO
- **Cambio**: todos los vServer arrancan con VATPS aunque no tengan suscripción; arrancar sin SSL (`/nossl`) queda como parámetro no documentado. Afecta a vClient, vDevelop, vAdmin, vModApache y VRL `vatp://`.
- **Detectar**: literal `vatp://` en fórmulas, variables, scripts o `theApp`; descarta comentarios. Fuera del código: .ini, accesos directos, config de vModApache.
- **Acción**: cambiar VRL a `vatps://`; en Linux asegurar OpenSSL 1.1. Clientes anteriores a la 33.1: ver 33.1-19.
- **Fuente**: VELNEO-13400 · notas 32 · 32/velneo-vserver/funcionalidades/protocolo-vatps

### 32.0-02 · Nuevo protocolo de login: no se envía el hash de la contraseña
MEDIA · Seguridad · 32.0 · Plan: ENTORNO
- **Cambio**: se pide un token de autorización de un solo uso y se envía un token de acceso (hay CVE para versiones anteriores). Clientes 32 siguen conectando a servidores 31 o anteriores. Afecta a VRL con `/token` y vRemoteFunction.
- **Detectar**: no detectable; componentes externos o versiones mixtas cliente/servidor contra vServer ≥ 32.
- **Acción**: actualizar a la vez servidor y todo lo que conecta; volver a probar login por VRL y por `/token`.
- **Fuente**: VELNEO-10185 · notas 32

### 32.0-03 · Funciones remotas bloqueadas desde clientes de versiones anteriores
ALTA · Cambio de comportamiento · 32.0 · Plan: B1, ENTORNO
- **Cambio**: vServer 32 rechaza por defecto funciones remotas llamadas desde Velneo ≤ 31, salvo que exista la clave beta `enableRetrocompatibildadFuncionesRemotas`. Según notas internas, esos usuarios deben tener contraseña.
- **Detectar**: B1 solo ve si la app ya escribe la clave; el riesgo son llamadores externos ≤ 31.
- **Acción**: actualizar los llamadores. Si no se puede, crear en 3er plano la clave con `Configuración de sistema: Escribir cadena de texto("Velneo","beta","enableRetrocompatibildadFuncionesRemotas","3BFD2F9B103174596FF78C23CE8DDE77EC917BEA")` y usar usuarios con contraseña.
- **Fuente**: VELNEO-13434 · notas 32

### 32.0-04 · Licencias activadas desde vAdmin (código VLS); vActivator fuera del instalable
ALTA · Requisito/entorno · 32.0 · Plan: ENTORNO
- **Cambio**: las licencias se activan desde vAdmin con código `VLS-XXXX-XXX`; vActivator deja de instalarse con vServer. El código antiguo solo vale para servidores ≤ 31.
- **Detectar**: no detectable; procedimientos de instalación que usen vActivator.
- **Acción**: obtener el código VLS en Mi Velneo y activar desde vAdmin; revisar scripts de instalación (ver 34.0-31).
- **Fuente**: VELNEO-13250 · VELNEO-13043 · 32/velneo-vadmin/activacion-de-licencias-de-velneo-vserver

### 32.0-05 · CSS de ítem de rejilla aplicada a columnas de objeto texto enriquecido y dibujo
MEDIA · Corrección que altera resultados · 32.0 · Plan: B7, K1, P2
- **Cambio**: la CSS de ítem de rejilla, que antes no se aplicaba a esas columnas, ahora sí; con wordwrap los textos largos pueden partirse distinto.
- **Detectar**: rejillas con columnas de campos objeto texto enriquecido u objeto dibujo y CSS (propiedad, `interfazsetstylesheet` o banco) con `QTableView::item`, `::item` o `word-wrap`. Sin esas columnas, descartar.
- **Acción**: revisar visualmente; ajustar la CSS o excluir esas columnas.
- **Fuente**: VELNEO-12639 · notas 32

### 32.0-06 · Claves de JSON sin distinguir mayúsculas al crear o modificar ficha o lista
MEDIA · Cambio de comportamiento · 32.0 · Plan: B3
- **Cambio**: en `Crear o modificar ficha/lista desde JSON` (y equivalentes JS) las claves se convierten a identificador sin distinguir mayúsculas y admiten símbolos como espacios; claves que antes se ignoraban ahora se asignan a campos.
- **Detectar**: comandos `crearmodificarfichadesdejson` / `crearmodificarlistadesdejson`; confirmar si el JSON de origen trae claves con otras mayúsculas o espacios que debían ignorarse. Si el JSON lo monta el propio proceso con claves iguales a los identificadores de campo (p. ej. `jsonAddToObject(JSN, "REF", …)`), no hay riesgo: descartar. El riesgo está en el JSON externo que se pasa sin transformar.
- **Acción**: filtrar o renombrar en origen las claves que no deban importarse y comprobar los registros resultantes.
- **Fuente**: VELNEO-12157 · 32/velneo-vdevelop/.../proceso/base-de-datos/listas

### 32.0-07 · Totales de pie de rejilla en 3er plano con la clave beta optimizarRejillasClient
MEDIA · Cambio de comportamiento · 32.0 · Plan: B1, P2
- **Cambio**: con la clave activa, los pies «Suma acumulada de toda la columna» ordenables en 3er plano se calculan en el servidor (no los de fórmula, puntero singular de plural, indirecto virtual/real, hermano o maestro ExtVirtual).
- **Detectar**: solo aplica si se escribe `optimizarRejillasClient` en la rama beta (B1) y hay rejillas con pie acumulado (P2).
- **Acción**: no usar variables locales en fórmulas de pie; comprobar que los totales cuadran.
- **Fuente**: VELNEO-12446 · notas 32

### 32.0-08 · Rejilla avanzada optimizada: se refrescan columnas de fórmula
MEDIA · Corrección que altera resultados · 32.0 · Plan: P1
- **Cambio**: con estilo Optimizado, las columnas de fórmula se refrescan al cambiar un campo que interviene; antes podían quedar desfasadas.
- **Detectar**: rejillas avanzadas Optimizado con columnas de fórmula y refrescos manuales añadidos como apaño.
- **Acción**: quitar los refrescos manuales y revisar rendimiento.
- **Fuente**: VELNEO-9441 · velneo-vdevelop/.../proyecto-de-aplicacion/rejilla-avanzada

### 32.0-09 · Ralentización de controles dibujo en macOS Ventura con Apple Silicon
BAJA · Requisito/entorno · 32.0 · Plan: P3, ENTORNO
- **Cambio**: la primera vez que se muestra un formulario con dibujo la interfaz se ralentiza unos segundos (Velneo lo atribuye al SO). Solo si se despliega en macOS ARM. Informativo: probar en el equipo destino.
- **Fuente**: notas 32

### 32.1-10 · Compactar y vaciar tabla vuelven a funcionar en servidores licenciados
BAJA · Corrección que altera resultados · 32.1 · Plan: B3
- **Cambio**: en 32.0 `compactartabla`/`vaciartabla` (y opciones de vDataClient) solo funcionaban en cloud o con suscripción. Si aparecen, no quedarse en 32.0.
- **Fuente**: VELNEO-14106 · notas 32

### 32.1-11 · getClientIP vacío dentro de Crear nueva ficha en memoria (regresión 32.0)
BAJA · Corrección que altera resultados · 32.1 · Plan: B3, B5
- **Cambio**: en 32.0 `getClientIP` devolvía vacío en el subproceso de `crearnuevafichamemoria`; corregido en 32.1. Confirmar que la llamada está dentro de ese subproceso y quitar apaños que asuman vacío.
- **Fuente**: VELNEO-14173

### 33.0-12 · Fin de los ejecutables Windows de 32 bits
ALTA · Eliminado/obsoleto · 33.0 · Plan: B1, ENTORNO
- **Cambio**: la 32 fue la última con ejecutables de 32 bits; desde la 33 todo es 64 bits y se exige Windows 8.1 o superior de 64 bits.
- **Detectar**: carga de DLL nativas, ActiveX o plugins de 32 bits; `libcrypto-1_1.dll`/`libssl-1_1.dll` sin `-x64`. Inventariar puestos de 32 bits.
- **Acción**: migrar puestos a Windows 64 bits y sustituir librerías de terceros por x64.
- **Fuente**: notas 33 · 33/velneo/requerimientos-de-velneo

## 3. Entradas (parte 2 de 3)
### 33.0-13 · 4º plano: gestor de colas, ejecución en paralelo y persistencia en disco
ALTA · Cambio de comportamiento · 33.0 · Plan: B4
- **Cambio**: antes había un único hilo secuencial y la cola se perdía al parar. Ahora hay gestor de colas: 9 colas por defecto en paralelo entre sí, guardadas en disco y reanudadas al arrancar (parámetros `/queues=X`, `nqueues`, `queueSecondsWaitDelay`; nuevo objeto Cola).
- **Detectar**: `ejecutarproceso`/`dispararobjeto` en 4º plano (también desde triggers); confirmar si dependen del orden global o no son idempotentes. Los de 1º–3º plano son falso positivo.
- **Acción**: asignar la misma Cola a los que deban ir en serie; hacerlos idempotentes (pueden reejecutarse tras reinicio); ajustar `/queues`. Sin confirmar: la página de proceso de la doc 33 aún dice que la cola se pierde; se toma como válida la persistencia.
- **Fuente**: VELNEO-14393 · VELNEO-14394 · VELNEO-14773 · 33/velneo-vdevelop/.../cola

### 33.0-14 · Política de contraseñas en vServer: regex e historial
MEDIA · Seguridad · 33.0 · Plan: B1, B3, K2, ENTORNO
- **Cambio**: el servidor puede validar contraseñas con regex y mensaje propio e impedir repetirlas; si está configurado, los cambios que no cumplan se rechazan.
- **Detectar**: `cambiopassword` o scripts que creen usuarios o cambien contraseñas con la AdminApi (`importApi("AdminApi")`, `theServerAdmin`, `VUser`); confirmar si gestionan el error de retorno.
- **Acción**: gestionar y mostrar el error; alinear contraseñas generadas con la política.
- **Fuente**: VELNEO-11901 · VELNEO-15177 · v/33/velneo-vserver/.../parametros-configurables-de-velneo-vserver

### 33.0-15 · Crear o modificar lista desde JSON actualiza campos objeto vacíos
MEDIA · Corrección que altera resultados · 33.0 · Plan: B3
- **Cambio**: antes, un campo objeto vacío en el JSON no se actualizaba en ciertos tipos; ahora sí y puede quedar vacío.
- **Detectar**: `crearmodificarlistadesdejson` sobre tablas con campos objeto (texto, texto enriquecido, imagen, binario) y JSON que los envíe vacíos.
- **Acción**: para conservar el valor, no enviar esa clave.
- **Fuente**: VELNEO-15029 · v/33/velneo-vdevelop/.../listas#crear-o-modificar-lista-desde-json

### 33.0-16 · Rejilla avanzada: pegar (Ctrl+V) ya no modifica las filas marcadas
MEDIA · Corrección que altera resultados · 33.0 · Plan: P1
- **Cambio**: sin el campo ID en las columnas, pegar modificaba los registros marcados con el portapapeles; ya no.
- **Detectar**: rejillas avanzadas editables sin columna ID.
- **Acción**: revisar datos que pudieran haberse alterado y avisar a los usuarios.
- **Fuente**: VELNEO-14881 · velneo-vdevelop/.../rejilla-avanzada

### 33.0-17 · Rejilla avanzada: alto de grupos, CSS de fila seleccionada y estilos de línea
BAJA · Corrección que altera resultados · 33.0 · Plan: B7, K1, P1
- **Cambio**: se pintan todos los registros sea cual sea el alto de grupos; la CSS de fila seleccionada se aplica a todos los tipos de campo; vuelven todos los estilos de línea. Revisar aspecto visual si hay Alto de grupos ≠ defecto, CSS con `:selected` o estilo de líneas.
- **Fuente**: VELNEO-10288 · VELNEO-14256 · VELNEO-14154

### 33.0-18 · Edición de maestro: la ganancia de foco tras el localizador lee el valor nuevo
ALTA · Cambio de comportamiento · 33.0 · Plan: B6, P3
- **Cambio**: al cerrar el localizador lanzado desde el botón menú de una edición de maestro, la ganancia de foco devuelve ya el maestro elegido (en 31 el anterior). «No se hará»: se mantiene.
- **Detectar**: conexión de evento «Gana foco» sobre edición de maestro con botón localizador cuyo manejador guarda el «valor anterior». Gana foco en otros controles es falso positivo.
- **Acción**: capturar el valor previo en otro evento (p. ej. carga del registro) o compararlo con el valor en disco.
- **Fuente**: VELNEO-16067

### 33.1-19 · Paso obligatorio por la 33.1 para migrar clientes de VATP a VATPS
ALTA · Requisito/entorno · 33.1 · Plan: ENTORNO
- **Cambio**: desde 33.1, vClient que no conecta por `vatp://` reintenta por `vatps://`. `/vatp33` arranca el servidor sin VATPS para que vUpdater actualice clientes antiguos y solo funciona en 33.1.
- **Detectar**: no detectable; accesos directos e instalables con `vatp://` y versión de los vClient instalados.
- **Acción**: 1) servidor 33.1 con `/vatp33`; 2) vUpdater actualiza clientes; 3) reiniciar sin `/vatp33`; 4) desde la 34, accesos directos a `vatps://`.
- **Fuente**: VELNEO-15435 · notas 33

### 34.0-20 · Botón Localizar maestro: el evento posterior vuelve a dispararse al cerrar el localizador
MEDIA · Corrección que altera resultados · 34.0 · Plan: B6, P3
- **Cambio**: en 32 y 33 el evento posterior se lanzaba al pulsar, antes de cerrar el localizador; en 34 vuelve a ser tras cerrarlo, como en 31. Desde ≤ 31 no hay cambio.
- **Detectar**: botón con comando Localizar maestro y conexión «Posterior a la ejecución» cuya lógica se adaptó a 32/33. (Localizar maestro es comando del botón, no instrucción: revisar por P3.)
- **Acción**: retirar el apaño.
- **Fuente**: VELNEO-16175 · v/34/velneo-vdevelop/.../controles-de-entrada/boton#localizar-maestro

### 34.0-21 · EVENT_PARAMS en rejilla avanzada: la posición 2 devuelve la columna pulsada
MEDIA · Corrección que altera resultados · 34.0 · Plan: B5
- **Cambio**: la posición 2 devolvía siempre 0; ahora la columna pulsada, como en la rejilla estándar.
- **Detectar**: `EVENT_PARAMS[2]` en manejadores conectados a rejillas avanzadas (en rejilla estándar, falso positivo).
- **Acción**: revisar la lógica que asumía 0 o esquivaba el fallo.
- **Fuente**: VELNEO-15718 · v/34/velneo-vdevelop/.../variable-local#event_params

### 34.0-22 · Rejillas optimizadas: recalculan fórmulas de columna al modificar campos desde un manejador
MEDIA · Corrección que altera resultados · 34.0 · Plan: P1, P2
- **Cambio**: antes no se refrescaba la columna (o solo la primera celda en rejilla estándar) cuando un manejador modificaba un campo de la fórmula; ahora se recalcula.
- **Detectar**: rejilla o rejilla avanzada Optimizado con columnas de fórmula y manejadores que modifican esos campos seguidos de refrescos forzados.
- **Acción**: quitar refrescos forzados añadidos como apaño y comprobar rendimiento.
- **Fuente**: VELNEO-11732

### 34.0-23 · Filtro nativo de rejillas: 64 caracteres, fórmulas en optimizado y tablas estáticas
MEDIA · Corrección que altera resultados · 34.0 (orden en 34.1) · Plan: P1, P2
- **Cambio**: en alfabéticos se comparan 64 caracteres en vez de 32; en optimizado se cargan todos los valores de columnas de fórmula; no se repiten valores de tabla estática. En 34.1, ordenar tras filtrar solo reordena el resultado del filtro (desde la 32 lo cambiaba).
- **Detectar**: rejillas con columnas alfabéticas largas, de fórmula o de tabla estática donde se use el filtro nativo.
- **Acción**: avisar a los usuarios de que el filtro puede dar resultados distintos (más precisos).
- **Fuente**: VELNEO-15735 · VELNEO-10570 · VELNEO-15936 · VELNEO-16783

## 4. Entradas (parte 3 de 3)
### 34.0-24 · Rejilla avanzada: anchos Fijo e Interactivo respetados con auto-anchura
MEDIA · Cambio de comportamiento · 34.0 · Plan: P1
- **Cambio**: con Auto anchura o alguna columna «Máximo disponible», las columnas Fijo/Interactivo mantienen el ancho de diseño y las de máximo crecen proporcionalmente; el usuario no puede redimensionar una Fijo.
- **Detectar**: rejillas avanzadas con Auto anchura = sí o columnas «Máximo disponible».
- **Acción**: revisar maquetación y ajustar anchos de diseño.
- **Fuente**: VELNEO-16187

### 34.0-25 · Rejilla avanzada: selector de columnas visibles pasa al menú de contexto
BAJA · Eliminado/obsoleto · 34.0 · Plan: P1
- **Cambio**: se quitan el botón de cabecera y la columna de foco; «Columnas a mostrar» pasa al menú de contexto. Si la rejilla tiene menú de contexto propio, garantizar el acceso a esa opción y actualizar manuales.
- **Fuente**: VELNEO-14747 · notas 34

### 34.0-26 · Cuadros de diálogo: señales ventana movida y ventana redimensionada
MEDIA · Corrección que altera resultados · 34.0 · Plan: B6
- **Cambio**: en formularios abiertos como diálogo estas señales se disparan ahora de forma consistente; los manejadores pueden ejecutarse más veces.
- **Detectar**: conexiones «Ventana movida»/«Ventana redimensionada» en formularios que se abren en diálogo.
- **Acción**: manejadores ligeros e idempotentes; evitar bucles al cambiar tamaño o posición.
- **Fuente**: VELNEO-14223 · velneo-vdevelop/.../conexion-de-evento#ventana-movida

### 34.0-27 · Tareas programadas: orden por hora programada y no por creación
MEDIA · Corrección que altera resultados · 34.0 · Plan: ENTORNO
- **Cambio**: si una tarea se alarga y hay otras pendientes cercanas, se ejecutan por hora programada (antes por creación). No detectable en código: revisar dependencias entre tareas en vAdmin.
- **Fuente**: VELNEO-14163 · v/33/velneo-vadmin/tareas

### 34.0-28 · API JS: readRegister sin tabla, isFieldEmpty con campo inexistente, loadFromData sin setTable
BAJA · Cambio de comportamiento · 34.0 · Plan: B2, K2
- **Cambio**: `readRegister()` sin tabla no se ejecuta (antes rompía); `isFieldEmpty()` con índice inválido (p. ej. -1 de `findField`) ya no rompe; `loadFromData()` toma la tabla de la lista virtual sin `setTable()`. Validar retornos (`findField` puede dar -1) y no depender de que falle.
- **Fuente**: VELNEO-9368 · VELNEO-10756 · VELNEO-16124

### 34.0-29 · vModApache: reconexión diferida y theServerAdmin propio de cada location
MEDIA · Corrección que altera resultados · 34.0 · Plan: B1, K2, ENTORNO
- **Cambio**: si vServer no estaba al arrancar Apache, la sucursal no reconectaba nunca; ahora reintenta en la siguiente petición. `theServerAdmin` deja de ser global y es propio de cada location; `getUserByName()` ya no da error 1 si el location no es el último.
- **Detectar**: `theServerAdmin.` en scripts que corren en vModApache (en vClient, falso positivo); configs con varios `<Location>`.
- **Acción**: quitar reinicios de Apache usados como apaño y probar con varios locations.
- **Fuente**: VELNEO-15875 · VELNEO-15411 · v/34/velneo-vmodapache/que-es-velneo-vmodapache

### 34.0-30 · API REST de vERP: el parámetro «param» pasa a «params»
ALTA · Cambio de comportamiento · 34.0 · Plan: B1, K2, ENTORNO
- **Cambio**: cambia el parseo del parámetro `param`, que pasa a llamarse `params`.
- **Detectar**: URLs o llamadas a la API REST de vERP con `param=` en soluciones que heredan de vERP o consumidores externos; `param=` hacia otras APIs es falso positivo.
- **Acción**: renombrar a `params` en todos los consumidores.
- **Fuente**: notas 34 · 34/velneo-verp/documentacion-del-apirest

### 34.0-31 · vServer ya no admite vActivator ni licencias antiguas
ALTA · Eliminado/obsoleto · 34.0 · Plan: ENTORNO
- **Cambio**: vServer 34 solo admite activación desde vAdmin con código VLS. Activar así antes de poner la 34 o posterior en producción; revisar procedimientos que usen vActivator.
- **Fuente**: VELNEO-14781 · 32/velneo-vadmin/activacion-de-licencias-de-velneo-vserver

### 34.0-32 · Requisitos 32–34: OpenSSL 1.1, CPU con AVX2 y sistemas mínimos
MEDIA · Requisito/entorno · 34.0 (vigente desde 32/33) · Plan: ENTORNO
- **Cambio**: OpenSSL 1.1 para VATPS y visor HTML (en Linux hay que instalarlo); CPU x86-64 con SSE 4.2 y AVX2; vServer en Windows Server 2016+ o Debian/Ubuntu con kernel 5.0 y GLIBC 2.27; clientes Windows 8.1 64 bits y macOS 10.13. En 34, sin librerías SSL aparece «No es posible la conexión por vatps…». Sin confirmar si AVX2 y mínimos son nuevos respecto a la 31.
- **Acción**: verificar hardware y SO de servidores y puestos; instalar OpenSSL 1.1.x en Linux.
- **Fuente**: VELNEO-14787 · 34/velneo/requerimientos-de-velneo · 32/velneo/requerimientos-de-velneo

### 34.0-33 · Claves beta de rendimiento eliminadas o sin efecto
BAJA · Eliminado/obsoleto · 34.0 (enableCustomPackSize en 33.0) · Plan: B1
- **Cambio**: `enableCustomPackSize` (33) y `jsEngineReuse` (34) ya no se activan aunque existan; `enableSombrasJSClass` sale de las notas desde la 33. Siguen documentadas `optimizarRejillasClient`, `optimizarFormulariosClientFormulas`, `optimizarInstruccion` y `jsEngine`.
- **Detectar**: escritura en la rama `beta` (Configuración de sistema: Escribir cadena de texto) con esos literales.
- **Acción**: retirar las obsoletas y comprobar en la 38 si las demás siguen haciendo falta.
- **Fuente**: VELNEO-15424 · VELNEO-14193 · notas 32 · notas 34

### 34.2-34 · Rejilla avanzada: el color de fuente de la columna manda frente a la CSS
BAJA · Corrección que altera resultados · 34.2 · Plan: B7, K1, P1
- **Cambio**: si la columna tiene Color texto cuerpo, la CSS ya no lo pisa (regresión anterior a 34.2). Revisar colores donde columna y CSS fijen color y decidir cuál manda.
- **Fuente**: VELNEO-17001
