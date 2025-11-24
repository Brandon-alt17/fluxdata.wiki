# 1. Introducción

En Colombia, la facturación electrónica se ha convertido en un requisito obligatorio para un gran número de empresas, impulsado por la necesidad de modernizar los procesos tributarios, aumentar la transparencia y reducir la evasión fiscal. La Dirección de Impuestos y Aduanas Nacionales (DIAN) ha establecido un marco normativo estricto que define los formatos, plazos y condiciones técnicas para la emisión y validación de estos documentos.

Implementar un sistema de facturación electrónica no solo garantiza el cumplimiento legal, sino que también optimiza la gestión financiera de las empresas, reduce costos operativos y mejora la eficiencia en los procesos de venta y contabilidad. Sin embargo, este proceso requiere una solución tecnológica robusta, capaz de integrarse con los sistemas empresariales existentes y adaptarse a los constantes cambios regulatorios.

En este contexto, presentamos un proyecto detallado que abarca desde el alcance y valor del producto hasta las restricciones y actores involucrados, con el fin de proporcionar una guía clara y completa para la adopción exitosa de la facturación electrónica en Colombia.

---

# 1.1 Alcance del Producto

**Cumplimiento normativo garantizado:**  
Asegura que las facturas electrónicas y demás documentos cumplan con los estándares técnicos y legales exigidos por la DIAN (como el formato XML UBL 2.1).

**Automatización del proceso de facturación:**  
Permite la generación, firma electrónica y envío de documentos de manera automatizada, reduciendo errores y tiempos de procesamiento.

**Enfoque especializado en el sector secundario:**  
Ofrece una solución optimizada para industrias manufactureras e industriales, atendiendo necesidades particulares del sector.

**Cobertura sectorial restringida:**  
En esta fase, el sistema está orientado solo a empresas del sector secundario.

**Alcance geográfico nacional:**  
Disponible únicamente para operaciones dentro del territorio colombiano.

**Soporte limitado de formatos:**  
El sistema solo maneja y procesa documentos XML.

**Funciones NO contempladas:**  
No incluye: facturación en contingencia, rechazo del adquirente, acuses de recibo, documentos exclusivos para recepción, documentos de exportación, anticipos, documentos soporte, notas internacionales, ítems con impuestos diferenciados, eventos posteriores, notificaciones automáticas, funciones de proveedor tecnológico, entre otros.  
Solo se implementa el flujo básico: emisión → validación estructural → firma digital simulada → generación de CUFE → respuesta simulada DIAN.  
El sistema actúa únicamente como intermediario; **no genera facturas**.

---

# 1.2 Valor del Producto

El sistema de facturación electrónica agiliza los procesos de venta, reduce errores manuales, garantiza cumplimiento tributario y minimiza costos operativos (papel, archivo físico, envíos).  
Además, mejora la trazabilidad, evita sanciones y permite una gestión financiera eficiente mediante reportes automatizados.

---

# 1.3 Público Objetivo

**Pequeñas y medianas empresas (PyMEs):**  
Que necesiten cumplir normativas y posean un ERP.

**Contadores y asesores fiscales:**  
Que gestionen facturación electrónica de clientes.

**Sector económico: Terciario (comercio y servicios):**  
Requiere soluciones simples, automatizadas y económicas para cumplir normativamente sin procesos complejos.

---

# 1.4 Uso Previsto

El sistema está diseñado exclusivamente para empresas emisoras que cuenten con un ERP.  
Su propósito es facilitar:

- Emisión de documentos electrónicos  
- Firma digital  
- Validación ante DIAN  
- Gestión de XML, ApplicationResponse y PDF

La interacción es completamente automática mediante **API**, sin uso manual.  
Dirigido al sector terciario (comercio y servicios).  
No contempla operación para usuarios sin ERP.

---

# 1.5 Descripción General

FluxData será una aplicación web que simula un intermediario tecnológico autorizado por la DIAN.  
Se integrará con ERPs mediante una API para recibir documentos XML UBL 2.1.

El sistema realizará:

- Validación estructural y lógica del XML  
- Firma digital simulada  
- Generación del CUFE  
- Respuesta técnica mediante ApplicationResponse  
- Representación gráfica (PDF + QR)  
- Registro de eventos y trazabilidad  
- Panel de administración para consultas y reportes

Exclusivamente para empresas con ERP que generen XML en el formato requerido.

---

# 1.6 Objetivos del Negocio

## Objetivo principal
Diseñar e implementar una aplicación web que simule el funcionamiento de un intermediario tecnológico entre empresas emisoras (con ERP) y la DIAN.

## Objetivos específicos
- Desarrollar una API REST para envío de XML.  
- Integrar un mecanismo de firma digital.  
- Validar estructura y contenido del XML según DIAN.  
- Simular envío a la DIAN generando CUFE y estado.  
- Crear un aplicativo web para recepción, validación y gestión de documentos XML.

---

# 1.7 Características del Producto

- Aplicativo web cliente-servidor accesible por navegador.  
- Recepción de documentos XML enviados desde ERPs vía API REST.  
- Validación estructural UBL + XSD DIAN.  
- Generación automática del CUFE.  
- Firma digital simulada.  
- Comunicación simulada con DIAN.  
- Generación automática de ApplicationResponse.  
- Gestión de empresas, documentos, notas, estados y usuarios.  
- Visualización de XML y PDF (con QR).  
- Panel de reportes y estadísticas.  
- Autenticación mediante token.  
- Soporte para múltiples empresas emisoras.  
- Registro detallado de eventos.

---

# 1.8 Restricciones

## Legales
- Formato obligatorio: XML UBL 2.1  
- Rangos de numeración aprobados por DIAN  
- Conservación de documentos (simulada según alcance formativo)

## Técnicas
- Certificado digital requerido (.pfx / .pem / .key)  
- Conectividad constante  
- Cambios normativos pueden invalidar funciones

## Operativas
- Dependencia de certificados digitales y servicios DIAN

---

# 1.9 Involucrados

**Administrador del sistema:**  
Gestiona configuración, empresas, documentos y validaciones.

**Empresa emisora:**  
Genera y envía XML desde su ERP.

**Sistema ERP:**  
Produce los documentos estructurados y se integra mediante API.

**DIAN (simulada):**  
Valida y genera respuestas técnicas simuladas.

**Desarrollador del sistema:**  
Diseña, programa, prueba e implementa FluxData y sus componentes.
