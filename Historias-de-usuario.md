# Historias de Usuario – Sistema Validador

## ROL: Empresa Emisora (Usuario registrado)

| ID | Historia de Usuario | Criterios de Aceptación |
|----|----------------------|--------------------------|
| 1 | Como empresa, quiero cargar mis facturas en XML manualmente para que el sistema las valide y me indique si cumplen los requisitos técnicos. | - El sistema permite subir archivos XML. <br>- El sistema valida estructura, campos y formato. <br>- Se muestra un resultado: “Válido” o “Con errores”. |
| 2 | Como empresa, quiero ver el estado de mis facturas validadas para saber si fueron aprobadas o si presentan errores. | - Se muestra listado de facturas cargadas. <br>- Cada factura muestra su estado de validación. <br>- El usuario puede abrir el reporte detallado. |
| 3 | Como empresa, quiero cargar mi certificado digital únicamente para validarlo, sin que el sistema firme mis facturas. | - El sistema permite subir el certificado. <br>- El sistema verifica formato (p12, pfx). <br>- El sistema devuelve si es válido o no. |
| 4 | Como empresa, quiero descargar el reporte de validación de cada factura, junto con el XML cargado, para archivarlo o corregirlo. | - El usuario puede descargar reporte PDF. <br>- Puede descargar el XML original. <br>- El reporte incluye errores o confirmación. |
| 5 | Como empresa, quiero registrar notas crédito para validar si cumplen la estructura requerida. | - El sistema acepta XML de notas crédito. <br>- Aplica validaciones técnicas. <br>- Muestra resultado detallado. |
| 6 | Como empresa, quiero recibir notificaciones cuando una factura sea rechazada por validación. | - El sistema notifica errores por correo o panel. <br>- Incluye descripción del error. <br>- La notificación se envía automáticamente. |
| 7 | Como usuario de empresa, quiero consultar el estado de una factura validada. | - El usuario puede buscar factura por ID o nombre. <br>- Se muestra su estado actual. <br>- Se permite ver detalles del reporte. |
| 8 | Como usuario de empresa, quiero cargar una factura para que el sistema la valide antes de enviarla yo mismo a la DIAN. | - El usuario puede subir XML. <br>- Se ejecutan validaciones sintácticas y técnicas. <br>- Se muestra reporte final. |
| 9 | Como usuario de empresa, quiero registrar un nuevo cliente para asociarlo a mis validaciones. | - Se permite crear cliente con nombre y NIT. <br>- Los datos obligatorios son validados. <br>- El cliente queda disponible para selección. |
| 10 | Como usuario de empresa, quiero editar los datos de un cliente. | - El usuario puede editar datos existentes. <br>- El sistema valida los campos. <br>- Los cambios se guardan correctamente. |
| 11 | Como usuario de empresa, quiero eliminar un cliente. | - El usuario puede eliminar cliente. <br>- El sistema confirma la acción. <br>- El cliente no aparece más en listados. |
| 12 | Como usuario de empresa, quiero buscar un cliente por nombre o NIT. | - El sistema permite búsqueda por nombre/NIT. <br>- Los resultados se muestran en tiempo real. |
| 13 | Como usuario de empresa, quiero actualizar mis datos fiscales y técnicos. | - El usuario puede editar datos fiscales/técnicos. <br>- El sistema valida campos obligatorios. <br>- Los cambios se reflejan en futuras validaciones. |
| 14 | Como usuario, quiero buscar una factura por cliente o número. | - Permite buscar por número de factura. <br>- Permite buscar por cliente. <br>- Muestra listado coincidente. |
| 15 | Como usuario, quiero filtrar facturas por rango de fechas. | - Se permite seleccionar fecha inicial y final. <br>- El sistema filtra correctamente. <br>- Los resultados coinciden con el criterio. |
| 16 | Como usuario, quiero ver los detalles de una factura validada. | - Se muestra información completa: CUFE (si existe), valores, ítems. <br>- Se muestran errores detectados. |
| 17 | Como usuario, quiero descargar el PDF y XML de una factura validada. | - El sistema permite descargar XML original. <br>- Permite descargar PDF generado con el reporte. |

---

## ROL: Administrador (Validador)

| ID | Historia de Usuario | Criterios de Aceptación |
|----|----------------------|--------------------------|
| A1 | Como administrador, quiero registrar nuevas empresas para que puedan usar el sistema. | - Se puede crear empresa con datos mínimos. <br>- Se valida NIT y correo. <br>- La empresa queda habilitada para ingresar. |
| A2 | Como administrador, quiero ver todas las facturas validadas por cada empresa. | - El sistema muestra listado general. <br>- Se permite filtrar por empresa/fecha. <br>- Se muestra estado de validación. |
| A3 | Como administrador, quiero ver errores frecuentes de validación para mejorar el sistema. | - El sistema agrupa errores comunes. <br>- Muestra estadísticas de aparición. |
| A4 | Como administrador, quiero validar datos de una empresa antes de habilitar su acceso. | - Se verifica que todos los datos estén completos. <br>- Se muestran alertas si falta información. |
| A5 | Como administrador, quiero ver estadísticas generales del sistema. | - Muestra total de documentos validados. <br>- Muestra porcentaje de errores. <br>- Muestra gráficas simples. |
| A6 | Como administrador, quiero exportar reportes globales de validaciones. | - Se genera archivo PDF o Excel. <br>- Contiene estadísticas y detalles básicos. |
| A7 | Como usuario de empresa, quiero ver un resumen de mis validaciones mensuales. | - Muestra cantidad de documentos validados. <br>- Muestra porcentaje de errores. <br>- Permite descargar reporte. |


