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
|Objetivo de negocio|Proteger los datos sensibles de los usuarios para garantizar la confianza y cumplimiento de normativas de protección de datos, contribuyendo a la retención de clientes y cumplimiento legal.|
|Atributo de calidad|Seguridad|
|Requerimiento no funcional|Los datos importantes como documentos y contraseñas deben estar cifrados en todo momento (almacenados y enviados). Esto debe estar activo desde la primera versión y puede comprobarse revisando el código y los archivos.|
|Fuente|Usuario malicioso o atacante externo|
|Estimulo|Intento de acceso no autorizado a los datos almacenados o interceptación durante la transmisión.|
|Artefacto|Base de datos del sistema y canal de comunicación|
|Entorno|Operación normal del sistema|
|Respuesta|Los datos permanecen cifrados, no son legibles para terceros no autorizados, ni durante su almacenamiento ni durante la transmisión.|
|Medicion|100% de los datos sensibles están cifrados en reposo y en tránsito, verificable mediante revisión de código, auditorías de archivos y pruebas de penetración.|
<br>

|Elemento|Descripcion|
|--------|-----------|
|Objetivo de negocio| Garantizar la integridad de la aplicación web y proteger a los usuarios frente a ataques, fortaleciendo la reputación del sistema y reduciendo el riesgo de incidentes de seguridad que afecten la confianza de los clientes.|
|Atributo de calidad|Seguridad|
|Requerimiento no funcional|El sistema debe prevenir ataques como XSS y CSRF usando filtros de entrada y tokens de seguridad desde el inicio del desarrollo. Esto se valida con pruebas de seguridad.|
|Fuente|Usuario malicioso|
|Estimulo| El atacante intenta inyectar scripts maliciosos o realizar acciones fraudulentas mediante solicitudes forjadas.|
|Artefacto| Interfaz web del sistema|
|Entorno|Operación normal de la aplicacion|
|Respuesta|El sistema bloquea las entradas maliciosas mediante filtros y rechaza solicitudes sin el token válido de seguridad.|
|Medicion|100% de las pruebas de seguridad sobre XSS y CSRF superadas, sin vulnerabilidades detectadas en los reportes de pruebas de penetración y herramientas de análisis de seguridad.|
<br>

|Elemento|Descripcion|
|--------|-----------|
|Objetivo de negocio| Proteger la base de datos contra ataques de inyección SQL, garantizando la integridad de la información y el correcto funcionamiento del sistema para evitar daños a la imagen corporativa y sanciones regulatorias.|
|Atributo de calidad|Seguridad|
|Requerimiento no funcional|Se deben usar consultas seguras (parametrizadas o con ORM) desde el principio del proyecto. Esto se puede revisar en el código fuente.|
|Fuente|Usuario malicioso|
|Estimulo| El atacante envía datos manipulados con el objetivo de alterar las consultas SQL.|
|Artefacto| Módulo de acceso a datos (consultas SQL / ORM).|
|Entorno|Operación normal del sistema.|
|Respuesta|El sistema ejecuta solo consultas seguras (parametrizadas o gestionadas por ORM), por lo que los intentos de inyección SQL no surten efecto.|
|Medicion|100% de las consultas revisadas en el código fuente son seguras; las herramientas de análisis estático no detectan riesgos de inyección SQL.|
<br>

|Elemento|Descripcion|
|--------|-----------|
|Objetivo de negocio| Garantizar la disponibilidad y recuperación de la información ante posibles fallos o incidentes, reduciendo el riesgo de pérdida de datos y asegurando la continuidad del servicio.|
|Atributo de calidad|Seguridad|
|Requerimiento no funcional|Se deben hacer copias de seguridad automáticamente cada día. Se simulará con scripts o tareas programadas.|
|Fuente|Fallo del sistema o incidente que provoca pérdida de información (por 	ejemplo: error humano, fallo de hardware, ataque de ransomware).|
|Estimulo| Se produce un evento que ocasiona pérdida parcial o total de datos.|
|Artefacto| Base de datos y archivos del sistema.|
|Entorno|Operación normal del sistema.|
|Respuesta|El sistema genera y almacena una copia de seguridad completa automáticamente cada día mediante scripts o tareas programadas, lo que permite recuperar la información en caso de fallo.|
|Medicion|100% de los días hay una copia de seguridad generada y almacenada de forma correcta, validada por revisión de los archivos de respaldo o registros de los scripts.|
<br>

|Elemento|Descripcion|
|--------|-----------|
|Objetivo de negocio| Garantizar la autenticidad y la integridad de los documentos generados por el sistema, fortaleciendo la confianza de los usuarios y evitando fraudes o alteraciones.|
|Atributo de calidad|Seguridad|
|Requerimiento no funcional|Cada documento debe tener una firma y un código para verificar que es verdadero. Se validará con lectores QR.|
|Fuente|Usuario o entidad que necesita comprobar la validez del documento.|
|Estimulo| Se presenta un documento para validación, o se intenta falsificar uno para hacerlo pasar como oficial.|
|Artefacto| Documento emitido por el sistema|
|Entorno|Uso normal del sistema por parte de usuarios internos y externos.|
|Respuesta| El documento contiene una firma digital y un código único (ej. QR) que permite validar su autenticidad accediendo al sistema o escaneando el código.|
|Medicion|100% de los documentos generados incluyen firma y código; el sistema puede verificar su autenticidad correctamente mediante el lector QR o búsqueda por código.|

> ## Capacidad de interacción
 
|Elemento|Descripcion|
|--------|-----------|
|Objetivo de negocio| Facilitar la administración y configuración del sistema por parte de usuarios autorizados, reduciendo tiempos operativos y disminuyendo errores técnicos.|
|Atributo de calidad|Capacidad de interacción|
|Requerimiento no funcional|El sistema debe permitir cambiar fácilmente cosas como rangos o certificados desde una interfaz.|
|Fuente|Administrador del sistema o personal autorizado|
|Estimulo| El administrador desea actualizar un rango de acceso o subir un nuevo certificado digital al sistema.|
|Artefacto| Interfaz administrativa del sistema|
|Entorno|Operación normal del sistema, en modo de configuración|
|Respuesta| El sistema proporciona una interfaz clara, accesible y segura donde se pueden modificar estos valores sin necesidad de intervención técnica o manipulación directa de archivos internos.|
|Medicion|El 100% de los cambios de rangos o certificados pueden realizarse desde la interfaz sin editar el código ni bases de datos; tiempo promedio de configuración 2 minutos; pruebas de usabilidad superadas.|
<br>

|Elemento|Descripcion|
|--------|-----------|
|Objetivo de negocio| Mejorar la supervisión del sistema para facilitar la toma de decisiones, detección de fallos y control operativo, permitiendo a los responsables reaccionar a tiempo ante problemas o comportamientos inusuales.|
|Atributo de calidad|Capacidad de interacción|
|Requerimiento no funcional|El sistema debe tener una pantalla que muestre número de errores, respuestas y documentos generados.|
|Fuente|Administrador del sistema o usuario encargado del monitoreo|
|Estimulo| El administrador desea verificar el estado operativo del sistema mediante indicadores clave.|
|Artefacto| Pantalla de monitoreo|
|Entorno|Operación normal del sistema|
|Respuesta|  El sistema presenta en una sola vista los siguientes datos actualizados: cantidad de errores detectados, número de respuestas procesadas, y cantidad de documentos generados.|
|Medicion|El 100% de los datos clave visibles desde la interfaz; se actualizan en tiempo real o cada cierto intervalo definido; el acceso a la pantalla requiere menos de 3 clics desde el inicio; usuarios reportan alta claridad en pruebas de usabilidad.|

> ## Compatibilidad 

|Elemento|Descripcion|
|--------|-----------|
|Objetivo de negocio| Cumplir con los requisitos técnicos y legales exigidos por la DIAN, evitando rechazos de documentos, sanciones y garantizando la validez jurídica de la información enviada.|
|Atributo de calidad|Compatibilidad|
|Requerimiento no funcional|El sistema debe seguir las reglas de la DIAN, incluyendo estructuras XML y validaciones. Se revisará con ejemplos reales.|
|Fuente|DIAN|
|Estimulo| Se genera y transmite un documento electrónico|
|Artefacto|Generador de XML y módulo de validación DIAN|
|Entorno|Operación normal, en ambiente de producción y pruebas   certificadas|
|Respuesta|  El sistema genera archivos XML que cumplen 100% con el estándar técnico de la DIAN (estructura, etiquetas, secuencia, firma digital, esquema XSD) y supera las validaciones sin errores.|
|Medicion|100% de los archivos XML enviados pasan las validaciones oficiales; se puede demostrar la conformidad con ejemplos reales aprobados por la DIAN y registros de respuesta exitosa (status "Document received and accepted").|
<br>

|Elemento|Descripcion|
|--------|-----------|
|Objetivo de negocio| Mejorar la supervisión del sistema para facilitar la toma de decisiones, detección de fallos y control operativo, permitiendo a los responsables reaccionar a tiempo ante problemas o comportamientos inusuales.|
|Atributo de calidad|Compatibilidad|
|Requerimiento no funcional|Debe funcionar correctamente en los navegadores más usados: Chrome, Firefox, Edge y Safari.|
|Fuente|Usuario final con diferentes navegadores|
|Estimulo| El usuario accede al sistema desde uno de los navegadores mencionados.|
|Artefacto|Interfaz web del sistema |
|Entorno|Uso normal del sistema desde distintos navegadores actualizados|
|Respuesta|  La interfaz y funcionalidades del sistema se cargan correctamente, sin errores visuales o funcionales en ninguno de los navegadores especificados.|
|Medicion|100% de las funciones clave son accesibles y operativas en Chrome, Firefox, Edge y Safari; pruebas de compatibilidad superadas con herramientas como BrowserStack o pruebas manuales.|

> ## Confiabilidad de Desempeño


