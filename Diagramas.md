# Diagramas

## Diagrama Entidad Relación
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

### ¿Cómo lo usamos dentro de tu aplicación FACTA?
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
* La infraestructura real en la que se despliega FACTA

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

### ¿Cómo lo usamos en FACTA / FluxData?
En tu sistema FACTA este diagrama explica:

Cómo se despliega el validador electrónico
* Frontend (Facta-Panel) en un servidor web (NGINX)
* Backend (Facta-Core) en un servidor Node.js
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

## Diagrama de Implementación 
### ¿Qué tipo de diagrama es?
Este es un Diagrama de Implementación UML

(Implementation Diagram o Deployment Diagram simplificado).

Representa:
* Servidores
* Componentes ejecutados en cada servidor
* Conexiones entre ellos
* Bases de datos y almacenamiento

Es ideal para mostrar cómo se ejecuta físicamente el sistema y dónde vive cada módulo.

### ¿Para qué se usa el Diagrama de Implementación?

El diagrama de implementación sirve para mostrar cómo está desplegado físicamente FluxData, indicando en qué servidores está cada componente y cómo se comunican entre sí.

Se utiliza para:
* Visualizar la estructura real del sistema (frontend, backend, BD, almacenamiento).
* Entender cómo se ejecuta y cómo fluye la información.
* Facilitar el despliegue, mantenimiento y soporte técnico.
* Explicar la arquitectura a desarrolladores, QA y auditores.

En resumen: muestra dónde vive cada parte del sistema y cómo está conectado todo.

### ¿Para qué se usa en la aplicación?

El diagrama sirve para:

1. Explicar cómo está desplegado FluxData

Muestra que hay un frontend separado, un backend monolítico y una base de datos.

2. Mostrar los módulos internos del backend

Validador XML, procesamiento interno, ORM, manejo de archivos, etc.

3. Entender el flujo técnico

Frontend → Backend → Validaciones → BD → Almacenamiento.

4. Guiar:
* Nuevos desarrolladores
* Infraestructura/DevOps
* Equipos que hagan auditorías o revisen seguridad
* QA para pruebas sobre cada módulo

5. Es obligatorio en documentación técnica

para cualquier sistema que maneje documentos electrónicos o procesos DIAN.

<img width="760" height="590" alt="drawio (2)" src="https://github.com/user-attachments/assets/26544d61-2845-44e6-9165-9891774643e1" />


***

## Diagrama de Secuencia 
<img width="1011" height="620" alt="Diagrama de secuencia" src="https://github.com/user-attachments/assets/50cb4f8a-94d7-4074-8866-beae75ecb6df" />

***

## Diagrama de Clases
<img width="664" height="1043" alt="diagrama de clases" src="https://github.com/user-attachments/assets/1589766b-e0a9-49ad-8ec3-85032b52ea85" />

***

## Diagrama de Navegación del Sistema
<img width="1587" height="389" alt="Diagrama navegacion del sistema drawio" src="https://github.com/user-attachments/assets/c5202e32-cdcc-4347-9152-f901c4e02413" />

***

## Diagrama de Distribución
<img width="550" height="3300" alt="Diagrama de distribución" src="https://github.com/user-attachments/assets/9f14f91e-0805-40ef-b443-5d717fb1370c" />
