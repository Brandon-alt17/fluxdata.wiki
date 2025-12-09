
# Introducción

El sistema FluxData es una plataforma web de validación de documentos electrónicos en formato XML, diseñada para que las empresas emisoras puedan cargar, validar y revisar el estado de sus comprobantes electrónicos antes de ser enviados a la DIAN.
El sistema NO actúa como intermediario tecnológico, sino como validador previo que detecta errores, estructura incorrecta, firmas inválidas o inconsistencias tributarias antes de que la empresa envíe el XML a la DIAN.

# Objetivos del Sistema
## Objetivo General

Garantizar que los documentos XML electrónicos cumplan con las normas técnicas y estructurales exigidas por la DIAN, antes de ser transmitidos.

## Objetivos Específicos
* Validar estructura, sintaxis y reglas técnicas del XML.
* Permitir a las empresas cargar, visualizar y revisar sus documentos.
* Detectar inconsistencias para reducir rechazos posteriores ante la DIAN.
* Generar reportes y auditorías sobre las validaciones realizadas.
* Permitir descargar el XML validado y el informe de errores.

# Normas y Políticas
* Se siguen lineamientos de la DIAN únicamente para validación técnica, NO para transmisión.
* Todos los documentos y datos son cifrados.
* Se aplica autenticación segura con roles diferenciados.
* Cada validación queda registrada en auditoría.

# Reglas de Negocio Implementadas
* El sistema recibe y valida XML cargados manualmente por la empresa.
* NO se envían documentos a la DIAN.
* Si la validación es exitosa, el documento queda marcado como “Válido para envío a DIAN por parte de la empresa”.
* Si el XML presenta errores, se genera un informe de rechazo interno del validador.
* Cada documento mantiene trazabilidad completa: carga → validación → resultado.

# Tecnologías Utilizadas
* Frontend: HTML, CSS, JavaScript
* Backend: (PHP o Node según tu proyecto, puedes reemplazarlo)
* Base de datos: PostgreSQL
* Firma digital: Validación de XML firmado XAdES/UBL
* Reportes: PDF y Excel

# Actores del Sistema
## Empresa emisora
Carga XML, consulta resultados, descarga reportes, revisa errores.

## Administrador
Gestiona empresas, supervisa validaciones, revisa auditorías, configura parámetros.

# Requisitos Funcionales
## Gestión de usuarios y empresas
* Registro y administración de empresas emisoras.
* Control de roles (Administrador / Empresa).

## Validación de documentos electrónicos
* Carga manual de XML por parte de la empresa.
* Validación estructural (formato XML UBL).
* Validación de firma digital.
* Validación de datos fiscales obligatorios.
* Generación de informe de errores.
* Estado: Válido / Rechazado.

## Gestión documental
* Descarga del XML validado.
* Descarga del PDF de validación.
* Historial de documentos validados.
* Filtros por fecha, tipo de documento, empresa, estado.

## Reportes
* Reporte de documentos validados por empresa.
* Resumen mensual de validaciones.
* Exportación a PDF/Excel.

## Auditoría
* Registro de inicios de sesión.
* Registro de cargas de XML.
* Registro de resultados de validación.

# Requisitos No Funcionales
* Cifrado: documentos y contraseñas cifradas.
* Pantalla de monitoreo: errores, documentos validados, estados.
* Seguridad: prevención CSRF y XSS.
* Respuesta: validación en menos de 10 segundos.
* Disponibilidad: 24/7.
* Mantenibilidad: arquitectura modular.

# Vista Funcional 
## Módulos principales
1. Validación de XML
* Carga del archivo
* Validación en tiempo real
* Resultado + informe

1. Gestión de Empresas
* Crear empresa
* Editar empresa
* Inactivar empresa

1. Auditoría del Sistema
* Eventos de validación
* Errores
* Actividad de usuarios

1. Reportes
* Estadísticas
* Exportaciones

# Modelo Lógico de Datos

## Entidades clave:
* Empresa
* Usuario
* DocumentoXML
* ResultadoValidación
* Auditoría
* Reporte

## Relaciones:
* Una empresa → muchos XML
* Un XML → un resultado
* Un usuario → muchas acciones de auditoría

# Algoritmos Relevantes 
## 1. Validación del XML cargado
* Usuario carga archivo XML.
* Sistema verifica formato válido.
* Deserializa estructura UBL.
* Aplica reglas DIAN:
  * Campos obligatorios
  * Tipos de dato
  * Estructura UBL 2.1
* Valida firma digital.
* Genera resultado:
  * Válido
  * Rechazado (lista de errores)
* Guarda historial y auditoría.

## 1. Generación de Informe de Validación
* Toma errores detectados.
* Construye PDF:
  * Datos del documento
  * Errores
  * Fecha de validación
  * Estado general
* Permite descarga.

# Vista de Despliegue 
## 1. Servidor Backend 
* Lógica de validación XML
* Gestión de usuarios y empresas
* Auditoría
* Reportes

## 1. Base de Datos
### Almacena:
* XML cargados
* Resultados
* Auditorías
* Configuraciones

## 1. Cliente Web

Empresas y administradores acceden desde navegador.

## 1. Sin conexión a DIAN

El sistema NO se conecta a la DIAN.

Solo valida documentos previo al envío real que hará la empresa.

# Diagrama de Navegación



# Glosario

Incluye solo términos relacionados con validación:
* XML
* UBL 2.1
* Firma digital
* Validación técnica
* Informe de errores
* CUFE (solo validado, no enviado)
* Auditoría

# Estándares del Manual
* Redacción técnica
* contenido estructurado
* Diagramas UML
* Terminología DIAN adaptada al rol de validador
* Mantenibilidad documental