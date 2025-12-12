# DOCUMENTO DE PRUEBAS — FLUXDATA

## 1. Introducción

El propósito de este documento es definir las estrategias, escenarios, casos de prueba y criterios de aceptación necesarios para asegurar el correcto funcionamiento del sistema FluxData, una plataforma destinada a la validación técnica de documentos XML UBL 2.1.

Estas pruebas garantizan la calidad del sistema en términos de:

* Correcta validación y procesamiento de archivos XML
* Funcionamiento estable del backend
* Funcionamiento correcto del frontend y de la comunicación client-servidor
* Integridad de los datos almacenados en la base de datos
* Manejo adecuado de errores, excepciones y casos límite

El documento define pruebas manuales, pruebas automatizables y escenarios de validación completos.

***

## 2. Alcance de las Pruebas

Las pruebas cubren los siguientes componentes del sistema:

### Frontend (React)

* Login y autenticación
* Carga de archivo XML
* Visualización de resultados
* Navegación entre páginas
* Dashboard e historial

### Backend (Node.js + Express)

* Endpoints internos
* Validación de sesión
* Procesamiento de archivos
* Validación del XML
* Conversión del XML a JSON
* Persistencia en base de datos

### Base de Datos (Prisma)

* Inserción de documentos
* Inserción de productos
* Relación con usuarios
* Registro de auditorías

### Validación XML UBL 2.1

* Facturas
* Notas crédito
* Notas débito
* AttachedDocument
* XML corruptos o incorrectos
* XML con estructura incompleta

***

## 3. Tipos de Pruebas

### 3.1 Pruebas Funcionales

Evalúan que el sistema cumpla los requisitos principales:

* Subida de XML
* Decodificación del documento
* Detección del tipo (Factura / Nota crédito / Nota débito)
* Extracción de campos obligatorios
* Persistencia en BD
* Respuestas válidas al usuario

### 3.2 Pruebas de Backend (API interna)

Verifican:

* Status codes
* Respuestas estructuradas
* Validación de sesión (JWT)
* Manejo de archivos inválidos
* Errores controlados

### 3.3 Pruebas de Validación XML

Las más importantes del sistema.
Cubren:

* CUFE presente
* CUFE ausente (requiere cálculo interno)
* Namespace con prefijos
* Namespace sin prefijos
* AttachedDocument con XML interno
* AttachedDocument con base64
* Líneas de productos en array y fuera de array
* Totales faltantes
* Moneda ausente
* Emisor / receptor ausentes

### 3.4 Pruebas de Base de Datos

Validan que:

* Se almacene correctamente cada documento
* Se produzca el consecutivo interno
* Se registren correctamente los productos extraídos
* Se creen o actualicen clientes
* Se cree un registro de auditoría

### 3.5 Pruebas de Interfaz

Evalúan:

* Flujo de carga
* Redirección si no hay sesión
* Vista del historial
* Vista del XML almacenado

### 3.6 Pruebas de Errores y Casos Negativos

Se prueba:

* XML vacío
* XML corrupto
* Archivo no XML (PDF, PNG, TXT)
* XML sin documento raíz esperado
* Archivo con más tamaño del permitido
* Desconexión de la BD

***

## 4. Escenarios de Prueba

A continuación se presentan escenarios completos, con entradas, proceso esperado y salida esperada.

### 4.1 Escenario: Subir factura XML válida

**Entrada:**
Factura UBL 2.1 con todos los campos obligatorios.

**Resultado esperado:**

* El backend parsea el XML correctamente.
* Se identifica como Factura.
* Se extraen emisor, receptor, fecha, totales, productos.
* Se verifica o calcula el CUFE.
* El documento se almacena en base de datos.
* El frontend muestra el estado “Aceptado”.


### 4.2 Escenario: Subir Nota Crédito válida

El comportamiento esperado es igual al anterior, pero el tipo de documento cambia a Nota Crédito, identificada por el nodo raíz.


### 4.3 Escenario: Subir XML con AttachedDocument

**Entrada:**
Archivo con estructura:

<AttachedDocument>
<cbc:Description><![CDATA[…factura UBL…]]></cbc:Description></AttachedDocument>

**Resultado esperado:**

* Se detecta que el XML real está dentro del documento.
* Se decodifica CDATA o base64.
* Se procesa nuevamente dicho XML.


### 4.4 Escenario: XML con namespaces variables

**Entrada:**
Factura con prefijos personalizados.

**Resultado esperado:**

Sistema debe normalizar namespaces.
Debe identificar nodos sin importar el prefijo.


### 4.5 Escenario: XML sin CUFE

**Entrada:**
Factura válida pero sin <UUID>.

**Resultado esperado:**

Backend calcula un CUFE simulado.


### 4.6 Escenario: XML con errores de estructura

**Entrada:**
Nodos incompletos o ausentes (ej. sin <AccountingSupplierParty>).

**Resultado esperado:**

* Estado del documento marcado como “Rechazado”.
* Error reportado correctamente.


### 4.7 Escenario: Archivo no XML enviado

**Entrada:**
Archivo PDF o PNG.

**Resultado esperado:**

Backend responde con error 400.
No se procesa nada.


### 4.8 Escenario: Fallo de autenticación

**Entrada:**
Petición sin cookie JWT.

**Resultado esperado:**

* Backend responde 403 o mensaje de "sesión inválida".
* Frontend redirige a login.


***

## 5. Casos de Prueba (tablas)

### 5.1 Pruebas de Backend

| ID    | Caso                     | Entrada            | Resultado esperado          |
|-------|---------------------------|--------------------|------------------------------|
| BE-01 | Subida correcta           | XML válido         | 200 + JSON con documento     |
| BE-02 | XML corrupto              | Archivo malformado | 400 error controlado         |
| BE-03 | No autenticado            | Sin JWT            | 403                          |
| BE-04 | XML con AttachedDocument  | AD + Factura interna | Procesamiento correcto     |
| BE-05 | No XML                    | PDF/Imagen         | Error archivo inválido       |

### 5.2 Pruebas XML

| ID      | Caso           | Resultado                  |
|---------|----------------|----------------------------|
| XML-01  | Sin CUFE       | Se calcula CUFE            |
| XML-02  | Sin totales    | Documento Rechazado        |
| XML-03  | Sin emisor     | Rechazado                  |
| XML-04  | Base64 interno | Decodificación correcta    |
| XML-05  | Factura grande | Procesamiento bajo 500ms   |

### 5.3 Pruebas Frontend

| ID    | Caso            | Resultado                    |
|-------|-----------------|------------------------------|
| FE-01 | Login correcto  | Acceso al sistema            |
| FE-02 | Login incorrecto| Mostrar errores              |
| FE-03 | Subida de XML   | Mostrar resultados           |
| FE-04 | Historial       | Listar documentos            |
| FE-05 | Ver XML         | Mostrar contenido almacenado |

***

## 6. Pruebas de Integración

Las pruebas de integración verifican el flujo completo:

1. Usuario inicia sesión
1. Sube archivo
1. Backend procesa
1. Guarda en BD
1. Frontend recibe resultados
1. Usuario consulta historial
1. Usuario abre documento almacenado

Debe funcionar sin interrupciones.

***

## 7. Criterios de Aceptación

Un documento se considera válido si:

* Se pudo parsear sin errores
* El tipo de documento fue identificado
* Los campos obligatorios existen
* Hay al menos un producto válido
* La fecha y moneda fueron extraídas
* El CUFE fue recuperado

El procesamiento se considera completado si:

* Los datos se guardaron en BD
* El resultado se devolvió al frontend

***

## 8. Herramientas Sugeridas para Pruebas Automatizadas

Para futuro:

* Jest (pruebas unitarias backend)
* Supertest (pruebas de endpoints)
* Playwright o Cypress (frontend e2e)
* Postman (colecciones de pruebas manuales automatizables)

***

###  Herramienta utilizada: Jest

Jest es el framework seleccionado para realizar pruebas unitarias y pruebas de componentes en React debido a:

- Facilidad de configuración  
- Sintaxis sencilla (`test`, `expect`)  
- Compatibilidad con React Testing Library  
- Soporte para mocks de funciones y peticiones HTTP  

---

### 5.1.X Pruebas de Backend – Endpoint Login

| ID | Caso | Entrada | Resultado esperado |
|----|-------|---------|--------------------|
| BE-LOGIN-01 | Falta email/usuario o contraseña | `{ emailOrName: "", password: "" }` | 400 + `{ error: "Usuario/email y password son requeridos" }` |
| BE-LOGIN-02 | Login admin correcto | Credenciales iguales a env vars | 200 + JSON con datos admin + cookie `token` |
| BE-LOGIN-03 | Usuario no existe | `{ emailOrName: "x", password: "x" }` | 401 + `{ error: "Credenciales inválidas" }` |
| BE-LOGIN-04 | Usuario inactivo | usuario.estado = "inactivo" | 403 + `{ error: "Cuenta inactiva, contacte al administrador" }` |
| BE-LOGIN-05 | Contraseña incorrecta | Password incorrecto | 401 + `{ error: "Credenciales inválidas" }` |
| BE-LOGIN-06 | Login usuario válido | Usuario activo + contraseña correcta | 200 + JSON con datos usuario + cookie `token` |
| BE-LOGIN-07 | Error inesperado | Prisma falla | 500 + `{ error: "Error interno en login" }` |

---

### 5.2 Pruebas XML – Validación del procesamiento y reglas DIAN

| ID | Caso | Entrada | Resultado esperado |
|----|-------|---------|--------------------|
| XML-01 | XML válido con CUFE | XML con `<UUID>` presente | El sistema guarda el documento sin recalcular CUFE |
| XML-02 | XML sin CUFE | XML sin nodo `<UUID>` | El sistema calcula el CUFE mediante la función `calcularCUFE()` |
| XML-03 | XML sin totales | Falta `PayableAmount` o `LineExtensionAmount` | `validarDIAN()` clasifica el documento como **Rechazado** |
| XML-04 | XML sin emisor | Falta `AccountingSupplierParty` | El documento es marcado como **Rechazado** |
| XML-05 | XML sin cliente | Falta `AccountingCustomerParty` | El documento es marcado como **Rechazado** |
| XML-06 | XML con Base64 interno | Nodo `EmbeddedDocumentBinaryObject` con Base64 | Se decodifica y procesa correctamente el XML interno |
| XML-07 | XML con CDATA | `ExternalReference → Description` con CDATA | Se extrae y procesa el XML interno |
| XML-08 | XML corrupto | Tags mal cerrados o estructura inválida | Respuesta **500**: “Error procesando el XML” |
| XML-09 | XML grande | Archivo > 5MB | El sistema procesa sin caerse y registra el documento |
| XML-10 | XML sin dirección cliente | Información incompleta | El sistema crea cliente con valores por defecto |
| XML-11 | XML con múltiples namespaces | UBL 2.1 con `cbc:` `cac:` | Se normalizan las claves y se procesa sin errores |
| XML-12 | XML con múltiples líneas | Varias `InvoiceLine` | Se registran todas en `Producto_Factura` |
| XML-13 | XML con IVA interno | `TaxSubtotal → Percent` | `buscarIVA()` detecta y guarda el porcentaje de IVA |
| XML-14 | Archivo no XML | PDF, TXT, PNG, etc. | **400**: “Solo se aceptan archivos XML” y se elimina el archivo |
| XML-15 | XML con fecha futura | `IssueDate` > fecha actual | `validarDIAN()` genera advertencia: fecha futura |
| XML-16 | AttachedDocument sin factura | Sin XML interno | **400**: “No se encontró la factura dentro del AttachedDocument” |

### 5.3 Casos de prueba – Frontend (React + Jest + Testing Library)

| ID | Caso de Prueba | Descripción | Resultado Esperado |
|----|----------------|-------------|---------------------|
| FE-01 | Login correcto | Usuario ingresa credenciales válidas | Redirige al Dashboard |
| FE-02 | Login incorrecto | Usuario deja campos vacíos o inválidos | Muestra mensaje "Credenciales inválidas" |
| FE-03 | Campos requeridos | Validación en formulario de login | Marca campos como requeridos |
| FE-04 | Render de formulario | Verifica presencia de inputs y botón | Elementos visibles en pantalla |
| FE-05 | Carga de XML | Usuario selecciona un archivo XML válido | Vista previa mostrada correctamente |
| FE-06 | XML inválido | Archivo no es XML | Muestra mensaje "Formato no permitido" |
| FE-07 | Botón deshabilitado | Sin archivo seleccionado | Botón de enviar deshabilitado |
| FE-08 | Registro – contraseñas no coinciden | Validación en formulario | Mensaje "Las contraseñas no coinciden" |
| FE-09 | Registro exitoso | Datos correctos en formulario | Muestra mensaje de éxito |
| FE-10 | Navegación | Verifica rutas con react-router | Cambia de vista correctamente |

### 5.4 Casos de prueba – Frontend (React + Jest + Testing Library)

| ID | Caso de Prueba | Descripción | Resultado Esperado |
|----|----------------|-------------|---------------------|
| FE-01 | Login correcto | Usuario ingresa credenciales válidas | Redirige al Dashboard |
| FE-02 | Login incorrecto | Usuario deja campos vacíos o inválidos | Muestra mensaje "Credenciales inválidas" |
| FE-03 | Campos requeridos | Validación en formulario de login | Marca campos como requeridos |
| FE-04 | Render de formulario | Verifica presencia de inputs y botón | Elementos visibles en pantalla |
| FE-05 | Carga de XML | Usuario selecciona un archivo XML válido | Vista previa mostrada correctamente |
| FE-06 | XML inválido | Archivo no es XML | Muestra mensaje "Formato no permitido" |
| FE-07 | Botón deshabilitado | Sin archivo seleccionado | Botón de enviar deshabilitado |
| FE-08 | Registro – contraseñas no coinciden | Validación en formulario | Mensaje "Las contraseñas no coinciden" |
| FE-09 | Registro exitoso | Datos correctos en formulario | Muestra mensaje de éxito |
| FE-10 | Navegación | Verifica rutas con react-router | Cambia de vista correctamente |



### 9. Conclusión

Durante el desarrollo y pruebas del sistema **FluxData**, se llevaron a cabo evaluaciones exhaustivas que incluyen:

- Pruebas de **backend**, verificando la correcta gestión de usuarios, autenticación, subida de archivos y procesamiento de documentos XML.  
- Pruebas de **XML**, asegurando la validez de campos críticos como CUFE/CUDE, totales, proveedor y cliente, incluyendo escenarios con documentos incompletos o malformados.  
- Pruebas de **frontend**, comprobando la funcionalidad de login, subida de archivos, visualización de documentos y la interacción con el historial de facturas.  

Estas pruebas permitieron identificar comportamientos esperados y errores potenciales, evaluando tanto escenarios positivos como negativos, así como la integración entre frontend, backend y base de datos.  

El análisis de los resultados obtenidos proporciona un registro detallado del desempeño del sistema frente a diferentes casos de uso y tipos de documentos electrónicos, sirviendo como referencia para futuras mejoras y mantenimiento del sistema.
