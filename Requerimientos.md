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
