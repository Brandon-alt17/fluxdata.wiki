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
<img width="800" height="800" alt="Diagrama de despliegue" src="https://github.com/user-attachments/assets/d6f5cfd9-6973-46ae-959c-4147e0a535f1" />

***

## Diagrama de Implementación 
<img width="1200" height="700" alt="Diagrama de implementacion drawio (1)" src="https://github.com/user-attachments/assets/89ad907d-6e41-4312-a920-3369e6ab17f6" />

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
