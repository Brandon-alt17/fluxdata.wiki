# Preguntas frecuentes

### ¿Qué es FluxData como validador?

FluxData es un sistema que recibe facturas electrónicas en formato XML enviadas por empresas o ERPs y realiza una validación técnica y estructural del documento antes de que el emisor lo use o lo envíe a otros sistemas.
No firma, no envía a la DIAN y no actúa como intermediario tecnológico.

### ¿FluxData genera el XML de la factura?

No.

El XML lo genera la empresa emisora o su ERP.
FluxData solo lo:
1. Recibe
1. Analiza
1. Valida
1. Retorna resultado de validación

### ¿El validador firma digitalmente el XML?

No.

La firma digital del XML es responsabilidad del emisor o del ERP, no del validador.

### ¿FluxData genera el CUFE?

No genera CUFE oficial.
Pero:
* Si el XML trae el CUFE → FluxData lo valida.
* Si el XML no trae CUFE → FluxData puede generar uno simulado solo para pruebas, no válido ante la DIAN.

### ¿Se puede generar el PDF con código QR?

Sí, se puede.
Pero es un PDF representativo, NO un documento oficial.
El QR se genera basado en:
* El CUFE que viene en el XML, o
* un CUFE simulado con aviso “No válido ante DIAN” (solo en pruebas)

### ¿FluxData almacena los XML?

Es configurable.
Como validador, no está obligado a guardar documentos por 5 años.
Se pueden guardar por:
* 30 días
* 60 días
* 90 días
* O eliminarse automáticamente

### ¿Qué datos necesita FluxData para registrar una empresa?

Lo mínimo necesario:
* NIT
* Razón Social
* Nombre del Responsable
* Correo Técnico
* Token de acceso generado
* Datos del ERP (opcional si hay integración)
* IPs permitidas
* Entorno (pruebas o producción interna)

### ¿FluxData se integra con la DIAN?

No.

FluxData solo valida documentos.
El envío a la DIAN lo hace el ERP o el sistema del emisor.

### ¿Una empresa sin ERP puede usar FluxData?

Sí.

Puede:
* Subir el XML manualmente
* Usar una pantalla de “Generación manual de factura” dentro de FluxData
* Validar sus documentos sin necesidad de integraciones

### ¿Qué tipo de validaciones realiza FluxData?

Incluye:
* Validación técnica (estructura, tags, schema DIAN)
* Validación aritmética (totales, impuestos, operaciones)
* Detección de documentos duplicados
* Validación de CUFE
* Validación de firma XML
* Validación XSD
* Reglas del Anexo Técnico (versión configurable)

### ¿Qué pasa si un XML es inválido?

FluxData devuelve:
* Código del error
* Descripción
* Posible causa
* Línea exacta del XML donde ocurre
* Recomendación técnica

También genera:
* Historial de errores
* Reportes para auditoría
* Posibilidad de reenviar documento corregido

### ¿El validador altera el XML?

Jamás.

El XML original permanece intacto.
FluxData únicamente lo lee y lo valida.

### ¿Cuáles son las medidas de seguridad del sistema?

Incluye:
* Token de acceso por empresa
* HTTPS obligatorio
* IPs permitidas
* Logs para auditoría
* Validación anti-XXE
* Encriptación en reposo
* Firewall de API
* Protección contra DDoS y fuerza bruta
* Expiración de sesiones 
* Autenticación con 2FA para administradores

### ¿El validador reemplaza a un proveedor tecnológico?

No.

Un proveedor tecnológico:
* Firma digitalmente
* Envía a la DIAN
* Genera CUFE
* Hace transporte oficial de documentos
* Certifica operación

FluxData solo hace la parte de validación previa.

### ¿Es obligatorio que los clientes usen el PDF generado por FluxData?

No.

Pueden:
* Usar el PDF de su ERP
* Usar el PDF de FluxData
* Usar ambos

El objetivo del PDF de FluxData es ofrecer una representación visual rápida y estandarizada del XML.

### ¿FluxData soporta otros documentos además de facturas?

Sí, si el emisor lo habilita:
* Notas crédito
* Notas débito
* Documentos soporte (opcional)
* Documentos de exportación (opcional)

### ¿Qué pasa si una empresa pierde su token?

El sistema:
* Permite generar uno nuevo
* Invalida el anterior automáticamente
* Envía notificación al correo técnico del cliente

### ¿Qué pasa si una empresa envía demasiadas solicitudes por minuto?

FluxData activa:
* Rate limiting
* Protección anti-DDoS
* Bloqueo temporal del token
* Notificación automática a soporte

### ¿FluxData puede integrarse con varios ERPs?

Sí, cada empresa puede configurar:
* ERP principal
* ERP alterno
* Integración por API
* Carga manual de XML

### ¿FluxData puede detectar fraudes o alteraciones?

Sí:
* Revisión de firma digital alterada
* Hash del XML duplicado
* Campos críticos modificados
* CUFE inconsistente
* Validación contra schema DIAN