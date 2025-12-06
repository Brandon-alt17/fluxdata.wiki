 # Requisitos funcionales 
1.Inicio de Sesión: Los usuarios pueden iniciar sesión con su nombre de usuario y contraseña.

2.Validación de Credenciales: El sistema valida el nombre de usuario y la contraseña ingresados.

3.Bloqueo de cuenta: Después de 7 intentos fallidos de inicio de sesión, la cuenta se bloquea temporalmente.                        

4.Autenticación de Dos Factores: Opción en ajustes para habilitar la autenticación de dos factores.

5.Verificación de Correo Electrónico: Los usuarios deben verificar su correo electrónico al registrarse.

6.Control de Acceso: Los usuarios tienen acceso a diferentes funciones según su rol.

7.Formato de contraseña: La contraseña debe cumplir con criterios de complejidad (mayúsculas, minúsculas, números, caracteres especiales).
	
8.Captcha: Implementación de un CAPTCHA para prevenir accesos automatizados.

9.Registro de Actividades: El sistema registra las actividades de inicio de sesión y cierre de sesión.

10.Acceso Móvil: Los usuarios pueden iniciar sesión desde dispositivos móviles (Sistemas operativos Android desde Android 8.0 Oreo en adelante).

11.Página de Olvido de Contraseña: Una página dedicada para que los usuarios puedan recuperar su contraseña.

12.Visualización de contraseña: Opción para mostrar u ocultar la contraseña ingresada.

13.Política de Privacidad: Información sobre cómo se manejan los datos de inicio de sesión.

14.Acceso a Términos y Condiciones: Opción para leer y aceptar los términos de servicio durante el registro.

15.Redirección Post-Login: Los usuarios son redirigidos a su página de inicio o dashboard después de iniciar sesión.

16.Registro de Empresas: Debe permitir el registro de empresas con información detallada como nombre de la empresa, NIT, dirección fiscal, datos de contacto y contraseña segura (validando que se que exija una longitud mínima (ej. 8 caracteres, combinación de mayúsculas, minúsculas, números y caracteres especiales.).

17.Control de Accesos:Se implementarán los roles de administrador y usuario/ empresa.

18.Base de Datos Centralizada: El sistema debe contar con una base de datos segura y escalable que almacene la información de empresas, preparadas para integrarse posteriormente con el sistema de facturación electrónica.

19.Recordatorio de contraseñas débiles: Avisar a los usuarios cuando su contraseña no cumple con los requisitos de seguridad y sugerirles que la cambien (validando que se que exija una longitud mínima (ej. 8 caracteres), combinación de mayúsculas, minúsculas, números y caracteres especiales.)..

20.Protección contra ataques de replay: Implementar medidas para evitar que los atacantes reutilicen tokens de autenticación robados.

21.Auditoría de cambios de contraseña: Registrar todos los cambios de contraseña realizados por los usuarios para fines de seguridad.

22.Hacer contraseña: Permitir a los usuarios iniciar sesión utilizando una contraseña de al menos 8 caracteres, que incluyan letras mayúsculas, minúsculas, números y símbolos especiales (puntuación, símbolos matemáticos o lógicos, operadores lógicos, delimitadores o agrupadores y símbolos de moneda ).

23.Cerrar sesión inactividad:cerrar la sesión automáticamente después de 15 minutos de inactividad.

24.Permitir cierre de sesión manual: Permite al usuario cerrar sesión de forma manual a través de una opción visible en la interfaz, que termine la sesión activa en el servidor.

25.Permitir el acceso al aplicativo web desde dispositivos móviles.

26.Posibilidad de exportar la factura en formato PDF o XML.

27.Implementar mecanismos de respaldo automático de la base de datos para evitar pérdida de información.

28.Mostrar un historial de notificaciones pasadas para que los usuarios puedan consultar eventos anteriores o recordatorios.

29.Mostrar un mensaje de bienvenida personalizado que incluya el nombre del usuario.

30.Implementar una barra de búsqueda en la página de historial de facturas para localizar facturas de forma instantánea por medio del número de la factura.

31.Incluir un campo visible donde se muestre la fecha y hora exacta en que la factura fue validada o rechazada por la autoridad fiscal.

32.Incluir un historial detallado de los envíos de facturas electrónicas, con la fecha de envío, destinatario y respuesta de la autoridad tributaria.

33.Validación de Datos: El sistema debe validar que todos los campos obligatorios de una factura estén completos y sean correctos antes de su emisión.

34.Envío de Factura al Cliente: El sistema debe enviar automáticamente una copia de la factura en formato PDF y XML al cliente por correo electrónico.

35.Almacenamiento de Facturas Emitidas: El sistema debe almacenar todas las facturas emitidas por un período mínimo de 20 años para cumplir con la normativa local.
36.Historial de Facturas: El sistema debe ofrecer una vista detallada del historial de facturas, permitiendo búsquedas por fecha, cliente, rango de fechas.
37.Cada factura deberá contener el CUFE (Código Único de Factura Electrónica) generado a partir de los datos clave de la factura según lo exige la DIAN.

38.Generación de Factura Electrónica de Venta: El sistema debe permitir la validación de facturas electrónicas cumpliendo con el formato estándar de la DIAN (UBL 2.1), incluyendo todos los campos requeridos como CUFE, firma digital, QR, entre otros.

39.Emisión de Notas Crédito y Débito Electrónicas: El sistema debe permitir la validación de notas crédito y débito asociadas a facturas previamente emitidas, siguiendo el estándar UBL de la DIAN.

40.Generación de ApplicationResponse: El sistema debe validar acuses de recibo de documentos electrónicos por parte del adquirente.

41.Generación de AttachedDocument: El sistema debe validar el documento electrónico de respuesta que contenga eventos como acuse de recibo de mercancía, aceptación expresa, aceptación tácita o rechazo de la factura.

42.Gestión de Estados de Documentos: El sistema debe mostrar el estado de validación por parte de la DIAN (aceptado, rechazado, en proceso) y registrar los eventos relacionados.

43.Firma Digital: El sistema debe firmar electrónicamente los documentos usando certificados digitales válidos.

44.Código QR en Factura PDF: El sistema debe incluir en el PDF de la factura un código QR que permita consultar su validez en la DIAN.

45.Consulta de documentos electrónicos: El sistema debe permitir a los usuarios consultar y visualizar facturas y notas generadas, descargarlas en XML y PDF, y verificar su estado.

46.Almacenamiento de documentos electrónicos: El sistema debe almacenar los XML recibidos por el tiempo mínimo requerido (por ejemplo, 5 años), permitiendo su consulta.

47.Gestión de respuestas del adquirente: El sistema debe registrar y mostrar las respuestas del adquirente cuando se acepta o rechaza una factura.

48.Soporte de múltiples empresas: El sistema debe permitir la gestión de múltiples empresas emisoras dentro de la plataforma del intermediario.

49.Generación de reportes consolidados: El sistema debe permitir generar reportes agrupados por empresa, período, tipo de documento, etc.

50.Gestión de eventos electrónicos: El sistema debe permitir el registro y notificación de eventos como recepción de mercancía, aceptación/rechazo de factura, entre otros.

51.Control de secuencia de numeración: El sistema debe asegurar que las facturas sigan una numeración secuencial sin saltos ni duplicados.

52.Recepción de Facturas: El sistema debe permitir la recepción de facturas electrónicas emitidas   por terceros.

53.Generación de Reportes: El sistema debe permitir la generación de reportes detallados sobre las facturas emitidas, canceladas y recibidas.

54.Integración con ERP: El sistema debe poder integrarse con sistemas de gestión empresarial (ERP) para la sincronización de información.

55.Soporte para Notas de Crédito y Débito: El sistema debe permitir la emisión de notas de crédito y débito asociadas a facturas previas.

56.Incluir un botón dentro de la barra de tareas que permita acceder al historial de acciones relacionadas con la facturación, como emisión, cancelación o corrección de facturas, con detalles de fecha y hora.

57.El sistema debe permitir configurar los rangos de numeración autorizados por la DIAN, asociados a cada tipo de factura y punto de emisión.

58.El sistema debe permitir a la empresa emisora enviar una solicitud de cancelación a la DIAN para facturas ya validadas, y hacer seguimiento del estado de esa solicitud.

59.Gestionar automáticamente las firmas electrónicas para la validez legal de las facturas.

60.Permitir la búsqueda avanzada de facturas por criterios como fecha, rango de fechas o cliente.

61.Mostrar un área donde el usuario pueda ver alertas o mensajes sobre facturas pendientes, errores de envío o comunicaciones de la DIAN.

62.Mostrar un resumen numérico del total de facturas enviadas y recibidas por la DIAN.

63.Incluir un sistema de alertas para problemas técnicos, para notificar al usuario sobre cualquier problema técnico que impida el envío de facturas en tiempo real (Fallo de conexión con la DIAN, error en el XML, problemas con la firma digital, servidor caído o fuera de servicio, fallas en la base de datos o interrupciones en el servicio de autenticación).

64.Mostrar estadísticas clave, como el total facturado en el mes, el número de facturas emitidas, y el número de facturas pendientes.

65.Generación de Factura Electrónica en Formato XML: El sistema debe generar la factura en formato XML siguiendo el estándar definido por la autoridad fiscal local.

66.Firma Digital: El sistema debe incluir una firma digital en cada factura para garantizar su autenticidad e integridad (si es viable).

67.Notificación de Estado de Factura: El sistema debe notificar a los usuarios sobre el estado de las facturas (pendiente, validada, rechazada, etc.).

68.El sistema intermediario debe permitir la visualización o descarga de facturas validadas previamente, siempre que estas hayan sido almacenadas como respaldo por el sistema.

69.El administrador puede desbloquear manualmente una cuenta bloqueada.

---

# Requisitos de la interfaz externa o complementario

###  Requisitos de la interfaz de usuarios

* Diseño responsive: El sistema debe verse bien en celular, tablet y computadora. Se probará con distintas resoluciones.

* Modo claro/oscuro: Debe ofrecer un botón para cambiar entre modo claro y oscuro en la interfaz.

* Cumplimiento con WCAG: La interfaz debe ser accesible, con buen contraste y etiquetas claras. Se revisará con herramientas online.

### Requisitos de la interfaz de hardware

No aplican

### Requisitos de la interfaz de software

* Interoperabilidad establecida: El sistema debe poder integrarse exclusivamente con sistemas ERP, desde los cuales se recibirán los documentos electrónicos en formato XML mediante una API.

* Estandarización de información: Uso obligatorio del formato UBL 2.1 definido por la DIAN.

* Robustez del modelo de validación: Validaciones previas a enviar XML a la DIAN para reducir rechazos.

### Requisitos de la interfaz de comunicación

* Uso de HTTPS: El sistema debe utilizar protocolos seguros (HTTPS) para proteger la información transmitida.

---

# Requerimientos no funcionales con escenarios 
> ## Seguridad 


|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Proteger la información sensible de las empresas y garantizar la confidencialidad durante el proceso de validación. |
| Atributo de calidad | Seguridad |
| Requerimiento no funcional | Los datos importantes como documentos y contraseñas deben estar cifrados en todo momento (almacenados y enviados). Esto debe estar activo desde la primera versión y puede comprobarse revisando el código y los archivos. |
| Fuente | Arquitecto / Líder técnico |
| Estímulo | Acceso no autorizado o interceptación de información durante el uso del sistema. |
| Artefacto | Módulo de validación y base de datos del validador. |
| Entorno | Operación normal del sistema. |
| Respuesta | El sistema cifra automáticamente toda la información almacenada y transmitida. |
| Medición | 100% de los datos sensibles deben estar cifrados (AES-256 o equivalente) en reposo y en tránsito. |
<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Evitar vulnerabilidades que puedan comprometer la integridad del sistema validador y de los documentos procesados. |
| Atributo de calidad | Seguridad |
| Requerimiento no funcional | El sistema debe prevenir ataques como XSS y CSRF usando filtros de entrada y tokens de seguridad desde el inicio del desarrollo. Esto se valida con pruebas de seguridad. |
| Fuente | Líder de desarrollo / OWASP |
| Estímulo | Intento de ataque mediante inyección o manipulación del navegador. |
| Artefacto | Interfaz web y endpoints del validador. |
| Entorno | Operación normal con usuarios ingresando datos. |
| Respuesta | El sistema bloquea cualquier dato malicioso y valida tokens de seguridad en cada solicitud. |
| Medición | 0 vulnerabilidades críticas detectadas en pruebas OWASP. |
<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Garantizar que la información procesada por el validador no sea alterada mediante inyecciones SQL. |
| Atributo de calidad | Seguridad |
| Requerimiento no funcional | Se deben usar consultas seguras (parametrizadas o con ORM) desde el principio del proyecto. Esto se puede revisar en el código fuente. |
| Fuente | Estándares OWASP / equipo de desarrollo |
| Estímulo | Intento de inyección SQL o manipulación de consultas. |
| Artefacto | Módulos de acceso a datos del validador. |
| Entorno | Ejecución normal del sistema con consultas a la base de datos. |
| Respuesta | El sistema solo ejecuta consultas parametrizadas o generadas por ORM. |
| Medición | 100% de las consultas deben pasar revisión de seguridad (sin concatenación directa de parámetros). |
<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Garantizar la disponibilidad y recuperación de la información validada por el sistema. |
| Atributo de calidad | Seguridad |
| Requerimiento no funcional | Se deben hacer copias de seguridad automáticamente cada día. Se simulará con scripts o tareas programadas. |
| Fuente | Arquitectura / DevOps |
| Estímulo | Pérdida o daño de información por falla del sistema. |
| Artefacto | Base de datos del validador. |
| Entorno | Mantenimiento y operación diaria. |
| Respuesta | El sistema genera backups automáticos y verifica su integridad. |
| Medición | 1 backup exitoso por día, con verificación de integridad (checksum válido). |
<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Garantizar la autenticidad de los documentos validados y evitar falsificaciones. |
| Atributo de calidad | Seguridad |
| Requerimiento no funcional | Cada documento debe tener una firma y un código para verificar que es verdadero. Se validará con lectores QR. |
| Fuente | Lineamientos DIAN / líder técnico |
| Estímulo | Consulta o verificación de un documento validado. |
| Artefacto | Documentos electrónicos validados por el sistema. |
| Entorno | Operación del sistema y validación de documentos. |
| Respuesta | El sistema genera y valida códigos únicos (CUFE/Código QR) asociados al documento. |
| Medición | 100% de los documentos deben ser verificables mediante QR o CUFE sin error. |

> ## Capacidad de interacción
 
|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Permitir que los administradores gestionen parámetros críticos del validador sin intervención técnica. |
| Atributo de calidad | Capacidad de interacción |
| Requerimiento no funcional | El sistema debe permitir cambiar fácilmente cosas como rangos o certificados desde una interfaz. |
| Fuente | Administrador / Operaciones |
| Estímulo | Necesidad de actualizar certificados de firma o rangos autorizados para validación. |
| Artefacto | Panel de configuración del validador. |
| Entorno | Operación normal del sistema. |
| Respuesta | El sistema permite modificar y guardar cambios sin requerir acceso al servidor. |
| Medición | Las configuraciones deben actualizarse correctamente en menos de 5 segundos. |
<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Facilitar el seguimiento del estado y rendimiento del validador en tiempo real. |
| Atributo de calidad | Capacidad de interacción |
| Requerimiento no funcional | El sistema debe tener una pantalla que muestre número de errores, respuestas y documentos generados. |
| Fuente | Administrador / área operativa |
| Estímulo | Necesidad de revisar el comportamiento del sistema y detectar fallos o picos de carga. |
| Artefacto | Dashboard del validador. |
| Entorno | Operación normal con documentos siendo validados. |
| Respuesta | El sistema actualiza y muestra métricas en tiempo real. |
| Medición | La pantalla debe actualizar datos cada 5 segundos o menos. |

> ## Compatibilidad 

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Garantizar que el validador procese documentos electrónicos de acuerdo con los estándares exigidos por la DIAN. |
| Atributo de calidad | Compatibilidad |
| Requerimiento no funcional | El sistema debe seguir las reglas de la DIAN, incluyendo estructuras XML y validaciones. Se revisará con ejemplos reales. |
| Fuente | Lineamientos DIAN / Normativa UBL 2.1 |
| Estímulo | Recepción o validación de un documento electrónico con estructura definida por la DIAN. |
| Artefacto | Módulo de validación XML/UBL del sistema. |
| Entorno | Operación normal durante la validación de documentos enviados por las empresas. |
| Respuesta | El sistema valida correctamente la estructura, campos obligatorios y reglas técnicas definidas por la DIAN. |
| Medición | El 100% de los documentos deben pasar validaciones estructurales antes de enviarse o registrarse como válidos. |
<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Garantizar que el validador funcione correctamente para todos los usuarios sin importar el navegador utilizado. |
| Atributo de calidad | Compatibilidad |
| Requerimiento no funcional | Debe funcionar correctamente en los navegadores más usados: Chrome, Firefox, Edge y Safari. |
| Fuente | Necesidades del usuario / buenas prácticas de desarrollo web. |
| Estímulo | Un usuario accede al sistema desde distintos navegadores. |
| Artefacto | Interfaz web del validador y componentes frontend. |
| Entorno | Uso del sistema desde navegadores modernos en condiciones normales. |
| Respuesta | La interfaz se visualiza correctamente y todas las funcionalidades operan sin errores en cada navegador. |
| Medición | Debe funcionar con al menos el 98% de compatibilidad en Chrome, Firefox, Edge y Safari según pruebas de UX y QA. |

> ## Confiabilidad de Desempeño

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Garantizar trazabilidad completa de todas las validaciones y documentos procesados por el validador. |
| Atributo de calidad | Confiabilidad de desempeño |
| Requerimiento no funcional | El sistema debe registrar acciones importantes como crear, recibir y validar documentos. Estos registros deben activarse desde la primera versión y no deben poder editarse. |
| Fuente | Necesidades del negocio / cumplimiento normativo DIAN. |
| Estímulo | Se procesa un documento y se requiere consultar su historial. |
| Artefacto | Módulo de auditoría del validador. |
| Entorno | Operación normal del sistema. |
| Respuesta | Se genera un registro inalterable y detallado de la acción realizada. |
| Medición | 100% de las acciones clave deben registrarse y ser consultables. |
<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Ofrecer una experiencia eficiente durante la validación de documentos XML. |
| Atributo de calidad | Confiabilidad de desempeño |
| Requerimiento no funcional | El sistema debe responder en menos de 10 segundos en operaciones clave como validar un documento XML. |
| Fuente | Requisito de usuario / buenas prácticas de rendimiento. |
| Estímulo | El usuario solicita validar un documento. |
| Artefacto | Motor de validación y API del validador. |
| Entorno | Carga moderada, operación normal. |
| Respuesta | El sistema devuelve el resultado (aceptado/rechazado) en menos de 10 segundos. |
| Medición | 95% de las validaciones deben completarse en ≤10 segundos. |
<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Mantener continuidad operativa al comunicarse con la DIAN. |
| Atributo de calidad | Confiabilidad de desempeño |
| Requerimiento no funcional | Si algo falla (como la DIAN), el sistema debe intentar de nuevo automáticamente. |
| Fuente | Necesidades operativas frente a caídas de servicios externos. |
| Estímulo | Error al enviar un XML a la DIAN. |
| Artefacto | Módulo de comunicación con la DIAN. |
| Entorno | Fallo temporal del servicio externo. |
| Respuesta | El sistema reintenta automáticamente según la política definida. |
| Medición | Debe realizar al menos 3 reintentos automáticos con intervalos configurados. |
<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Evitar pérdida de documentos durante fallos externos. |
| Atributo de calidad | Confiabilidad de desempeño |
| Requerimiento no funcional | Debe haber un plan B cuando un servicio externo no funcione, como almacenar los documentos y enviarlos después. |
| Fuente | Necesidad de continuidad operativa. |
| Estímulo | Caída total de los servicios de la DIAN. |
| Artefacto | Sistema de cola y almacenamiento temporal. |
| Entorno | Falta de conexión o indisponibilidad de la DIAN. |
| Respuesta | El documento se almacena temporalmente y se envía automáticamente cuando vuelva el servicio. |
| Medición | 0 documentos perdidos durante fallos externos; 100% enviados cuando el servicio se restablece. |

<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Asegurar la trazabilidad de cada factura o documento desde su recepción hasta su validación. |
| Atributo de calidad | Confiabilidad de desempeño |
| Requerimiento no funcional | Desde la creación hasta la validación, cada documento debe dejar un registro automático. |
| Fuente | Normativa DIAN / necesidades de auditoría. |
| Estímulo | Solicitud de ver historial completo del documento. |
| Artefacto | Registro de auditoría y estados del documento. |
| Entorno | Operación normal. |
| Respuesta | Se muestra el historial completo del documento con fechas y eventos. |
| Medición | 100% de los eventos deben quedar documentados. |
<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Mantener el flujo de validación sin interrupciones aunque la DIAN esté caída. |
| Atributo de calidad | Confiabilidad de desempeño |
| Requerimiento no funcional | Si la DIAN no responde, el sistema debe guardar los documentos y enviarlos automáticamente cuando vuelva el servicio. |
| Fuente | Necesidades operativas del validador. |
| Estímulo | Timeout o error de conexión con la DIAN. |
| Artefacto | Cola de envío y almacenamiento resiliente. |
| Entorno | Indisponibilidad temporal de la DIAN. |
| Respuesta | El documento permanece en cola hasta que el servicio se reestablezca. |
| Medición | 100% de los documentos deben enviarse exitosamente una vez restablecido el servicio. |


> ## Escalabilidad

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Garantizar que el validador pueda manejar un aumento en la cantidad de documentos o empresas sin perder rendimiento. |
| Atributo de calidad | Escalabilidad |
| Requerimiento no funcional | La arquitectura debe permitir crecer si hay más usuarios o documentos. Esto se demostrará con una explicación o simulación sencilla. |
| Fuente | Necesidad operativa del proyecto. |
| Estímulo | Incremento en volumen de validaciones simultáneas. |
| Artefacto | Arquitectura del validador y módulos de procesamiento. |
| Entorno | Carga alta o crecimiento progresivo del sistema. |
| Respuesta | El sistema mantiene estabilidad y permite añadir capacidad sin rediseños completos. |
| Medición | El sistema debe soportar al menos un 50% más de carga sin fallas ni tiempos excesivos. |
<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Facilitar actualizaciones y correcciones sin afectar todo el sistema. |
| Atributo de calidad | Escalabilidad |
| Requerimiento no funcional | El sistema debe estar dividido por partes (módulos) con buena organización, permitiendo actualizar sin romper otras partes. |
| Fuente | Buenas prácticas de desarrollo. |
| Estímulo | Cambio o actualización en un módulo del validador. |
| Artefacto | Estructura de carpetas, componentes y módulos internos. |
| Entorno | Proceso de mantenimiento o mejora. |
| Respuesta | El cambio se integra sin afectar otros módulos. |
| Medición | 90% de modificaciones deben hacerse sin romper funcionalidades existentes. |
<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Asegurar que tanto usuarios como desarrolladores entiendan el funcionamiento del validador. |
| Atributo de calidad | Escalabilidad |
| Requerimiento no funcional | El proyecto debe tener manuales simples para usuarios y programadores, entregados en PDF o Markdown. |
| Fuente | Requisito académico y operativo. |
| Estímulo | Un usuario o programador requiere entender el sistema. |
| Artefacto | Manual de usuario y documentación técnica. |
| Entorno | Uso normal y procesos de aprendizaje. |
| Respuesta | La documentación explica claramente cómo utilizar o modificar el sistema. |
| Medición | 100% de las funciones principales deben estar documentadas. |
<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Mantener un historial confiable y ordenado del proyecto. |
| Atributo de calidad | Escalabilidad |
| Requerimiento no funcional | El código y documentos deben tener historial de cambios usando Git. Se entregará el repositorio. |
| Fuente | Metodologías de desarrollo y control académico. |
| Estímulo | Un cambio en el código o documentación. |
| Artefacto | Repositorio Git del validador. |
| Entorno | Proceso de desarrollo y mantenimiento. |
| Respuesta | Los cambios quedan registrados y pueden retrocederse si es necesario. |
| Medición | 100% de los cambios deben tener commits con mensajes descriptivos. |

<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Identificar fallas rápidamente para mejorar el sistema. |
| Atributo de calidad | Escalabilidad |
| Requerimiento no funcional | Los errores deben guardarse automáticamente para su revisión, desde el inicio del proyecto. |
| Fuente | Necesidad de depuración y mantenimiento. |
| Estímulo | Ocurre un error durante la validación o procesamiento. |
| Artefacto | Mecanismo de logging del validador. |
| Entorno | Operación normal o fallas inesperadas. |
| Respuesta | El error se registra con detalle. |
| Medición | 100% de los errores deben quedar registrados. |

<br>

|Elemento|Descripcion|
|--------|-----------|
| Objetivo de negocio | Facilitar análisis y diagnóstico del comportamiento del sistema. |
| Atributo de calidad | Escalabilidad |
| Requerimiento no funcional | Se deben guardar eventos importantes del sistema para analizarlos en caso de problema. Se usará una herramienta básica de registro. |
| Fuente | Necesidades operativas del sistema. |
| Estímulo | Se ejecuta una operación relevante (validación, firma, almacenamiento, etc.). |
| Artefacto | Sistema de auditoría y eventos. |
| Entorno | Operación normal y situaciones de error. |
| Respuesta | El evento se guarda con fecha, hora y detalle. |
| Medición | El 100% de los eventos críticos deben estar registrados. |


> ## Facilidad de uso

| Elemento | Descripción |
|----------|-------------|
| **Atributo de Calidad** | Facilidad de Uso |
| **Requerimiento No Funcional** | La interfaz del sistema debe ser intuitiva y fácil de navegar, permitiendo que un usuario sin conocimiento técnico previo pueda realizar las operaciones principales (registro, inicio de sesión, consulta de estados de los documentos electrónicos simulados) sin requerir capacitación especializada. |
| **Escenario de Calidad** | Navegación intuitiva para usuarios nuevos. |
| **Objetivo de Negocio** | Reducir la necesidad de soporte técnico y facilitar la adopción del sistema por parte de nuevos usuarios. |
| **Contexto Inicial** | Un usuario accede al sistema por primera vez desde un navegador. |
| **Estímulo** | El usuario intenta completar las funciones principales sin instrucciones. |
| **Respuesta del Sistema** | La interfaz guía al usuario con botones claros, formularios simples y mensajes comprensibles. |
| **Medidas de Aceptación** | El usuario puede completar tareas esenciales en menos de 3 minutos y sin más de 4 clics por flujo. |

