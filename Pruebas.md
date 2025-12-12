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

### 🛠️ Herramienta utilizada: Jest

Jest es el framework seleccionado para realizar pruebas unitarias y pruebas de componentes en React debido a:

- Facilidad de configuración  
- Sintaxis sencilla (`test`, `expect`)  
- Compatibilidad con React Testing Library  
- Soporte para mocks de funciones y peticiones HTTP  

---

### 📌 Casos de Prueba Definidos

#### **1. Validación de NIT (Debe tener 10 dígitos numéricos)**

```javascript
test("muestra error si el NIT no tiene 10 dígitos", async () => {
  await userEvent.type(screen.getByPlaceholderText("NIT"), "123");
  await userEvent.click(screen.getByText("Registrarse"));

  expect(
    await screen.findByText("El NIT debe tener 10 dígitos numéricos")
  ).toBeInTheDocument();
});
```

---

#### **2. Avance a Step 2 cuando el pre-registro es exitoso**

```javascript
test("pasa al Step 2 cuando el pre-registro es exitoso", async () => {
  fetch.mockResolvedValueOnce({
    ok: true,
    json: async () => ({ msg: "OK" }),
  });

  await userEvent.click(screen.getByText("Registrarse"));

  expect(
    await screen.findByText("Verificación de correo")
  ).toBeInTheDocument();
});
```

---

#### **3. Mostrar y ocultar contraseña**

```javascript
test("permite mostrar/ocultar la contraseña", async () => {
  const inputPassword = screen.getByPlaceholderText("Contraseña");
  const toggle = inputPassword.nextSibling;

  await userEvent.click(toggle);

  expect(inputPassword.type).toBe("text");
});
```

---

### 📄 Evidencia de ejecución (simulada)

```text
PASS  tests/RegisterForm.test.jsx
✓ Validación de NIT
✓ Campos obligatorios
✓ Llamada exitosa al endpoint /pre-register
✓ Cambio de Step 1 → Step 2
✓ Mostrar/Ocultar contraseña

Test Suites: 1 passed, 1 total
Tests:       5 passed, 5 total
```

---

## 9. Conclusión

El sistema FluxData requiere una batería de pruebas amplia debido a:

* La variedad de documentos UBL
* La complejidad del procesamiento XML
* La interacción entre frontend, backend y base de datos

Este documento establece:

* Qué debe probarse
* Cómo debe probarse
* Qué resultados deben esperarse
* Casos positivos y negativos
* Pruebas de integración del sistema completo