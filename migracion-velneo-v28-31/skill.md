---
name: migracion-velneo-v28-31
description: Catálogo de cambios de comportamiento, correcciones, obsolescencias y requisitos de Velneo 28.0–31.x con su plan de búsquedas. Uso interno de la skill migracion-velneo; no usar por sí sola.
when-to-use: Solo cuando la skill migracion-velneo indique cargar el bloque 28.0–31.x.
---

# Catálogo 28.0–31.x
Aplica solo las entradas cuya versión sea posterior a la de origen. Fuentes: notas de la versión 28–31 (doc.velneo.com/NN/velneo/notas-de-la-version) y documentación de cada objeto.

## 1. Plan de búsquedas
- **B1** [29-03] · searchObjectsProperties({query:'^(ejecutarscript|ejecutarfilescript)$', regex:true, in:['properties'], limit:200})
- **B2** [29-04, 31-03, 29-10, 31-01, 31-06] · searchObjectsProperties({query:'^(pedirdato|lanzaraplicacion|interfazsetstylesheet|interfazsetstylesheet_tofilescript|settingssetstring)$', regex:true, in:['properties'], limit:200})
- **B3** [29-03, 29-12, 29-14, 30-01, 30-02, 30-03, 31-04] · searchObjectsProperties({query:'new\s+(XMLHttpRequest|VByteArray)|VClipboard|VSSLInfo|addSslException|setPeerVerifyMode|\.setStatus\s*\(|\bprompt\s*\(|mainProjectInfo\s*\(|VImage|\.(saveToData|loadFromData)\s*\(|\(currentproject\)', regex:true, in:['script'], limit:200})
- **B4** [28-03, 28-09, 29-08, 30-03] · searchObjectsProperties({query:'\$[DV]\{|\b(addDays|addMonths)\s*\(|\bdateTo\w*\s*\(|mainProjectInfo\s*\(|:isModified\s*\(', regex:true, in:['properties'], limit:200})
- **B5** [29-03, 31-03, 31-06, 30-07, 29-13] · searchObjectsProperties({query:'noEjecutarScriptJSEngine|useDeprecatedStartDetached|optimizarRejillasClient|optimizarInstruccion|optimizarFormulariosClientFormulas|jsEngine|enableSombrasJSClass|enableEngancheInfoMsg|CONTENT_TYPE', regex:true, in:['properties','script'], limit:200})
- **B6** [28-05] · searchObjectsProperties({query:'zint', regex:true, in:['properties','script','id','name'], limit:200})
- **B7** [28-08, 28-09, 29-06, 29-15, 31-02] · searchObjectsProperties({query:'^(drag\w*|drop( finalizado)?|arrastr\w*|soltar|gana(do)?\s*foco|pierde\s*foco|focus\w*|valuechanged)$|cambio de (valor|seleccionado)$', regex:true, in:['properties'], limit:200}) — señales de conexiones de evento (snippet `Señal`, p. ej. «Drop finalizado», «Ítem: cambio de seleccionado»). Cada alternativa va anclada a su valor entero: sin anclas, `drop` y `foco` devuelven miles de textos (Dropbox, «Gana foco PVP» en parámetros de instrucciones) y la muestra truncada pierde las señales reales. «Cambio de …» se ancla solo por el final, porque la señal lleva prefijo. Las de foco son muy frecuentes: si se trunca, lanza aparte las demás.
- **K1** [28-07] · BANCO: ficheros *.qml → buscar `import\s+QtQuick\.Controls\s+1\.|QtQuick\.Controls\.Styles|import\s+QtQuick\s+1\.`
- **K2** [29-03, 29-12, 29-14, 30-01, 30-02, 30-03, 31-04] · BANCO: ficheros *.js → buscar la regex de B3
- **K3** [29-10, 31-01, 31-05] · BANCO: ficheros *.css/*.qss → buscar `QTableView|VGrid|QHeaderView|VCPVControlCasillero` y selectores de casillero; anotar colores de fondo personalizados
- **P1** [28-03, 28-04, 29-08] · PROPIEDAD: objetos tipo informe → comprobar que son personalizables y revisar *evaluator empty value*, pie de informe "al final de la página" y campos fecha con fórmula (listar con searchObjectsProperties({type:'informe', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P2** [28-08, 29-10, 31-06] · PROPIEDAD: objetos tipo rejilla → comprobar multiselección, estilo = Optimizado con totales en pie, columnas con fuente/color por defecto (listar con searchObjectsProperties({type:'rejilla', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P3** [28-08, 31-01] · PROPIEDAD: objetos tipo casillero → comprobar estilo = Optimizado y uso como origen de drag (listar con searchObjectsProperties({type:'casillero', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P4** [28-09, 29-05, 29-06, 29-07, 29-15, 31-02] · PROPIEDAD: objetos tipo control → comprobar edición fecha en modo alfanumérico, edición numérica sobre campos con signo, vista de datos con *Seleccionable con tab* = No, TreeWidget con menú de contexto personalizado, ComboView (y su vista de datos con carga "Al mostrar la primera vez"/"Siempre que se muestra") (listar con searchObjectsProperties({type:'control', query:'.*', regex:true}) y abrir como mucho 3–4). Los ComboView no son controles sino objetos: listarlos aparte con searchObjectsProperties({type:'comboview', query:'.*', regex:true}).
- **P5** [29-09] · PROPIEDAD: objetos tipo gráfico → comprobar tipo = barras (listar con searchObjectsProperties({type:'gráfico', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P6** [30-04] · PROPIEDAD: objetos tipo formulario → comprobar estilo = "Siempre cuadro de diálogo" en aplicaciones iOS (listar con searchObjectsProperties({type:'formulario', query:'.*', regex:true}) y abrir como mucho 3–4)
- **P7** [29-02] · PROPIEDAD: objetos tipo librería externa → listar todos (searchObjectsProperties({type:'librería externa', query:'.*', regex:true})); su mera existencia es el hallazgo
- **ENTORNO** [28-01, 28-02, 28-06, 29-01, 29-02, 29-11, 29-14, 30-04, 30-05, 30-06, 30-07, 31-03, 31-05] · no detectable en código → checklist de infraestructura.

## 2. Entradas (parte 1 de 3)
### 28-01 · Verificación de certificados requiere vServer 28
MEDIA · Requisito/entorno · 28.0 · Plan: ENTORNO
- **Cambio**: La verificación de certificados del servidor (VATPS) exige vServer ≥ 28.
- **Detectar**: Versión de vServer y uso de vatps:// en las conexiones.
- **Acción**: vServer ≥ 28 antes de activar la verificación; instalar certificado TLS propio (el de serie es de pruebas).
- **Fuente**: notas 28 · 29/velneo-vserver/funcionalidades/protocolo-vatps

### 28-02 · Autoactualización rota en instaladores personalizados y vUpdater sin DLL TLS
MEDIA · Requisito/entorno · 28.0/28.1 (y 29.0–29.2) · Plan: ENTORNO
- **Cambio**: Los instaladores personalizados de la 28 no se autoactualizan. Los componentes 28.1 y 29.0–29.2 tampoco, por fallo TLS: vUpdater necesita libcrypto-1_1(-x64).dll y libssl-1_1(-x64).dll en su carpeta.
- **Detectar**: Versión de vClient en los puestos y si se usa instalador personalizado.
- **Acción**: Reinstalar con instalador nuevo, o proceso que copie las DLL desde `currentDir()` a la carpeta Velneo-vUpdater antes de conectar a un vServer más nuevo.
- **Fuente**: notas 28 · notas 30

### 28-03 · Informes personalizables: campos vacíos imprimen "NULL" en modo plantilla
ALTA · Cambio de comportamiento · 28.1 · Plan: B4, P1
- **Cambio**: En un campo de texto en modo plantilla con campos de Velneo, un campo vacío imprime "NULL". La 28.1 añade la propiedad *evaluator empty value* (Configuración de informe y página / General), con valor por defecto NULL.
- **Detectar**: Informe personalizable con texto en modo plantilla que contiene `$D{...}`/`$V{...}`; confirmar el valor de *evaluator empty value*. Coincidencias de B4 fuera de informes no cuentan.
- **Acción**: Dejar *evaluator empty value* vacío en cada informe afectado y revisar la vista previa con registros con campos vacíos.
- **Fuente**: notas 28

### 28-04 · Pie de informe "al final de la página"
BAJA · Corrección que altera resultados · 28.0 · Plan: P1
- **Cambio**: Si el pie no cabe en la última página y pasa a la siguiente, ahora se imprime al final de esa página, no al principio.
- **Detectar**: Informes personalizables con pie configurado para imprimirse al final de la página.
- **Acción**: Revisar la paginación y ajustar el diseño si dependía de la posición anterior.

### 28-05 · Códigos de barras en informes sin Zint
BAJA · Eliminado/obsoleto · 28.0 · Plan: B6
- **Cambio**: Los informes personalizables imprimen códigos de barras en todos los SO sin Zint ni otra herramienta externa; ya no hace falta distribuirlo.
- **Detectar**: `zint`/`zint.exe` en ficheros adjuntos, procesos de instalación o scripts de despliegue.
- **Acción**: Quitar Zint del despliegue y verificar visualmente los códigos impresos.

### 28-06 · Guardar ya no crea versión en vVersion
BAJA · Cambio de comportamiento · 28.0 · Plan: ENTORNO
- **Cambio**: Guardar un proyecto ya no lo guarda en vVersion; hay que usar "Guardar versión de la solución" (pide comentario; sin comentario no se guarda versión). Desaparece "Guardar y proteger proyecto" en vDevelop y vTranslator, y su atajo May+Ctrl+S pasa a "Guardar todos los proyectos".
- **Detectar**: Flujo de trabajo del equipo.
- **Acción**: Usar "Guardar versión de la solución" en los hitos. Con repositorios de tipo Velneo, la subida guarda en vVersion.

### 28-07 · Qt Quick Controls 1 / QtQuick 1 obsoletos
MEDIA · Eliminado/obsoleto · 28.0 (aviso reiterado en 29.0) · Plan: K1
- **Cambio**: Se declaran obsoletos Qt Quick Controls 1 y QtQuick 1 (migración a Controls 2); dejarán de estar soportados.
- **Detectar**: En .qml del banco (scripts QML, listas QML, controles QML), imports de K1.
- **Acción**: Migrar a QtQuick 2 / Controls 2 y probar en la versión de destino.
- **Fuente**: notas 28 · 29/velneo-vdevelop/scripts/lenguajes/qml

### 28-08 · Drag & drop con multiselección en rejillas y drag en casilleros
MEDIA · Cambio de comportamiento · 28.0 · Plan: B7, P2, P3
- **Cambio**: En rejillas, la selección con Ctrl/Mayúsculas se mantiene al hacer clic sobre uno de los seleccionados y se arrastran todos (como en 7.14; desde 7.15 el clic deseleccionaba el resto y había que mantener Mayúsculas). En la 28 no funciona el drag desde casilleros (el drop sí).
- **Detectar**: Rejillas con multiselección y conexiones de evento drag/drop; casilleros como origen de arrastre.
- **Acción**: Volver a probar arrastrar y soltar; no usar casilleros como origen de drag sin probarlo en destino. Sin confirmar: si el drag desde casilleros se resolvió después.
- **Fuente**: notas 28

### 28-09 · Edición de fecha alfanumérica: se detecta el cambio de valor
MEDIA · Corrección que altera resultados · 28.0 · Plan: B4, B7, P4
- **Cambio**: Al modificar una ficha existente (no en altas), un manejador de pérdida de foco del control fecha en modo alfanumérico obtenía "No" en `¿Ha cambiado el campo?` y `#CAMPO:isModified()` en el primer cambio; ahora devuelve "Sí" y se dispara el cambio de valor, así que se ejecutan ramas y manejadores que antes no.
- **Detectar**: Controles de fecha en modo alfanumérico con conexión de evento de pérdida de foco o cambio de valor que consulta `¿Ha cambiado el campo?` o `:isModified()`.
- **Acción**: Asegurar que esos manejadores son idempotentes (sin cálculos ni grabaciones duplicadas) y quitar rodeos que usaban `¿Ha cambiado la ficha?` o un segundo paso de foco.

### 29-01 · Nuevos SO mínimos
ALTA · Requisito/entorno · 29.0 · Plan: ENTORNO
- **Cambio**: vServer en Windows Server 2016 (antes 2012); clientes Windows 8.1 (antes 8), macOS 10.13 (antes 10.12), iOS 12 (antes 11). Se mantienen SSE 4.2 + AVX2, OpenSSL 1.1 en Linux, kernel 5.0 y GLIBC 2.27.
- **Detectar**: Inventario de servidores y puestos.
- **Acción**: Actualizar los SO por debajo del mínimo antes de migrar.
- **Fuente**: 29/velneo/requerimientos-de-velneo

### 29-02 · Librerías externas Windows: ASLR (/DYNAMICBASE) obligatorio
ALTA · Requisito/entorno · 29.0 · Plan: P7, ENTORNO
- **Cambio**: Las DLL deben compilarse con /DYNAMICBASE (RandomizedBaseAddress=Yes) y /FIXED:NO; si no, no cargan. El build 29.0.4 ya lo aplicaba.
- **Detectar**: Objetos librería externa; comprobar cada DLL con `dumpbin /headers` (debe aparecer "Dynamic base").
- **Acción**: Recompilar las DLL propias con esas opciones y pedir versiones compatibles a los proveedores. Sin confirmar: en qué versión estable pasó a ser obligatorio.
- **Fuente**: notas 29 · 29/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/libreria-externa

### 29-03 · Ejecutar script usa el motor JavaScript de QML (QJSEngine)
ALTA · Cambio de comportamiento · 29.0 (clave de vuelta atrás en 30.0) · Plan: B1, B3, B5, K2
- **Cambio**: El comando usa el motor de QML (ES6/7): según la documentación no hay `XMLHttpRequest` ni `VClipboard`, y `VByteArray` no se crea con `new` (sí se recibe como retorno; para intercambiar con un `ArrayBuffer` de JS tiene `setArrayBuffer()`/`arrayBuffer()`); con `new` solo `VRegister`, `VFile` y `VObjectInfo`. Los `#include` con la macro `(currentproject)` no funcionan con este motor (con el nombre del fichero sí). En la 29 la clave beta `jsEngine=11B804B93A06DFED1838D5B21F309414B881EEDF` fuerza el nuevo motor también en procesos JavaScript. Desde la 30, la clave beta `noEjecutarScriptJSEngine=8955FD8E64ADCD14444BFE793E1AEB0F0D04F009` (rama Velneo/beta del registro) devuelve Ejecutar script (filescript) al motor anterior en la máquina que lo ejecuta (cliente o servidor).
- **Detectar**: Instrucciones de B1 y, en los .js que ejecutan, `new XMLHttpRequest`, `new VByteArray`, `VClipboard`, includes con `(currentproject)` o `new V\w+` distinto de las clases admitidas. Las coincidencias de B3 en procesos JavaScript (no lanzados por Ejecutar script) no aplican, salvo que se active `jsEngine`.
- **Acción**: Mover el código incompatible a procesos JavaScript, cambiar los includes a nombre de fichero o usar la clave temporalmente; probar todos los scripts. Sin confirmar: en 29.0 se adaptaron `XMLHttpRequest` y `VClipboard` al nuevo motor aunque la documentación los sigue dando como no disponibles; comprobarlo en destino antes de mover código.

### 29-04 · Pedir dato de tipo fecha en edición alfanumérica
MEDIA · Cambio de comportamiento · 29.0 · Plan: B2
- **Cambio**: Con tipo fecha, el control pasa a edición alfanumérica: se escribe como cadena en cualquiera de los formatos de edición de fecha admitidos, se valida y convierte al perder el foco y tiene botón de calendario. Antes, la edición por secciones corregía el día al máximo del mes en curso (p. ej. 31 → 30) al teclear.
- **Detectar**: Instrucciones `pedirdato` cuyo tipo de dato es fecha (descartar las de otros tipos).
- **Acción**: Revisar UX y formatos de fecha admitidos; avisar a usuarios finales.

## 3. Entradas (parte 2 de 3)
### 29-05 · Edición numérica vaciada: 0 / rango mínimo / vacío
MEDIA · Corrección que altera resultados · 29.0 → 29.1 → 29.2 · Plan: P4
- **Cambio**: Antes de la 29.0, al vaciar el control se veía vacío pero el manejador de pérdida de foco recibía el último valor válido. 29.0: vaciar fuerza 0; en campos con signo asignaba el rango mínimo del campo, corregido a 0 en 29.1; 29.2: seleccionar todo y pulsar Supr deja el control vacío (en 29.0–29.1 dejaba 0).
- **Detectar**: Controles de edición numérica, sobre todo con signo, cuyos manejadores o validaciones dependen del valor tras borrar.
- **Acción**: Probar en destino qué valor queda al vaciar (borrando dígito a dígito y con Supr sobre la selección), revisar validaciones (0 frente a vacío) y fijar el valor por código si hace falta. Sin confirmar: el comportamiento final difiere según cómo se vacíe; verificar en la 38.
- **Fuente**: notas 29

### 29-06 · Ganancia de foco en vista de datos no seleccionable con Tab
MEDIA · Corrección que altera resultados · 29.0 · Plan: B7, P4
- **Cambio**: Al ganar el foco con el ratón se disparan los manejadores de ganancia de foco aunque *Seleccionable con tab* = No.
- **Detectar**: Vistas de datos con esa propiedad desactivada y conexión de evento de ganancia de foco.
- **Acción**: Evitar ejecuciones dobles o refrescos no deseados en esos manejadores.

### 29-07 · TreeWidget con menú personalizado sin opciones de ficha
BAJA · Cambio de comportamiento · 29.0 · Plan: P4
- **Cambio**: Con menú de contexto personalizado ya no se añaden las opciones de ficha por defecto (alta, modificación, baja); si se usaban, incluirlas explícitamente. Con menú "Ninguno" ya no aparece menú contextual, y con menú por defecto en un TreeWidget sin tabla asociada las opciones de ficha ya no rompen vClient.
- **Detectar/Acción**: TreeWidget con menú de contexto asignado → revisar el menú.

### 29-08 · Campos fecha alimentados por fórmula en informes personalizables
MEDIA · Corrección que altera resultados · 29.0 · Plan: B4, P1
- **Cambio**: Las fórmulas se tratan ya con el tipo que devuelven (antes, siempre como texto). Los campos con *Tipo de datos* = fecha alimentados por una fórmula que devuelve fecha antes no imprimían nada; ahora sí, igual que un campo fecha.
- **Detectar**: Solo cuenta si la coincidencia (`addDays(`, `addMonths(`, `dateTo…`) está en un campo de un informe personalizable, sobre todo de tipo fecha.
- **Acción**: Revisar que no salgan fechas no deseadas, y la anchura y el formato de esos campos.

### 29-09 · Gráficos de barras sin notación exponencial
BAJA · Cambio de comportamiento · 29.0 · Plan: P5
- **Cambio**: Etiquetas de 6+ cifras ya no en exponencial (hasta 15 cifras significativas); revisar el espacio de etiquetas en gráficos de barras con valores grandes.

### 29-10 · CSS aplicable al color del cuerpo de rejillas
MEDIA · Cambio de comportamiento · 29.0 (ampliado en 31.0) · Plan: B2, K3, P2
- **Cambio**: El CSS colorea el texto del cuerpo de las rejillas solo cuando la columna usa fuente del sistema, estilo normal y color de texto por defecto (sin modificar). Una CSS global existente puede cambiar el aspecto sin tocar nada. Si la columna tiene un color personalizado, manda ese color y la CSS no se aplica.
- **Detectar**: Instrucciones `interfazsetstylesheet*` o CSS de proyecto con selectores de rejilla (`QTableView`, `VGrid`…) y columnas con color/fuente por defecto.
- **Acción**: Revisar visualmente las rejillas; en la 31, la opción del menú Proyectos de vDevelop "Aplicar color de texto por defecto a rejillas" pone el color por defecto en cabecera y detalle de todas las columnas de todas las rejillas (estándar y avanzadas) del proyecto en edición, si se quiere que mande el CSS.

### 29-11 · ODBC ya no devuelve huecos de registros borrados
MEDIA · Corrección que altera resultados · 29.0 · Plan: ENTORNO
- **Cambio**: Las consultas por Velneo ODBC Driver ya no devuelven filas vacías de registros eliminados.
- **Detectar**: Aplicaciones externas que consultan por ODBC (conteos, filtros de filas vacías).
- **Acción**: Quitar esos filtros y revalidar conteos.

### 29-12 · VImage aplica siempre el formato indicado
BAJA · Corrección que altera resultados · 29.0 · Plan: B3, K2
- **Cambio**: El formato en `save()`, `load()`, `loadFromData()`, `saveToData()` se aplica siempre (antes podía ignorarse). Comprobar que el formato pasado es el deseado (tamaño y tipo del binario); descartar llamadas sobre objetos que no son `VImage`.

### 29-13 · vModApache en modo server devuelve CONTENT_TYPE
BAJA · Corrección que altera resultados · 29.0 · Plan: B5
- **Cambio**: En procesos ejecutados vía vModApache con `VelneoMode SERVER`, antes nunca se devolvía la cabecera Content-Type; ahora se devuelve el valor de la variable local `CONTENT_TYPE` y, si no existe, `text/html` como en el modo normal. Verificar que el Content-Type devuelto es el que esperan los clientes.

### 29-14 · Verificación automática del certificado en VATPS
ALTA · Seguridad · 29.2 · Plan: ENTORNO, B3, K2
- **Cambio**: vClient, vDevelop, vAdmin y vDataClient verifican por defecto el certificado (dominio, caducidad) antes de enviar usuario y contraseña; si falla, avisan y permiten añadir una excepción (huella; si cambia el certificado, vuelve a preguntar). Se elimina la función JavaScript `addSslException(servidor)` de la aplicación.
- **Detectar**: Certificado de vServer (no el de pruebas, dominio coincidente). En código, uso de `VSSLInfo` y llamadas a `addSslException(`.
- **Acción**: Instalar un certificado válido para el dominio antes de desplegar clientes 29.2+; quitar las llamadas a `addSslException`.
- **Fuente**: notas 29

### 29-15 · ComboView ya no selecciona automáticamente el primer ítem
ALTA · Cambio de comportamiento · 29.2 (también en 30.0) · Plan: B7, P4
- **Cambio**: Al cargar, el ComboView no selecciona el primer ítem (como en la 28; en 29.0–29.1 sí lo hacía y además ignoraba el manejador que forzaba otra selección). Desde 29.2 un evento puede volver a forzar la selección de un ítem.
- **Detectar**: ComboView cuya lógica asume ficha seleccionada al abrir (manejadores "Ítem: cambio de seleccionado", lectura del registro actual del combo).
- **Acción**: Seleccionar el ítem inicial en un manejador de post-inicialización o tratar el caso sin selección.

### 30-01 · VResponse.setStatus() ahora cambia el estado HTTP
MEDIA · Corrección que altera resultados · 30.0 · Plan: B3, K2
- **Cambio**: Antes se devolvía siempre 200 y, al usar `setStatus()`, Apache sustituía el cuerpo de `setBody()` por su propia página de error; ahora se devuelve el código indicado con el cuerpo establecido.
- **Detectar**: `.setStatus(` sobre `VResponse` en procesos web (vModApache); descartar otros objetos.
- **Acción**: Revisar los códigos asignados; clientes que esperaban siempre 200 pueden fallar.

### 30-02 · prompt() devuelve null si no se responde
MEDIA · Cambio de comportamiento · 30.0 · Plan: B3, K2
- **Cambio**: En procesos JavaScript, si el usuario cancela `prompt()` retorna `null`.
- **Detectar**: Resultado comparado con `""` o usado sin comprobar null.
- **Acción**: Añadir `=== null` / `== null` antes de usarlo.

### 30-03 · mainProjectInfo() en JS de 3er plano
MEDIA · Corrección que altera resultados · 30.0 · Plan: B3, B4, K2
- **Cambio**: `theApp.mainProjectInfo()` en fórmulas JavaScript en 3er plano (p. ej. en un proceso declarado en el proyecto de datos) devolvía el proyecto en curso (el de datos); ahora el más alto de la herencia instanciada, como en 1er plano.
- **Detectar**: Uso en fórmulas JS o scripts ejecutados en servidor; en 1er plano no aplica.
- **Acción**: Revisar si se usaba el resultado antiguo (alias, ids de tabla) y ajustarlo.

### 30-04 · iOS 15: cuadros de diálogo abiertos como vista
MEDIA · Cambio de comportamiento · 30.0 / 30.1 · Plan: P6, ENTORNO
- **Cambio**: Parche temporal por bloqueos de la interfaz en iOS 15 al abrir diálogos: en dispositivos con iOS ≥ 15, los formularios "Siempre cuadro de diálogo" o abiertos desde rejilla se abren en vista (desde acciones, disparar objeto, pedir formulario, modificar ficha con formulario, subformularios).
- **Detectar**: Solo si se despliega en iOS; formularios abiertos como diálogo.
- **Acción**: Probar en iOS los flujos modales (retorno de valores, aceptar/cancelar) en la versión de destino. Sin confirmar: si el parche se retiró en versiones posteriores (el fallo de base se corrigió en Qt 5.15.11 y Qt 6).

## 4. Entradas (parte 3 de 3)
### 30-05 · Android: target API 30
BAJA · Requisito/entorno · 30.0 · Plan: ENTORNO
- **Cambio**: Google Play exige target API ≥ 30 (desde nov. 2021); el vClient Android sube a ese nivel. Regenerar APK/AAB con la versión de destino antes de publicar.

### 30-06 · Recarga automática de certificados VATPS
BAJA · Cambio de comportamiento · 30.0 · Plan: ENTORNO
- **Cambio**: vServer comprueba el certificado cada 24 h aproximadamente y, si está próximo a caducar, recarga el fichero de certificado configurado sin reiniciarse. Basta con sustituir el fichero en disco; quitar reinicios programados que solo servían para renovarlos.

### 30-07 · Info de enganche en mensajes de vAdmin bajo clave beta
BAJA · Cambio de comportamiento · 30.0 / 30.1 · Plan: B5, ENTORNO
- **Cambio**: La 30.0 añadió enganche, usuario e instancia a los mensajes de vAdmin; la 30.1 lo desactiva por defecto (clave `enableEngancheInfoMsg=04B09A64F1E75075C36A9932CF032082DF495D4C`). Revisar herramientas que parsean ese log y activar la clave si se necesita.

### 31-01 · CSS aplicada a casilleros con estilo Optimizado
ALTA · Cambio de comportamiento · 31.0 · Plan: B2, K3, P3
- **Cambio**: Con estilo Optimizado, el formulario de cada celda del casillero hereda la CSS general de la aplicación (escritorio y web) y admite CSS específica; para que un selector afecte solo a casilleros se antepone `VCPVControlCasillero` (p. ej. `VCPVControlCasillero QTableView { … }`). El aspecto de las casillas puede cambiar sin tocar nada.
- **Detectar**: Casilleros con estilo Optimizado en aplicaciones con CSS global (`interfazsetstylesheet*` o CSS de proyecto). Sin estilo Optimizado no aplica.
- **Acción**: Revisar visualmente todos los casilleros (también la proporción de las imágenes, sobre todo en Windows con dos monitores de distinta densidad) y ajustar CSS o estilo.

### 31-02 · "Ítem: cambio de seleccionado" del ComboView ya no se dispara al abrir
MEDIA · Corrección que altera resultados · 31.0 · Plan: B7, P4
- **Cambio**: Dentro de una vista de datos con carga "Al mostrar la primera vez" o "Siempre que se muestra", en la 29–30 la señal se disparaba al abrir el formulario sin selección del usuario; desde la 31 vuelve a dispararse solo al interactuar con el combo, como antes de la 29. Con carga "Al inicializar" no cambia.
- **Detectar**: ComboView con esa conexión de evento en vistas de datos con esos modos de carga, cuyo manejador inicializa algo.
- **Acción**: Mover la inicialización a post-inicialización o al evento de mostrar.

### 31-03 · Lanzar aplicación: nuevo mecanismo de arranque
MEDIA · Cambio de comportamiento · 31.0 · Plan: B2, B5
- **Cambio**: Cambia cómo se lanzan aplicaciones externas en cada SO (sustituye a startDetached), en modo esperar y no esperar. La clave beta `useDeprecatedStartDetached=A7FFC5959AC14512B91874D9055196028F6B8012` restaura el anterior.
- **Detectar**: Instrucciones `lanzaraplicacion`, sobre todo con rutas o parámetros con espacios o comillas.
- **Acción**: Probar cada llamada en todos los SO de destino; revisar el entrecomillado o usar la clave temporalmente.

### 31-04 · XMLHttpRequest: modo de verificación del certificado (error 99)
BAJA · Seguridad · 31.0 · Plan: B3, K2
- **Cambio**: Nueva `setPeerVerifyMode(mode)` en `XMLHttpRequest` para controlar la verificación del certificado remoto (solución al error 99 en el handshake SSL con ciertos servicios web). En scripts con `new XMLHttpRequest` contra HTTPS que fallen por SSL, configurarla y comprobar el certificado con `VSSLInfo`; no desactivar la verificación en producción.

### 31-05 · Iconos de plataforma en gris #808080
BAJA · Cambio de comportamiento · 31.0 · Plan: K3, ENTORNO
- **Cambio**: Los iconos grises y negros de la plataforma (incluido el de la columna de multiselección de rejillas) pasan a gris #808080, válido para modo claro y oscuro. El icono de multiselección ya se puede sustituir por CSS (`QHeaderView::section:vertical:checked { image: url(...); }`) sin que se pinte encima el de defecto. Revisar contraste sobre fondos de CSS corporativas y usar iconos propios si hace falta.

### 31-06 · Optimizaciones beta: rejillas optimizadas exigen totales en 3er plano
MEDIA · Cambio de comportamiento · 31.0 · Plan: B2, B5, P2
- **Cambio**: Con la clave beta `optimizarRejillasClient`, las rejillas de estilo Optimizado deben calcular los totales del pie en 3er plano. Las claves `optimizarInstruccion`, `optimizarFormulariosClientFormulas`, `jsEngine` y `enableSombrasJSClass` cambian el motor de ejecución.
- **Detectar**: Instrucciones `settingssetstring` que escriben esas claves en la rama "beta" (descartar otras ramas) y rejillas Optimizado con totales de pie en 1er plano.
- **Acción**: Si las claves están en los equipos, pasar los totales a 3er plano y volver a probar los procesos.
- **Fuente**: notas 31 · 31/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla/propiedades-de-columna#tipo-contenido-pie
