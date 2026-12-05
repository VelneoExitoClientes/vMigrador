---
name: migracion-velneo-v35-36
description: Catálogo de cambios de comportamiento, correcciones, obsolescencias y requisitos de Velneo 35.0–36.x con su plan de búsquedas. Uso interno de la skill migracion-velneo; no usar por sí sola.
when-to-use: Solo cuando la skill migracion-velneo indique cargar el bloque 35.0–36.x.
---

# Catálogo 35.0–36.x

Aplica solo las entradas cuya versión sea posterior a la de origen. Fuentes: notas de versión 35/36 ("notas NN"), doc.velneo.com y resolución pública de Jira VELNEO.

## 1. Plan de búsquedas

- **B1** [35.0-01, 35.0-02, 35.0-03, 36.0-02] · searchObjectsProperties({query:'["\x27]use strict["\x27]|\bprint\s*\(|for\s*\(\s*[A-Za-z_$][\w$]*\s*=', regex:true, in:['script'], limit:200})
- **B2** [35.0-01, 36.0-02, 35.3-01, 36.0-09, 35.1-01] · searchObjectsProperties({query:'scriptEngine|VelneoBetaKey|http2(Not)?Supported|enableVirtualKeyboardWorkaround', regex:true, in:['properties','script'], limit:200})
- **B3** [35.0-01, 35.0-06, 36.0-03] · searchObjectsProperties({query:'^(jscrearinterprete|jssetproperty|jsevaluarinterprete|jsevaluarinterprete_filescript|ejecutarfilescript|ejecutarscript)$', regex:true, in:['properties'], limit:200})
- **B4** [35.0-07, 35.0-08] · searchObjectsProperties({query:'vRemoteFunction|vCloudAPI|cloudapi', regex:true, in:['properties','script'], limit:200})
- **B5** [35.0-10] · searchObjectsProperties({query:'^ON_INIT_SERVER$', regex:true, in:['id'], limit:200}) → ¿encola `ejecutarproceso` en 4º plano?
- **B6** [35.2-02, 35.2-04, 35.3-02] · searchObjectsProperties({query:'getPaths\s*\(\s*VApp\.DownloadPath|(field|var|oldField)To(Date|Time)\s*\(|new\s+Date\s*\(\s*["\x27]\d{4}-|beginTrans|commitTrans', regex:true, in:['script'], limit:200})
- **B7** [35.3-01, 36.0-06, 36.0-09] · searchObjectsProperties({query:'XMLHttpRequest|getAllResponseHeaders\s*\(|getResponseHeader\s*\(|importPkcs12|importFromFilePkcs12|VSSLCertificate', regex:true, in:['script'], limit:200})
- **B8** [36.0-10, 36.0-13, 36.0-14, 36.0-15] · searchObjectsProperties({query:'setCodec\s*\(|fileDialogGet(Save|Open)FileNames?\s*\(|lastResort(Family|Font)|getOs(String)?\s*\(|Windows 10|\.append\s*\([^,]+,\s*new\s+VFile', regex:true, in:['script'], limit:200})
- **B9** [36.0-10] · searchObjectsProperties({query:'Windows-12\d\d|ISO[ -]?8859-([2-9]|1[0-6])\b|KOI8|Shift[-_ ]?JIS|ISO[ -]?2022|JIS X|TIS-?620|TSCII|ROMAN8|Iscii|MuleLao|WINSAMI', regex:true, in:['properties','script'], limit:200})
- **B10** [36.0-10, 36.2-01, 36.6-01] · searchObjectsProperties({query:'^(ficheroabrir|sdvrecorrerdirectorio|informeexternoimprimir|configurarimpresoralogica|ejecutardocumento|reproducirsonido)$', regex:true, in:['properties'], limit:200})
- **B11** [35.1-02] · searchObjectsProperties({query:'selectionChanged', regex:true, in:['properties','script'], limit:200})
- **B12** [36.0-19] · searchObjectsProperties({query:'listSize\s*\(|\.data\s*\(\s*[\w$]+\s*,\s*[\w$]+\s*\)', regex:true, in:['script'], limit:200})
- **K1** [35.0-04, 35.0-05, 35.1-02, 36.0-04, 36.0-05] · BANCO: ficheros *.qml → buscar `import\s+QtQuick\s+1\.|import\s+QtQuick\.Controls\s+1\.|QtQuick\.Controls\.Styles|QtQuick\.Extras|import\s+QtGraphicalEffects|MultiEffect|import\s+QtMultimedia|ButtonStyle|TextFieldStyle|\.pressed\s*=|removeItem\(|StackView\.Transition|\+material/|ApplicationWindow\.overlay|QtQuick\.Controls\.(Material|Universal)|\bCamera\b|selectionChanged`
- **K2** [35.0-02, 35.0-03, 35.2-02, 35.2-04, 35.3-01, 35.3-02, 36.0-06, 36.0-09, 36.0-10, 36.0-13, 36.0-14, 36.0-15, 36.0-19] · BANCO: ficheros *.js y *.qml → buscar los patrones de B1, B6, B7, B8 y B12
- **K3** [36.0-12] · BANCO: ficheros *.css/*.qss → buscar `QMessageBox|QDialog`
- **P1** [35.0-07, 36.0-08] · PROPIEDAD: objetos tipo librería externa → comprobar fichero = `vRemoteFunctionV7.dll` y uso desde macOS ARM
- **P2** [35.0-11, 36.3-02] · PROPIEDAD: objetos tipo rejilla → comprobar columnas con ancho < 15; Editable = sí con columnas de objeto texto
- **P3** [35.2-03] · PROPIEDAD: objetos tipo reemplazo → comprobar que existen en proyectos con varios niveles de herencia
- **P4** [35.1-01, 35.3-03, 36.0-11, 36.0-16] · PROPIEDAD: objetos tipo control → comprobar edición de puntero/maestro con vista de datos de lista; edición fecha/hora en modo texto; formularios Android con un único control de edición; tipo = Visor HTML
- **P5** [36.1-01] · PROPIEDAD: objetos tipo lupa → comprobar que existen
- **P6** [36.3-01] · PROPIEDAD: objetos tipo campo → comprobar campos objeto con estilo = Privado servidos por URL
- Líneas P: listar con searchObjectsProperties({type:'<tipo>', query:'.*', regex:true}) y abrir 3–4 como mucho.
- **ENTORNO** [35.0-09, 35.0-12, 35.0-13, 35.1-03, 35.2-01, 36.0-01, 36.0-06, 36.0-07, 36.0-17, 36.0-18, 36.6-01, 36.6-02] · no detectable en código → checklist de infraestructura.

## 2. Entradas (parte 1 de 3)
### 35.0-01 · Nuevo motor JavaScript (QJSEngine, ES7) por defecto
ALTA · Cambio de comportamiento · 35.0 · Plan: B1, B2, B3, K2
- **Cambio**: todo JS (cliente, vServer, vModApache) usa el motor de QML, antes solo de `Ejecutar script`. En 35 se volvía atrás con la clave beta `scriptEngine`; en 36 no (36.0-02).
- **Detectar**: todo proceso/fórmula JS o `.js`; `ejecutarfilescript`/`ejecutarscript`; clave `scriptEngine`.
- **Acción**: "Verificar sintaxis" en todos los `.js`; probar cada proceso JS en 1º/3º/4º plano.
- **Fuente**: VELNEO-8330, -17502, -17197 · notas 35

### 35.0-02 · "use strict" aplicado: variables sin declarar dan ReferenceError
ALTA · Cambio de comportamiento · 35.0 · Plan: B1, K2
- **Cambio**: el motor antiguo ignoraba `"use strict"` y toleraba variables sin declarar; el nuevo da error (caso vERP: `for (i=0; …)`).
- **Detectar**: `"use strict"` (también con comillas simples), `for (x =` sin `var/let/const`, asignaciones sin declarar (descarta las declaradas).
- **Acción**: declarar todas las variables; revisar globales implícitas.
- **Fuente**: notas 35

### 35.0-03 · Fin de la depuración de procesos JS y de print()
MEDIA · Eliminado/obsoleto · 35.0 · Plan: B1, K2
- **Cambio**: deja de funcionar la depuración paso a paso de procesos JS y `print()`.
- **Detectar**: `print(` global.
- **Acción**: trazas propias (mensajes, fichero/log).
- **Fuente**: notas 35

### 35.0-04 · Android/iOS en Qt 6: QML Qt Quick 2 obligatorio
ALTA · Cambio de comportamiento · 35.0 · Plan: K1
- **Cambio**: en móvil el motor JS nuevo es único, QML solo Qt Quick 2/Controls 2, `QtGraphicalEffects` obsoleto. Vía de escape: vClient 34.
- **Detectar**: patrones de K1 en apps móviles.
- **Acción**: migrar QML (36.0-04/05) y probar en dispositivo antes de subir vServer.
- **Fuente**: notas 35

### 35.0-05 · Fin del soporte de QtQuick 1.x y QtQuick.Controls 1.x
ALTA · Eliminado/obsoleto · 35.0 · Plan: K1
- **Cambio**: en todas las plataformas; migración obligatoria a Qt Quick 2 y Controls 2.
- **Detectar**: `.qml` con `QtQuick 1.`, `QtQuick.Controls 1.`, `.Styles`, `QtQuick.Extras`, `TableView`/`TreeView` de Controls 1, `ButtonStyle`/`TextFieldStyle`.
- **Acción**: reescribir con Controls 2 según la guía de migración de Velneo.
- **Fuente**: notas 35 · doc 36: documentacion-para-migrar-de-qtquick-controls-1.x-a-2.x

### 35.0-06 · Comandos Scripts no funcionan en Android/iOS
ALTA · Eliminado/obsoleto · 35.0 · Plan: B3
- **Cambio**: `Script: crear intérprete`, `evaluar intérprete`, `evaluar intérprete (filescript)` y `set property` no funcionan en móvil (en 36, en ninguna: 36.0-03).
- **Detectar**: comandos `jscrearinterprete|jssetproperty|jsevaluarinterprete(_filescript)` fuera de `rem`.
- **Acción**: sustituir por procesos o fórmulas JS.
- **Fuente**: notas 35

### 35.0-07 · Se deja de distribuir vRemoteFunctionV7.dll
MEDIA · Eliminado/obsoleto · 35.0 · Plan: B4, P1
- **Cambio**: fuera del instalador de vClient Windows; solo vale la de la 34 o anterior.
- **Detectar**: librería externa o cadena `vRemoteFunction`; programas externos: entorno.
- **Acción**: usar peticiones HTTP a procesos web de vModApache.
- **Fuente**: VELNEO-16757 · notas 35

### 35.0-08 · Velneo Cloud API vía funciones remotas (RFC) obsoleto
MEDIA · Eliminado/obsoleto · 35.0 · Plan: B4
- **Cambio**: RFC contra Velneo Cloud API, obsoleto.
- **Detectar**: `vCloudAPI`/`cloudapi` en llamadas RFC.
- **Acción**: migrar al servicio REST.
- **Fuente**: VELNEO-17840 · notas 35

### 35.0-09 · vLanzadera: body.html personalizado necesita %%CUSTOMIZED%%
MEDIA · Cambio de comportamiento · 35.0 · Plan: ENTORNO
- **Cambio**: se añaden el estático `customized.js` y una línea a `body.html`, que no se actualiza si está personalizado.
- **Detectar**: estático `body.html` de vLanzadera personalizado sin `%%CUSTOMIZED%%` (datos, no código).
- **Acción**: añadir `%%CUSTOMIZED%%` tras `%%APP_JS_CALLS%%` dentro de `$( document ).ready(...)`.
- **Fuente**: notas 35

### 35.0-10 · Colas de 4º plano esperan al fin de ON_INIT_SERVER
MEDIA · Corrección que altera resultados · 35.0 · Plan: B5
- **Cambio**: lo encolado en 4º plano desde `ON_INIT_SERVER` podía correr antes de inicializar las BD; ahora espera.
- **Detectar**: `ON_INIT_SERVER` que encola en 4º plano.
- **Acción**: no depender del orden antiguo.
- **Fuente**: VELNEO-17218

### 35.0-11 · Rejillas: columnas estrechas muestran "…"
BAJA · Cambio de comportamiento · 35.0 · Plan: P2
- Columnas de ancho < 15 usadas como "ocultas" pintan "…". Ocultarlas por visibilidad. VELNEO-19996

### 35.0-12 · Rejilla avanzada: config. de usuario otra vez por id de campo
BAJA · Corrección que altera resultados · 35.0 · Plan: ENTORNO
- En 32 se guardaba por nombre; compatible con lo de 32/33. Comprobar que se recuperan; si no, restablecer. VELNEO-16716

### 35.0-13 · Requisitos de la versión 35
MEDIA · Requisito/entorno · 35.0 · Plan: ENTORNO
- **Cambio**: solo 64 bits; CPU con SSE 4.2 y AVX2; OpenSSL 1.1 (`libcrypto-1_1-x64.dll`/`libssl-1_1-x64.dll`); vServer Windows ≥ Server 2016; Linux kernel ≥ 5.0, GLIBC ≥ 2.27; Ubuntu Server sin GUI requiere `libxkbcommon-x11-0`; macOS ARM vía Rosetta.
- **Detectar**: entorno.
- **Acción**: validar hardware y SO (VM: memoria fija).
- **Fuente**: 35/velneo/requerimientos-de-velneo

### 35.1-01 · Android: teclado virtual al ganar foco, no se oculta con Intro
MEDIA · Cambio de comportamiento · 35.1 · Plan: P4, B2
- **Cambio**: con Qt 6 el control de edición con foco abre el teclado y al aceptar no lo oculta.
- **Detectar**: formularios Android con un solo control de edición aceptados con Intro (resuelto si usan `interfazocultartecladovirtual` o la clave).
- **Acción**: `Interfaz: Ocultar teclado virtual` o clave beta `enableVirtualKeyboardWorkaround`=`12904136A037B5417B399964F2D899D7A2737C9C` (1er plano).
- **Fuente**: VELNEO-17893 · notas 35

### 35.1-02 · Regresiones móviles de la 35.0 corregidas en 35.1
BAJA · Requisito/entorno · 35.1 · Plan: B11, K1
- 35.0 fallaba en móvil (cámara nativa, informes personalizables en Android, submenús iOS, `selectionChanged` de Lista QML, doble clic en rejilla, procesos con origen ficha (vDataClient); cámara QML Android hasta 35.2/36.0). No desplegar 35.0 en móvil. VELNEO-17945, -17881, -17839, -17909, -17829, -17857, -18310

### 35.1-03 · iOS: mínimo iOS 14
BAJA · Requisito/entorno · 35.1 · Plan: ENTORNO
- 35.0 pedía iOS > 16; 35.1+ iOS 14 (36: 14–17). VELNEO-17971

### 35.2-01 · vLanzadera debe actualizarse con vServer 35.2
ALTA · Requisito/entorno · 35.2 · Plan: ENTORNO
- **Cambio**: con vServer 35.2+ una vLanzadera anterior no permite el login.
- **Detectar**: entorno.
- **Acción**: actualizarla a la versión del vServer.
- **Fuente**: notas 35

### 35.2-02 · JS: tablas en memoria sin transacción
BAJA · Cambio de comportamiento · 35.2 · Plan: B6, K2
- `VRegister`/`VRegisterList` sobre tablas en memoria ya no exigen `beginTrans`. Opcional simplificar. VELNEO-7729

### 35.2-03 · Reemplazos aplicados en toda herencia
MEDIA · Corrección que altera resultados · 35.2 · Plan: P3
- **Cambio**: con la carga optimizada de herencia algunos reemplazos no se aplicaban; ahora sí (aparecen objetos antes no reemplazados).
- **Detectar**: Reemplazos con varios niveles de herencia. Se ve al abrir cada reemplazo: «Objeto» lleva el id del proyecto del objeto reemplazado; si ese proyecto no es heredado directo del que tiene el reemplazo, hay varios niveles.
- **Acción**: confirmar que siguen siendo deseados.
- **Fuente**: VELNEO-14656

## 3. Entradas (parte 2 de 3)
### 35.2-04 · Android: getPaths(VApp.DownloadPath) devuelve otra senda
MEDIA · Cambio de comportamiento · 35.2 · Plan: B6, K2
- **Cambio**: cambia la senda pública de descargas devuelta en Android.
- **Detectar**: `getPaths(VApp.DownloadPath)` en apps Android.
- **Acción**: probar lectura/escritura en esa senda.
- **Fuente**: VELNEO-18553

### 35.3-01 · HTTP2: CVE-2024-39936 y clave para desactivarlo
MEDIA · Seguridad · 35.3 · Plan: B2, B7, K2
- **Cambio**: clave beta `http2NotSupported`=`C5A39F2332858154F02E045F64F7FFF8985F4F41` para impedir HTTP2 (riesgo MITM). En 36.0 HTTP2 va desactivado (36.0-09).
- **Detectar**: `XMLHttpRequest` o Consumo servicio web a servidores ajenos.
- **Acción**: en 35.x activarla en 1º/3º plano; en 36+ no activar `http2Supported` sin necesidad.
- **Fuente**: VELNEO-18431 · notas 35

### 35.3-02 · JS: conversión de fechas/horas como el motor antiguo
MEDIA · Corrección que altera resultados · 35.3 · Plan: B6, K2
- **Cambio**: en 35.0–35.2 `fieldTo*`, `varTo*`, `oldFieldTo*` (Date/Time) y `Date` asignado a campos confundían fecha y hora; 35.3 vuelve al motor anterior. `Date` no admite ISO.
- **Detectar**: `(field|var|oldField)To(Date|Time)(`, `new Date("AAAA-`.
- **Acción**: quitar parches para 35.0–35.2, probar fechas/horas, no parsear ISO con `Date`.
- **Fuente**: VELNEO-19169, -19256

### 35.3-03 · Fecha en modo texto: la rueda ya no cambia la fecha
BAJA · Cambio de comportamiento · 35.3 · Plan: P4
- Controles Edición fecha/hora en modo texto. Avisar a usuarios. VELNEO-19175

### 36.0-01 · Qt 6.5.5 LTS: texto y escalado HiDPI
MEDIA · Cambio de comportamiento · 36.0 · Plan: ENTORNO
- **Cambio**: nuevo renderizado de texto (fuente, espaciado) y escalado HiDPI fraccional real (125 %, 150 %…) donde antes era 100 %.
- **Detectar**: entorno.
- **Acción**: revisar formularios e informes con escalado ≠ 100 % (tamaños fijos, etiquetas al píxel).
- **Fuente**: notas 36

### 36.0-02 · Motor JavaScript antiguo eliminado
ALTA · Eliminado/obsoleto · 36.0 · Plan: B1, B2
- **Cambio**: la clave `scriptEngine` (y `VelneoBetaKey scriptEngine=…` en httpd.conf) deja de tener efecto.
- **Detectar**: procesos que escriben `scriptEngine`; httpd.conf es entorno.
- **Acción**: corregir scripts que solo iban con el motor viejo (35.0-01/02/03); retirar la clave.
- **Fuente**: notas 36

### 36.0-03 · Comandos Scripts no funcionan en ninguna plataforma
ALTA · Eliminado/obsoleto · 36.0 · Plan: B3
- **Cambio**: los 4 comandos `Script:` dejan de funcionar; el Inspector de errores los marca.
- **Detectar**: `jscrearinterprete|jssetproperty|jsevaluarinterprete(_filescript)` fuera de `rem`.
- **Acción**: reescribir como procesos/fórmulas JS (números double: ojo a decimales).
- **Fuente**: VELNEO-20001, -18853

### 36.0-04 · QML en Qt 6: cambios de API de Qt Quick Controls 2
ALTA · Cambio de comportamiento · 36.0 · Plan: K1
- **Cambio**: "Default"→"Basic" (defecto según plataforma; importar estilo lo selecciona); `+Material`; `ComboBox.pressed` solo lectura (`down`); sin `removeItem(var)` (`removeItem(Item)`/`takeItem(int)`); `Dialog`: `accepted/rejected` antes de `closed`; `ToolTip.timeout` desde `opened`; `StackView.Transition` obsoleto; sin `ApplicationWindow.overlay` (`Overlay`); `Tumbler`: implicitWidth/Height en `contentItem`.
- **Detectar**: patrones QML de K1.
- **Acción**: adaptar según la guía; fijar estilo `Basic` con controles personalizados.
- **Fuente**: guía de 35.0-05

### 36.0-05 · QML: módulos no disponibles y render por software
ALTA · Cambio de comportamiento · 36.0 · Plan: K1
- **Cambio**: `QtGraphicalEffects` obsoleto, `MultiEffect` no disponible; `QtMultimedia` solo Android/iOS; en escritorio QML renderiza por software (`QT_QUICK_BACKEND`/`QSG_RHI_BACKEND`).
- **Detectar**: `import QtGraphicalEffects`, `MultiEffect`, `import QtMultimedia` en escritorio, efectos pesados.
- **Acción**: sustituir o quitar efectos y multimedia de escritorio; revisar rendimiento. Sin confirmar: `Qt5Compat.GraphicalEffects` está desplegado pero sin documentar como sustituto.
- **Fuente**: VELNEO-19660, -19957 · notas 36

### 36.0-06 · OpenSSL 3.0 obligatorio: certificados RC2-40-CBC no válidos
ALTA · Requisito/entorno · 36.0 · Plan: B7, K2, ENTORNO
- **Cambio**: Windows trae `libcrypto-3-x64.dll`/`libssl-3-x64.dll`; Linux usa el del sistema. .p12/.pfx RC2-40-CBC no se importan (Legacy cubre parte). Afecta a VATPS, `VSSLCertificate`, certificado cliente (`XMLHttpRequest`, Consumo servicio web), Visor HTML.
- **Detectar**: `importPkcs12|importFromFilePkcs12|VSSLCertificate`; los certificados son entorno.
- **Acción**: reconvertir certificados a AES-256-CBC; en Linux instalar OpenSSL 3.0.x.
- **Fuente**: VELNEO-19133, -19565 · notas 36

### 36.0-07 · Requisitos de la versión 36
ALTA · Requisito/entorno · 36.0 · Plan: ENTORNO
- **Cambio**: Windows 10 (1809+)/11, Direct3D 11; vServer Win Server 2019/2022/2025; Linux kernel 5.15, GLIBC 2.35, OpenSSL 3.0 (Ubuntu 22.04, nuevas dependencias apt de vClient); macOS 11+ ARM universal; Android 8–13 (API 26–33); iOS 14–17.
- **Detectar**: entorno.
- **Acción**: actualizar SO antes de migrar.
- **Fuente**: 36/velneo/requerimientos-de-velneo

### 36.0-08 · Librerías externas no soportadas en macOS ARM
MEDIA · Eliminado/obsoleto · 36.0 · Plan: P1
- **Cambio**: sin soporte en macOS ARM (sí en Intel).
- **Detectar**: Librerías externas usadas desde macOS ARM.
- **Acción**: sustituir por servicios HTTP/JS o mantener equipos Intel.
- **Fuente**: notas 36

### 36.0-09 · HTTP2 desactivado por defecto y cabeceras en minúsculas
MEDIA · Cambio de comportamiento · 36.0 · Plan: B2, B7, K2
- **Cambio**: HTTP/1.1 por defecto; HTTP2 con clave beta `http2Supported`=`ED9E946D4BBBEC7035CFC44B900E6B8EE9F631D5`. Cabeceras de respuesta en minúsculas.
- **Detectar**: `getAllResponseHeaders(`/`getResponseHeader(` comparados con mayúsculas (`"Content-Type"`, `indexOf("Set-Cookie")`).
- **Acción**: comparar nombres en minúsculas (`toLowerCase()`).
- **Fuente**: VELNEO-19992, -20005 · notas 36

### 36.0-10 · Codecs obsoletos en Fichero: Abrir y VTextFile.setCodec
ALTA · Eliminado/obsoleto · 36.0 · Plan: B8, B9, B10, K2
- **Cambio**: solo UTF-8, UTF-16, UTF-32 y Latin1. Obsoletos: Windows-1250…1258, ISO 8859-2…10 y 13…16, KOI8-R/U, Shift-JIS, ISO 2022-JP, JIS X 0201/0208, TIS-620, TSCII, ROMAN8, Iscii-*, MuleLao-1, WINSAMI2.
- **Detectar**: `setCodec("…")` o codec de `ficheroabrir` de la lista (el Inspector de errores lo marca).
- **Acción**: UTF-8/Latin1 o convertir con `stringToBase64`, `base64ToString`, `stringToAscii`, `getAsciiChar`, `checkLatin1Set`…
- **Fuente**: VELNEO-18394 · notas 36

### 36.0-11 · Edición con vista de datos ya no autoselecciona el más próximo
ALTA · Corrección que altera resultados · 36.0 · Plan: P4
- **Cambio**: si lo tecleado no coincide ya no se asigna el más próximo; desde 36.1 Intro no acepta uno inexistente.
- **Detectar**: edición de puntero/maestro con vista de datos de lista (búsqueda incremental).
- **Acción**: revisar validaciones basadas en la autoselección; avisar a usuarios.
- **Fuente**: VELNEO-19537, -20294 · notas 36

### 36.0-12 · iOS: mensajes con la CSS de la app
BAJA · Cambio de comportamiento · 36.0 · Plan: K3
- `Mensaje` y diálogos en iOS dejan la interfaz nativa. Revisar aspecto y CSS. VELNEO-20264

## 4. Entradas (parte 3 de 3)
### 36.0-13 / 36.0-14 · VMainWindow selectedFilter; VFont lastResort*
BAJA · Eliminado/obsoleto · 36.0 · Plan: B8, K2
- 36.0-13: `selectedFilter` de `fileDialogGet(Save|Open)FileName(s)` (>3 argumentos) no hace nada; validar la extensión (VELNEO-19498). 36.0-14: `lastResortFamily`/`lastResortFont` y algunos enums obsoletos; quitarlos (VELNEO-19359).

### 36.0-15 · API JS con resultados distintos: VFormData y VSysInfo
MEDIA · Corrección que altera resultados · 36.0 · Plan: B8, K2
- **Cambio**: `VFormData.append(clave, VFile)` envía el filename con extensión; `getOsString` da Windows 11 en Windows 11 (antes "Windows 10"); en Velneo Web `getOs*` devuelven la plataforma (35.3).
- **Detectar**: `.append(…, new VFile`, `getOsString(`, comparaciones con `"Windows 10"`.
- **Acción**: revisar receptores multipart y lógica por SO.
- **Fuente**: VELNEO-19374, -18262, -19020

### 36.0-16 · Visor HTML: Chromium 112 y caché en memoria
BAJA · Cambio de comportamiento · 36.0 · Plan: P4
- Chromium 112 (parche 121), caché no persistente, render por GPU (`--disable-gpu` para software). Probar páginas embebidas. notas 36

### 36.0-17 · vClient: mensajes de reconexión según modo
BAJA · Cambio de comportamiento · 36.0 · Plan: ENTORNO
- Preguntar explica consecuencias; no reconectar avisa antes de cerrar. Avisar a usuarios. VELNEO-19632

### 36.0-18 · vServer: limitar versiones TLS (también 35.4)
BAJA · Seguridad · 36.0 · Plan: ENTORNO
- Entradas `tlsVersionRequired` (TlsV1_2, TlsV1_2OrLater, TlsV1_3…) y `tlsRenegotiateNotAllowed`. Configurar TLS ≥ 1.2 y probar clientes. VELNEO-18928

### 36.0-19 · Vista de datos de lista: getData lee la lista completa
OPORTUNIDAD · Mejora disponible · 36.0 · Plan: B12, K2
- **Clasificación**: no rompe nada al migrar. No se clasifica como CONFIRMADO ni A REVISAR ni cuenta en el resumen: sus coincidencias van a la sección 7 del informe («Oportunidades de mejora»).
- **Cambio**: `VAbstractListDataView.getData(seleccionados)` (equivale a `Interfaz: Obtener datos de la vista`) devuelve `{ok, header, data, foot}` con todos los registros (`false`) o solo los seleccionados (`true`), aunque la rejilla no haya leído aún los maestros. Recorrer con `listSize()` + `data(fila, columna)` da lo pintado: con muchos registros, los maestros sin leer salen como `...`.
- **Detectar**: scripts que recorren una lista con `listSize()`/`data(fila, columna)` para exportar, copiar o enviar datos. Descarta los `data(index, role)` de modelos QML y cualquier `data(a, b)` que no sea sobre una vista de datos de lista.
- **Acción**: pasarlos todos a `getData` con el mismo filtro; comprobar `ok` (si es falso, avisar sin escribir la salida); trae también columnas ocultas (filtrar por posición con `isColumnHidden()` tras comprobar que `header.length` = `columnCount()`, descartar imágenes con `dataType()`); los valores llegan como texto con el formato de la rejilla y las vacías pueden ser `null`.
- **Fuente**: 36/velneo-vdevelop/scripts/lenguajes/javascript/clases/vabstractlistdataview

### 36.1-01 · Filtrado con lupa: progreso modal
BAJA · Cambio de comportamiento · 36.1 · Plan: P5
- No se puede usar la aplicación mientras filtra. Avisar a usuarios. VELNEO-20173

### 36.2-01 · SDV: Recorrer directorio del servidor excluye . y ..
MEDIA · Corrección que altera resultados · 36.2 · Plan: B10
- **Cambio**: en 36.0–36.1 devolvía `.` y `..` (riesgo de bucle recursivo); 36.2 vuelve a excluirlos.
- **Detectar**: `sdvrecorrerdirectorio` recursivo o filtrando `.`/`..`.
- **Acción**: usar 36.2+; quitar filtros añadidos para 36.0–36.1.
- **Fuente**: VELNEO-20288

### 36.3-01 · vModApache ya no sirve campos objeto Privados
ALTA · Seguridad · 36.3 · Plan: P6
- **Cambio**: campos objeto (dibujos/ficheros) con estilo Privado ya no se sirven por URL.
- **Detectar**: campos objeto `Privado` pedidos por URL (`/dibujo`, nomenclatura de objetos) desde webs o apps externas.
- **Acción**: quitar Privado si debe ser público o servirlo con proceso web con control de acceso.
- **Fuente**: VELNEO-20780 · velneo-vmodapache/nomenclatura-de-objetos-en-urls#dibujos

### 36.3-02 · Rejillas: scroll sin menú; edición de objeto texto
BAJA · Cambio de comportamiento · 36.3 · Plan: P2
- Sin menú contextual en el scroll; en rejilla editable el objeto texto edita y navega como el resto. Probarlo. VELNEO-19428, -20480

### 36.6-01 · Regresiones de la 36 corregidas: usar la última 36.x
MEDIA · Requisito/entorno · 36.1–36.6 · Plan: B10, ENTORNO
- **Cambio**: fallos de 36.0 corregidos: 36.1 `Informe personalizable: Imprimir`+`Configurar impresora lógica`, ODBC Driver pide contraseña, vLanzadera en nueva pestaña; 36.2 `Ejecutar documento` con URL en Velneo Web; 36.3 `Reproducir sonido`, tareas vAdmin "Ejecutar proceso" desfasadas; 36.3/36.6 miles < 10.000 y fechas ISO sin formato en informes personalizables; 36.4 vModApache local + informe con código de barras.
- **Detectar**: comandos de B10 salvo los dos primeros; tareas vAdmin (entorno). `informeexternoimprimir` por "Informe personalizable: Imprimir": confirmar nombre canónico con dumpSchema({dump:'comandos'}).
- **Acción**: no quedarse en 36.0–36.5; re-guardar tareas programadas con 36.2+.
- **Fuente**: VELNEO-20394, -21974 · notas 36

### 36.6-02 · vClient "solo para mí" y vUpdater no se autoactualizan
MEDIA · Requisito/entorno · 36.6 · Plan: ENTORNO
- **Cambio**: vClient Windows < 36.6 "solo para mí" no se autoactualizaba ante otro vServer; vUpdater podía fallar sin `libcrypto-1_1-x64.dll`/`libssl-1_1-x64.dll` en `vUpdater\`.
- **Detectar**: entorno.
- **Acción**: antes de subir vServer, ejecutar el proceso de Velneo en 1º plano desde `ON_INIT_CLIENT`, o copiar las DLL a `vUpdater\`.
- **Fuente**: notas 36
