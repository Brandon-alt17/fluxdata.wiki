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

***

## Diagrama de Funcional

***

## Diagrama de Clases
<img width="664" height="1043" alt="diagrama de clases" src="https://github.com/user-attachments/assets/1589766b-e0a9-49ad-8ec3-85032b52ea85" />

***

## Diagrama de Navegación del Sistema
<img width="1587" height="389" alt="Diagrama navegacion del sistema drawio" src="https://github.com/user-attachments/assets/c5202e32-cdcc-4347-9152-f901c4e02413" />

***

## Diagrama de componentes 

