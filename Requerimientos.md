 # Requisitos Funcionales
1. Inicio de Sesión: Los usuarios pueden iniciar sesión con su nombre de usuario y contraseña.
1. Validación de Credenciales: El sistema valida el nombre de usuario y la contraseña ingresados.
1. Bloqueo de cuenta: Después de 7 intentos fallidos de inicio de sesión, la cuenta se bloquea temporalmente.
1. Autenticación de Dos Factores: Opción en ajustes para habilitar la autenticación de dos factores.
1. Verificación de Correo Electrónico: Los usuarios deben verificar su correo electrónico al registrarse.
1. Control de Acceso: Los usuarios tienen acceso a diferentes funciones según su rol.
1. Formato de contraseña: La contraseña debe cumplir con criterios de complejidad (mayúsculas, minúsculas, números, caracteres especiales).
1. Captcha: Implementación de un CAPTCHA para prevenir accesos automatizados.
1. Registro de Actividades: El sistema registra las actividades de inicio de sesión y cierre de sesión.
1. Acceso Móvil: Los usuarios pueden iniciar sesión desde dispositivos móviles (Android 8.0 Oreo en adelante).
1. Página de Olvido de Contraseña: Página dedicada para recuperar la contraseña.
1. Visualización de contraseña: Opción para mostrar u ocultar la contraseña ingresada.
1. Política de Privacidad: Información sobre cómo se manejan los datos de inicio de sesión.
1. Acceso a Términos y Condiciones: Opción para leer y aceptar los términos durante el registro.
1. Redirección Post-Login: Redirección al dashboard después de iniciar sesión.
1. Registro de Empresas: Registro de empresas con nombre, NIT, dirección fiscal, contacto y contraseña segura.
1. Control de Accesos (Roles): Roles de administrador y usuario/empresa.
1. Base de Datos Centralizada: Base de datos segura, escalable e integrada al sistema de facturación.
1. Recordatorio de contraseñas débiles: Aviso y sugerencia de cambio cuando no cumplen requisitos.
1. Protección contra ataques de replay: Medidas para evitar reutilización de tokens robados.
1. Auditoría de cambios de contraseña: Registro de cambios de contraseña por seguridad.
1. Hacer contraseña: Contraseñas mínimo de 8 caracteres con combinaciones seguras.
1. Cerrar sesión por inactividad: Cierre automático tras 15 minutos sin uso.
1. Cierre de sesión manual: Opción visible para cerrar sesión manualmente.
1. Acceso desde móviles: Permitir acceso al aplicativo web desde dispositivos móviles.
1. Exportación de Facturas: Posibilidad de exportar facturas en PDF o XML.
1. Respaldo Automático: Mecanismos automáticos de respaldo de base de datos.
1. Historial de notificaciones: Mostrar notificaciones pasadas.
1. Mensaje de bienvenida: Mensaje personalizado con el nombre del usuario.
1. Barra de búsqueda de facturas: Buscar facturas por número de forma instantánea.
1. Fecha y hora de validación: Mostrar fecha/hora exacta de validación o rechazo de la factura.
1. Historial de envíos: Detallar fecha, destinatario y respuesta de la autoridad tributaria.
1. Validación de datos de factura: Validar campos obligatorios antes de emitir una factura.
1. Envío automático al cliente: Envío automático de factura PDF/XML al correo del cliente.
1. Almacenamiento por 20 años: Guardar facturas emitidas por mínimo 20 años.
1. Historial de facturas: Búsquedas por fecha, cliente, rango de fechas.
1. CUFE en la factura: Cada factura incluye CUFE generado según DIAN.
1. Generación de Factura Electrónica: Validación con formato DIAN UBL 2.1, incluyendo firma, QR, etc.
1. Notas Crédito/Débito: Validación de notas crédito y débito asociadas a facturas UBL DIAN.
1. ApplicationResponse: Validar acuses de recibo de documentos electrónicos.
1. AttachedDocument: Validar documentos electrónicos de eventos: acuse, aceptación, rechazo.
1. Estados DIAN: Mostrar estados DIAN (aceptado, rechazado, proceso) y sus eventos.
1. Firma Digital: Firmar electrónicamente documentos con certificados válidos.
1. Código QR en Factura PDF: Incluir QR para consultar validez en DIAN.
1. Consulta de documentos: Consultar, visualizar y descargar XML/PDF de facturas/notas.
1. Almacenamiento de XML recibidos: Guardarlos mínimo 5 años para consulta.
1. Gestión del adquirente: Registrar y mostrar respuestas del adquirente (acepta/rechaza).
1. Múltiples empresas: Gestionar varias empresas emisoras en la plataforma.
1. Reportes consolidados: Agrupados por empresa, período, tipo de documento.
1. Eventos electrónicos: Registrar notificaciones de recepción, aceptación, rechazo, etc.
1. Numeración secuencial: Controlar numeración sin saltos ni duplicados.
1. Recepción de facturas: Recibir facturas electrónicas de terceros.
1. Reportes detallados: Facturas emitidas, canceladas y recibidas.
1. Integración con ERP: Sincronizar información con sistemas ERP.
1. Soporte notas crédito/débito: Emisión de notas asociadas a facturas previas.
1. Botón historial de acciones: Detalles de emisión, corrección o cancelación de facturas.
1. Rangos de numeración DIAN: Configurar rangos autorizados por tipo y punto de emisión.
1. Solicitud de cancelación: Enviar y monitorear solicitudes de cancelación ante la DIAN.
1. Gestión automática de firmas: Automatizar firmas electrónicas para validez legal.
1. Búsqueda avanzada: Buscar por fecha, rango de fechas o cliente.
1. Área de alertas: Mostrar alertas sobre pendientes, errores o comunicaciones DIAN.
1. Resumen numérico: Resumen del total de facturas enviadas y recibidas.
1. Alertas técnicas: Notificaciones de fallos técnicos (conexión DIAN, XML, firma, servidor).
1. Estadísticas clave: Total facturado, facturas emitidas, pendientes, etc.
1. Generación XML estándar: Generar factura en XML según autoridad local.
1. Firma digital en XML: Incluir firma digital para integridad y autenticidad.
1. Notificación de estado: Notificar estados de factura (pendiente, validada, rechazada).
1. Visualización/Descarga: Permitir ver o descargar facturas validadas almacenadas.
1. Desbloqueo manual: El administrador puede desbloquear cuentas bloqueadas.


---

# Requisitos de la Interfaz Externa o Complementario

### Requisitos de la Interfaz de Usuario
Diseño responsive
El sistema debe verse correctamente en dispositivos móviles, tablets y computadores.
 Debe adaptarse a distintas resoluciones de pantalla para garantizar una experiencia uniforme al usuario final.
Cumplimiento con WCAG
La interfaz debe ser accesible siguiendo las pautas WCAG, incluyendo:
* Contrastes adecuados
* Etiquetas claras
* Navegación accesible

 Este cumplimiento se verificará mediante herramientas online de validación.


### Requisitos de la Interfaz de Hardware
No aplican

El sistema no requiere hardware especializado, por lo que no se establecen requisitos específicos en esta categoría.


#  Requisitos de la Interfaz de Software
### Recepción estructurada de XML
El sistema debe permitir que las empresas emisoras carguen manualmente los documentos electrónicos en formato XML a través de una interfaz del sistema.
El validador no genera XML; únicamente recibe los archivos cargados por el usuario, los procesa y los valida conforme a los estándares de la DIAN.
### Estandarización de información (UBL 2.1 - DIAN)
Los XML recibidos deben estar obligatoriamente formateados bajo el estándar UBL 2.1 definido por la DIAN, asegurando uniformidad y compatibilidad.
### Robustez del modelo de validación
El sistema debe aplicar validaciones sintácticas y técnicas al XML cargado por la empresa, verificando su estructura, campos obligatorios y formato según los estándares de la DIAN.
Una vez realizadas las validaciones, el sistema debe devolver el resultado (aprobado o con errores) a la empresa emisora, sin realizar ningún envío a la DIAN.

# Requisitos de la Interfaz de Comunicación
### Uso de HTTPS
Toda comunicación del sistema debe realizarse mediante el protocolo seguro HTTPS, garantizando la protección de los datos transmitidos y evitando intercepción no autorizada.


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

