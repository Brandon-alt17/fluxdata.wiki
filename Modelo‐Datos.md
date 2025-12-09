# Modelo de Datos 

El modelo de datos define la estructura lógica que usa FluxData para registrar empresas, usuarios, facturas, documentos electrónicos, eventos DIAN y procesos de validación.
El objetivo es asegurar integridad, trazabilidad y cumplimiento con el RADIAN y Facturación Electrónica cuando actuamos como VALIDADOR TECNOLÓGICO.

## Entidades Principales
### 1. Empresa

Información de la empresa emisora o receptora.

Campos principales:
* id_empresa (PK)
* razon_social
* nombre_comercial
* nit
* dv
* tipo_persona
* municipio
* departamento
* correo_notificaciones
* teléfono
* estado_empresa (activo / suspendido)
* fecha_registro

Relaciones:
* Tiene muchos usuarios.
* Emite muchas facturas.
* Tiene una configuración técnica.

### 2. Configuración Técnica

Solo existe si somos validadores (antes intermediarios no requerían tanto).

Campos:
* id_configuracion (PK)
* id_empresa (FK)
* certificado_firma (archivo o ruta)
* contraseña_certificado
* modo_operación (habilitación / producción)
* url_endpoint_dian
* política_firma (si aplica)
* prefijos_autorizados
* numeración_actual
* ambiente_dian

### 3. Usuario

Personas que manejan FluxData.

Campos:
* id_usuario (PK)
* id_empresa (FK)
* nombre
* apellido
* correo
* contraseña_hash
* rol (admin_sistema / admin_empresa / facturador / validador)
* estado
* fecha_creacion

### 4. Documento Electrónico (Factura / NC / ND / DS / Soporte)

El documento principal.

Campos:
* id_documento (PK)
* id_empresa (FK)
* tipo_documento (Factura, Nota Crédito, Nota Débito, etc.)
* consecutivo
* prefijo
* fecha_emision
* valor_total
* xml_entrada (XML recibido)
* xml_firmado (XML firmado por nosotros)
* xml_validado (XML validado DIAN)
* cufe
* estado_dian (Enviado, Aceptado, Rechazado, En cola)
* estado_local (Borrador, Firmado, Validado)
* fecha_envio_dian
* fecha_respuesta_dian

### 5. Items de Documento

Los productos/servicios facturados.

Campos:
* id_item (PK)
* id_documento (FK)
* descripcion
* cantidad
* valor_unitario
* subtotal
* impuesto
* total_item

### 6. Eventos DIAN

Como validador, permitimos registrar eventos.

Campos:
* id_evento (PK)
* id_documento (FK)
* tipo_evento (Acuse, Recibo, Aceptación / Rechazo)
* fecha_evento
* xml_evento
* estado_dian_evento
* respuesta_dian

### 7. Trazabilidad

Historial de cambios y acciones.

Campos:
* id_log (PK)
* id_usuario (FK)
* id_documento (FK opcional)
* acción (creación, edición, envío, validación, carga XML, etc.)
* detalle
* fecha

### 8. Archivo PDF generado

El archivo con QR.

Campos:
* id_pdf (PK)
* id_documento (FK)
* ruta_archivo
* fecha_generacion