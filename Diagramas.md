# Diagramas

## Diagrama de base de datos 
### ¿Qué tipo de diagrama es?
Es un Diagrama Entidad–Relación (MER).
Representa la estructura lógica de la base de datos: entidades, sus campos y cómo se relacionan.
### ¿Para qué se usa el MER?
El MER se usa para:
* Diseñar la base de datos antes de crearla.
* Entender el comportamiento del sistema a nivel de datos.
* Definir relaciones y cardinalidades entre entidades.
* Servir como guía para programadores y DBAs al construir las tablas.
* Evitar errores en integridad, duplicidad, borrados incorrectos, etc.
Es literal el “mapa” de tus datos.
### ¿Cómo lo usamos dentro de tu aplicación Fluxdata?
En tu sistema:
* Empresa se usa para saber quién emite documentos.
* Configuración Técnica se usa para firmar, enviar y validar con la DIAN.
* Usuario permite controlar accesos y roles.
* Documento representa facturas, notas débito/crédito, etc.
* Item_Documento define los productos de cada factura.
* Evento_DIAN almacena los eventos del RADIAN.
* PDF guarda la ruta del PDF generado con el CUFE.
* Trazabilidad guarda quién hizo qué acción y cuándo.
El MER te ayuda a:
* Construir correctamente los models en backend.
* Definir las migraciones o scripts SQL.
* Validar que todo tenga referencias correctas (FK).
* Mantener ordenado y escalable el sistema.
<img width="799" height="781" alt="drawio" src="https://github.com/user-attachments/assets/5c8b9054-18a7-4ea4-b556-229992c255ac" />


***

## Diagrama de Despliegue 
### ¿Qué tipo de diagrama es?
Es un Diagrama de Despliegue (Deployment Diagram) del estándar UML.

Representa:
* Los servidores donde corre el sistema
* Los componentes que se ejecutan en cada nodo
* La comunicación entre ellos
* La infraestructura real en la que se despliega Fluxdata

### ¿Para qué se usa un diagrama de despliegue?
Te sirve para visualizar físicamente dónde corre cada parte del sistema:
* Qué va en frontend
* Qué va en backend
* Qué se guarda en la base de datos
* Cómo se comunican los módulos
* Qué servicios externos usa (como la DIAN)

En otras palabras: muestra la arquitectura real del sistema en producción.

Sirve para:
* Despliegues
* DevOps
* Documentación formal
* Auditorías de seguridad
* Entendimiento técnico del sistema
* Pruebas y monitoreo
* Planeación de escalabilidad

### ¿Cómo lo usamos en FluxData?
En tu sistema Fluxdata este diagrama explica:

Cómo se despliega el validador electrónico
* Frontend (Fluxdata-Panel) en un servidor web (NGINX)
* Backend (Fluxdata-Core) en un servidor Node.js
* Base de datos SQL separada

Cómo fluye un documento XML
1. Usuario sube un XML desde el navegador.
1. El frontend envía el archivo al backend.
1. Backend lo guarda temporalmente en uploads/.
1. Módulo XML lo parsea y valida.
1. Servicio de firma lo firma XAdES-EPES.
1. Conector DIAN lo envía y trae respuesta.
1. BD guarda factura, eventos, logs.
1. Frontend muestra el resultado.

Cómo se integran los servicios críticos
* Firma digital
* Conector DIAN
* Validación técnica
* Persistencia SQL
* Auditoría

Ayuda a configurar ambientes
* Producción
* Pruebas
* Habilitación DIAN
* Desarrollo local
<img width="1410" height="712" alt="drawio (1)" src="https://github.com/user-attachments/assets/6c757596-e1c1-45e7-8a84-c57d23e6198d" />


***

## Diagrama de flujo
### Tipo de diagrama
Diagrama de Flujo (Flowchart)

Es un diagrama usado para representar pasos secuenciales, decisiones y rutas alternativas dentro de un proceso.

### ¿Para qué se usa un diagrama de flujo? (RESUMIDO)
Un diagrama de flujo se usa para mostrar de forma visual y sencilla el paso a paso de un proceso.

En FluxData sirve para:
* Entender cómo se procesa un XML desde que el usuario lo sube.
* Identificar decisiones del sistema (si tiene CUFE, si es válido, etc.).
* Explicar la lógica del backend a desarrolladores, QA y auditores.
* Documentar el flujo operativo completo del sistema.

### ¿Cómo se utiliza este diagrama en FluxData?

En FluxData, el diagrama de flujo se utiliza para:
* Visualizar el proceso completo de validación de un XML desde que el usuario lo sube hasta que se guarda en la base de datos.
* Explicar el funcionamiento interno del backend sin necesidad de leer código.
* Documentar cómo se toman decisiones dentro del proceso (si el archivo es válido, si tiene CUFE, si es aceptado o rechazado).
* Alinear al equipo de desarrollo y QA, mostrando claramente el camino que sigue un documento.
* Detectar errores o cuellos de botella, porque el flujo deja ver dónde ocurren las validaciones y cálculos clave.

<img width="606" height="1209" alt="drawio (3)" src="https://github.com/user-attachments/assets/770c8359-ed19-458a-8b8f-960c1dbd3a1d" />
 
***

## Diagrama de Funcional

### ¿Qué tipo de diagrama es?
Es un Diagrama de Arquitectura Funcional

(mezcla de componentes + flujo de datos).

### ¿Para qué sirve en FluxData?
Sirve para mostrar:
* Cómo funciona FluxData internamente como VALIDADOR.
* Qué componentes intervienen (Front-end, API, Motor de validación, BD).
* Cómo fluye una factura desde que el emisor la carga hasta que recibe el resultado.
* Qué módulos aplican reglas DIAN (sin enviarlas).
* Cómo se organiza la aplicación para auditoría, documentación o certificación.

### ¿Cómo se implementa en FluxData?
En FluxData lo utilizas así:
1. Documentar el funcionamiento general del sistema sin necesidad de entrar en arquitectura o código.
1. Explicar de forma visual el recorrido del XML desde que el usuario lo sube hasta que se valida y almacena.
1. Mostrar qué módulos participan: Frontend (React), Backend (Node + Express) y la Base de Datos.
1. Aclarar el orden del proceso, ideal para desarrolladores que van a mantener o actualizar el sistema.
1. Acompañar la sección de Arquitectura, mostrando la lógica funcional del sistema.

<img width="681" height="786" alt="drawio (4)" src="https://github.com/user-attachments/assets/232e6805-7a23-4a9f-8e15-80520f46e561" />

***

## Diagrama de Clases

### ¿Qué tipo de diagrama es?

Es un Diagrama de Clases UML.

### ¿Para qué sirve?

Sirve para:
* Mostrar cómo se estructura la información de FluxData.
* Ver cómo se relacionan las entidades del sistema.
* Ayudar a los desarrolladores a entender qué tablas, objetos y campos existen.
* Ser base para:
  * Backend
  * Base de datos
  * APIs
  * Documentación técnica
  * Estimaciones de desarrollo

### ¿Cómo lo usamos dentro de FluxData?
En FluxData este diagrama se usa para:
* Planear módulos (recepción, firma, validación, gestión de empresas).
* Definir entidades del backend (models en PHP/Node/Python).
* Crear las tablas de la base de datos.
* Comunicar cómo interactúan Empresa → Documento → Evento → PDF → Trazabilidad.
* Ayudar al equipo a mantener coherencia y trazabilidad DIAN como validador tecnológico.

<img width="820" height="502" alt="drawio (5)" src="https://github.com/user-attachments/assets/6907e115-3316-41a1-8002-b5519edd728f" />


***

## Diagrama de Navegación del Sistema
<img width="1587" height="389" alt="Diagrama navegacion del sistema drawio" src="https://github.com/user-attachments/assets/c5202e32-cdcc-4347-9152-f901c4e02413" />

***

## Diagrama de componentes 

