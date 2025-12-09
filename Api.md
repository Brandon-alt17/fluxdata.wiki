# API — FluxData (Módulo XML / API interna)
## 1. Resumen y propósito

La “API” documentada en esta sección corresponde a los servicios internos que conectan el frontend web con el backend del validador XML (módulo dashboard-xml). No es una API pública para terceros: su objetivo es recibir archivos XML (UBL 2.1) subidos por usuarios autenticados, validar su estructura y contenido, persistir un registro de la operación y devolver al frontend un informe técnico que permita mostrar estado, errores y detalles del documento.

Esta documentación describe los endpoints disponibles, su propósito, formato de entrada y salida, validaciones realizadas, códigos de error, comportamientos especiales, y recomendaciones operativas y de seguridad.

***

## 2. Autenticación / autorización

**Método empleado:** token JWT almacenado en cookie (token).

**Requisito:** Todas las rutas del módulo XML requieren sesión válida. Si la cookie no existe o el JWT no es válido, la respuesta será de no autorizado.

**Nota:** Aunque el servidor permite CORS y acepta Authorization en headers, el módulo XML utiliza exclusivamente la cookie para identificar al usuario (se extrae y verifica con la JWT_SECRET del entorno).

Consecuencia: Las llamadas desde el frontend deben realizarse en contexto de sesión autenticada (la cookie debe estar presente y enviarse automáticamente por el navegador).

***

## 3. Endpoints del módulo XML (lista y propósito)
## 3.1 POST /api/dashboard-xml/upload

### Propósito: 
Recibe un archivo XML (multipart/form-data), lo parsea, valida, extrae metadatos, calcula CUFE si es posible, guarda un registro en BD (Documentos_XML y tablas relacionadas) y devuelve el objeto documento creado junto a un mensaje.

### Entrada esperada:

* **Tipo de petición:** multipart/form-data
* **Campo del formulario:** archivo (file)
* El archivo debe ser XML (MIME type conteniendo xml).

### Validaciones previas a procesar:

* Archivo presente
* MIME type contiene xml
* Parseo XML válido (se remueve BOM si corresponde)
* Si el XML viene envuelto en AttachedDocument, el contenido embebido (base64 o CDATA) es extraído y parseado

### Procesamiento / validaciones aplicadas (resumen):

1. Normalización de claves para ignorar namespaces (se eliminan prefijos cac: / cbc: para manejar nodos por su nombre simple).
1. Detección del tipo raíz y clasificación tipo de documento (Factura / Nota Crédito / Nota Débito).
1. Extracción de nodo UUID/ID o cálculo de CUFE con la cadena compuesta por: ID, IssueDate, IssueTime, PayableAmount, TaxAmount, NIT emisor, NIT receptor y la CLAVE_TECNICA (variable ambiente). Hash SHA-384 en mayúsculas.
1. Extracción de emisor y receptor (nit, nombre, dirección, ciudad, contactos).
1. Extracción de totales: subtotal, impuestos, total pagable.
1. Extracción de líneas/ítems: cantidad, unidad, descripción, precio unitario, IVA (búsqueda recursiva del porcentaje), total por línea.
1. Extracción de pago: forma de pago y medio (mapeo con tablas internas)
1. Cálculo de fechas (IssueDate, IssueTime, Payment due).
1. Estado de aceptación técnica (función validarDIAN) que checa existencia de ID y IssueDate y presencia mínima de parties; retorna Aceptado o Rechazado.
1. Persistencia: se crea registro de cliente (Clientes), documento (Documentos_XML), lineas en tabla Producto_Factura, y registro de sistema (Registros_Sistema).
1. Respuesta JSON con message y documento (objeto creado con campos persistidos).

### Respuesta esperada (éxito):

* Código HTTP: 200
* Cuerpo JSON con:
    * message: texto informativo ("XML procesado correctamente")
    * documento: objeto con campos principales (tipo_documento, numero_documento, consecutivo_completo, fecha_emision, subtotal, impuestos, valor_total, moneda, cufe, estado_dian, datos de emisor, datos de cliente, productos, id_documento, etc.)

### Errores frecuentes (respuestas):

* 400 — Archivo no subido
* 400 — Tipo de archivo no permitido (no XML)
* 401 — No autenticado / token inválido
* 500 — Error interno procesando el XML

### Observaciones operativas:

* El servidor usa un almacenamiento temporal en uploads/ y persiste la ruta en xml_archivo. Es responsabilidad del equipo definir la política de retención/depuración.

* El número consecutivo de documento se calcula contando documentos existentes del usuario y sumando 1; esto puede generar condiciones de carrera en cargas simultáneas (ver sección recomendaciones).

***

## 3.2 GET /api/dashboard-xml/data

### Propósito: 
Devuelve un resumen de los documentos recientes, estadísticas y conteos por tipo para el usuario autenticado.

### Entrada:
Ninguna (solo cookie de sesión).

### Salida esperada:

* Código 200 con JSON que contiene:
    * docs: lista de documentos (hasta 50, incluye relaciones Producto_Factura, Usuarios, Clientes)
    * estadisticas: conteo por estado (Aceptado / Rechazado)
    * tipos: conteo por tipo de documento (Factura / Nota Crédito / Nota Débito)
    * total: sumatoria total de documentos

### Errores:

* 401 si no autenticado
* 500 error interno

**Uso en frontend:** llenar panel de dashboard con gráficas y recuentos.

***

## 3.3 GET /api/dashboard-xml/historial

### Propósito:
Devuelve el historial completo (o paginado según implementación) de validaciones/documentos del usuario.

### Salida:
Lista de documentos con Producto_Factura, Usuarios, Clientes. En la implementación actual se ajustan iva como número en el mapeo de producto.

**Errores:** 401, 500.

***

## 3.4 GET /api/dashboard-xml/ver-xml/:id

### Propósito:
Entregar el XML original asociado a un registro (descarga o vista).

### Parámetros: 
:id = id_documento (numérico)

### Salida:

* Si existe, se devuelve el contenido del archivo XML con header Content-Type: application/xml; charset=utf-8.
* 404 si el documento no existe o no hay archivo almacenado.
* 401 si no autenticado.

Nota: El endpoint lee el archivo desde la ruta registrada en xml_archivo. Si el archivo fue eliminado del filesystem la respuesta será 404.

***

## 4. Formatos, headers y campo de formulario (frontend)

* Subida de archivo: multipart/form-data con campo archivo.
* Autenticación: cookie token gestionada por el flujo de login del frontend; la petición debe enviarse con credenciales (fetch/XHR con credentials: 'include' o equivalente).
* Respuesta: siempre JSON salvo /ver-xml/:id que devuelve application/xml.
* Encabezados adicionales: Content-Type para multipart no se fija manualmente (browser lo genera). No se espera Authorization header para estos endpoints.

***

## 5. Reglas de validación internas (detalle técnico)

Las validaciones aplicadas combinan checks estructurales y lógicos:

1. XML bien formado — parseo sin errores. Manejo de BOM inicial.
1. AttachedDocument — si el XML contiene contenedor AttachedDocument, se extrae la factura interna (base64 o CDATA) y se reparsea.
1. Normalización de nombres — se elimina prefijo de namespace (p. ej. cac:, cbc:) para facilitar búsqueda de nodos.
1. Presencia de campos obligatorios mínimos — ID (o InvoiceID), IssueDate. Si faltan se marca como rechazo técnico.
1. Cálculo/validación CUFE — si hay UUID se usa, si no se calcula con cadena definida y CLAVE_TECNICA. Hash SHA-384 en mayúsculas.
1. Totales y moneda — extracción y conversión a números. Se reportan inconsistencias si hay desajuste entre totales y sumatoria de líneas (si aplica).
1. Impuestos — se extrae TaxTotal y busca IVA dentro de items con función recursiva.
1. Líneas — se normalizan líneas que pueden venir como array o único objeto; se extraen cantidad, precio, total, unidad y descripción.
1. Formas y medios de pago — se mapean códigos a textos mediante tablas internas.
1. Fechas — IssueDate y IssueTime combinados en objeto fechaEmision; IssueTime si no tiene zona se asume -05:00 como fallback.
1. Creación de relaciones — se crea registro de cliente y se asocia con documento; se crea Producto_Factura por cada línea.

***

## 6. Estructura de respuesta (campos relevantes devueltos)

El objeto documento devuelto tras upload incluye, entre otros:

* id_documento (PK)
* tipo_documento (Factura / Nota Crédito / Nota Débito)
* numero_documento (secuencia interna)
* consecutivo_completo
* fecha_emision (ISO)
* fecha_vencimiento (si aplica)
* subtotal, impuestos, valor_total, moneda
* xml_archivo (ruta en servidor)
* xml_json (estructura JSON parseada del XML)
* cufe (UUID o CUFE calculado)
* estado_dian (Aceptado / Rechazado según validación mínima)
* forma_pago, medio_pago
* Clientes (referencia al registro creado)
* Producto_Factura (array de líneas con fields: descripcion, cantidad, unidad_medida, precio_unitario, iva, total)
* Usuarios (referencia al usuario que subió el XML)
> Importante: Los nombres exactos de campos se corresponden con las columnas del modelo Prisma usado en el proyecto.

***

## 7. Códigos de error y convenciones

Se recomienda documentar y usar los siguientes códigos lógicos (la implementación actual devuelve mensajes textuales y HTTP codes; aquí se propone una convención clara para la Wiki):

* 200 OK — Procesamiento exitoso
* 400 BAD_REQUEST:
    * FILE_MISSING — No se recibió archivo
    * FILE_TYPE_NOT_ALLOWED — No es XML
    * XML_MALFORMED — Error de parseo XML
    * ATTACHED_DOC_MISSING — AttachedDocument no contiene factura
* 401 UNAUTHORIZED — Cookie JWT ausente o inválida (No autenticado, Token inválido)
* 404 NOT_FOUND — Recurso no existente (ver-xml/:id)
* 409 CONFLICT — (opcional) documento duplicado (si se implementa detección por CUFE/ID)
* 500 INTERNAL_ERROR — Error inesperado en el servidor

Recomendación: armonizar los mensajes HTTP con códigos de error en el cuerpo ({code: "XML_MALFORMED", message: "…", details: [...]}) para facilitar manejo en frontend y tests.

***

## 8. Comportamientos especiales y reglas de negocio observadas

* AttachedDocument: el endpoint acepta facturas embebidas en AttachedDocument y extrae el XML interno.
* Normalización namespaces: el validador elimina prefijos, lo que permite aceptar variantes de UBL con o sin prefijos.
* Cálculo de CUFE: si no existe nodo UUID, el CUFE se calcula con CLAVE_TECNICA del .env. Esto implica que el validador puede generar un identificador técnico usado internamente, pero no debe ser entendido como CUFE oficial ante DIAN.
* Consecutivo interno: se calcula por contador de documentos del usuario; esto no es el consecutivo fiscal oficial, es un consecutivo interno para facilidad. Riesgo de conflicto con cargas paralelas.
* Persistencia del XML: se guarda la ruta del archivo físico (xml_archivo) y el JSON parseado (xml_json) en la BD.
* Registro de auditoría: cada validación genera un registro en Registros_Sistema con tipo Validación XML y resultado.

***

## 9. Consideraciones de seguridad y operación

* Validación y saneamiento: sanear y validar todo input; el XML no debe ejecutarse ni interpretarse más allá del parseo. Evitar inyección de datos almacenados.
* Límites y control de tamaño: la implementación actual no establece límite explícito de tamaño en multer. Recomendación: establecer límite de tamaño de archivo (por ejemplo 5–10 MB) y validar antes de procesar.
* Gestión de archivos temporales: definir política de retención y limpieza de uploads/ para evitar acumulación y exposición de archivos sensibles; mover a almacenamiento seguro (S3 o disco con acceso restringido) si es producción.
* Autorización por recurso: aunque hay autenticación, asegurar que ver-xml/:id solo permita acceder a documentos del usuario correspondiente.
* Protección contra DOS: aplicar rate-limits a endpoints de upload y APIs data/historial.
* Logs y trazabilidad: almacenar suficiente información en Registros_Sistema para auditoría (user, ip opcional, nombre_usuario, acción, resultado, mensaje).

***

## 10. Recomendaciones técnicas (para robustecer la API interna)

1. Idempotencia: implementar verificación por CUFE o ID del XML para evitar duplicados y permitir reintentos seguros.
1. Transacciones: usar transacciones DB al crear cliente, documento, lineas y registro para asegurar atomicidad y evitar estados parciales.
1. Consecutivo seguro: evitar contar documentos para generar número secuencial; usar secuencias/diferente estrategia para evitar condiciones de carrera.
1. Límites y validaciones: definir maxFileSize en la configuración de subida; validar encoding y charset.
1. Validaciones XSD: si se desea mayor rigor, ejecutar validación contra XSD oficial de DIAN además del parseo libre.
1. Respuestas estandarizadas: devolver objetos de error con { code, userMessage, details[] }.
1. Pruebas automatizadas: crear test-cases con XML válidos/invalidos, AttachedDocument y edge-cases (faltan nodos, múltiples namespaces, decimal con coma, etc).
1. Monitoreo: métricas de tiempo de procesamiento por documento, tasa de validaciones, tasa de errores por tipo.

***

## 11. Casos de prueba recomendados (principales)

Para validar comportamiento del endpoint upload y del módulo:

* Subir XML válido simple (Invoice) → esperar 200, estado_dian: Aceptado
* Subir Invoice con Missing ID → 200 pero estado_dian: Rechazado o 400 según política
* Subir AttachedDocument con factura embebida base64 → 200, parseo correcto
* Subir archivo no XML → 400 FILE_TYPE_NOT_ALLOWED
* Subir sin cookie/token → 401 UNAUTHORIZED
* Subir XML con líneas múltiples y IVA en distintos formatos → verificar extracción de Producto_Factura y iva numérico
* Descargar XML con ver-xml/:id de documento existente y no existente → 200 / 404
* Cargas simultáneas de varios XML para el mismo user → verificar concurrencia y consecutivo

***

## 12. Flujo completo (resumido)

1. Usuario autenticado en front sube archivo vía formulario.
1. Front envía multipart/form-data con cookie JWT incluida.
1. Backend valida autenticación y tipo de archivo.
1. Backend parsea, normaliza, extrae metadatos y ejecuta validaciones.
1. Backend persiste registros (cliente, documento, líneas, registro de sistema).
1. Backend devuelve respuesta JSON con documento creado o lista de errores.
1. Front muestra resultado y detalles al usuario para correcciones o descarga.

