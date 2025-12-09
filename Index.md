# Introducción

En Colombia, la facturación electrónica es obligatoria para la mayoría de empresas, con el objetivo de modernizar los procesos tributarios, aumentar la transparencia y reducir la evasión fiscal. La DIAN establece lineamientos estrictos sobre el formato, validación y estructura de los documentos electrónicos.
Implementar facturación electrónica implica contar con una solución tecnológica que garantice cumplimiento normativo y facilite la gestión de documentos. En este proyecto presentamos un sistema que actúa como validador, procesando documentos enviados por las empresas antes de ser remitidos a la DIAN, asegurando que cumplan las reglas técnicas y estructurales vigentes.
Este documento describe el alcance, valor del producto, público objetivo y los actores involucrados en la operación de un validador de facturación electrónica.


***

# Alcance del Producto

### Cumplimiento normativo garantizado:
Valida que las facturas electrónicas y documentos enviados cumplan con los estándares técnicos exigidos por la DIAN (XML UBL 2.1, reglas de negocio, esquemas XSD y validaciones semánticas).

### Automatización del proceso de validación:
El sistema recibe documentos XML generados por la empresa y ejecuta validaciones automáticas antes de permitir su envío hacia la DIAN.

### Enfoque especializado en el sector secundario:
Optimizado para empresas industriales o manufactureras que requieren control estricto sobre la integridad de sus documentos.

### Cobertura sectorial restringida:
Aplicable exclusivamente a empresas del sector secundario en esta fase.

### Alcance geográfico nacional:
Su operación se limita al territorio colombiano.

### Soporte limitado de formatos:
Se manejan únicamente documentos XML que sigan el estándar UBL 2.1.

### Funciones NO contempladas:
No incluye: contingencias, rechazo del adquirente, eventos posteriores, documentos de exportación, anticipos, documentos soporte, notas internacionales, notificaciones, interoperabilidad con proveedores tecnológicos, ni validación de recepción.
 Solo se implementa el flujo básico: recepción → validación estructural → validación de negocio → firma digital simulada → generación de CUFE → respuesta simulada DIAN.
El sistema no actúa como intermediario y no genera facturas; únicamente valida las enviadas por la empresa.


***

# Valor del Producto
El sistema permite asegurar que los XML enviados por las empresas sean válidos antes de enviarlos a la DIAN, evitando rechazos, reprocesos y sanciones.
 Aumenta la trazabilidad y reduce errores en la elaboración de facturas electrónicas, ofreciendo reportes y control sobre el estado de cada documento.

***

# Público Objetivo
### Pequeñas y medianas empresas (PyMEs)
Que generen facturas electrónicas y requieran asegurar que sus documentos cumplan la norma.

### Contadores y asesores fiscales
Que necesitan verificar la validez técnica de las facturas de sus clientes.

### Sector económico: secundario
Enfocado en empresas industriales que requieren control interno y validación previa antes del envío a la DIAN.

***

# Uso Previsto
El sistema está diseñado para empresas emisoras que elaboran sus facturas electrónicas mediante un ERP o mediante carga manual de XML.
 Permite:
* Validación estructural y de reglas de negocio
* Firma digital simulada
* Generación de CUFE
* Gestión de XML, ApplicationResponse y PDF

El sistema permite carga manual o automática, y está orientado al sector secundario.
 No contempla la operación de empresas sin capacidad de generar XML.

***

# Descripción General
FluxData será una aplicación web que simula el funcionamiento de un validador de documentos electrónicos previo al envío a la DIAN.

El sistema trabaja con XML UBL 2.1 generados por la empresa y no interviene en la creación de la factura, únicamente en su validación.

El sistema realizará:
* Validación estructural con XSD DIAN
* Validación lógica y de reglas de negocio
* Firma digital simulada
* Generación de CUFE
* ApplicationResponse de respuesta
* Representación gráfica (PDF + QR)
* Registro y trazabilidad
* Panel administrativo de consulta

***

# Objetivos del Negocio
### Objetivo principal

Diseñar e implementar una aplicación web que simule un validador de facturas electrónicas, asegurando cumplimiento de estructura, reglas de negocio, firma digital y CUFE, previo al envío a la DIAN.

### Objetivos específicos
* Recibir documentos XML mediante API o carga manual.
* Validar estructura y contenido según lineamientos DIAN.
* Aplicar firma digital simulada.
* Generar CUFE.
* Emitir ApplicationResponse simulando respuesta DIAN.
* Permitir gestión, consulta y reportes de documentos validados.


# Características del Producto
* Aplicativo web cliente-servidor accesible vía navegador.
* Recepción de documentos XML vía API o carga manual.
* Validación estructural UBL + XSD.
* Validación de reglas de negocio DIAN.
* Firma digital simulada.
* Comunicación simulada con DIAN.
* Generación de ApplicationResponse.
* Gestión de empresas, documentos y usuarios.
* Visualización de XML y PDF.
* Panel de reportes y estadísticas.
* Autenticación por token.
* Registro detallado de eventos.


***

# Restricciones
### Legales
* Uso obligatorio de XML UBL 2.1.
* Validación de numeración autorizada DIAN.
* Conservación de documentos (simulada).
### Técnicas
* Requiere certificado digital (.pfx / .pem / .key).
* Conexión estable a internet.
* Cambios normativos pueden afectar la operación.
### Operativas
* Dependencia de certificados digitales y especificaciones DIAN.


***


# Involucrados
### Administrador del sistema:
Gestiona empresas, usuarios, documentos y validaciones.

### Empresa emisora:
Genera el XML y lo envía para validación.

### Sistema ERP o generador de XML:
Produce los documentos en formato UBL 2.1.

### DIAN (simulada):
Responde validaciones técnicas simuladas.

### Desarrollador del sistema:
Implementa y mantiene FluxData como validador.

