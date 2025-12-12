# Diagramas

## Diagrama de base de datos 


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

