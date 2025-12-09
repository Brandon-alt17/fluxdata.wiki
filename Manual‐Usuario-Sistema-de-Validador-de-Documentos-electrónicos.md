# Introducción

El Sistema Validador de Documentos Electrónicos es una plataforma diseñada para ayudar a las empresas a verificar la correcta estructura y contenido de sus documentos electrónicos (principalmente facturas) antes de que sean enviados a sistemas externos.

El sistema funciona como una herramienta de control de calidad, permitiendo detectar errores en los archivos XML y garantizando que estos cumplan con reglas técnicas mínimas definidas por los estándares de facturación electrónica.

> Este sistema NO actúa como intermediario hacia la DIAN.

> Este sistema NO envía documentos a ninguna entidad gubernamental.

> El sistema únicamente recibe documentos, los valida y retorna un resultado a la empresa emisora.


***

# Propósito del Sistema

El sistema fue creado con los siguientes objetivos:
* Reducir errores en documentos electrónicos antes de su envío oficial.
* Agilizar la detección de fallos estructurales en XML.
* Garantizar consistencia de los datos fiscales.
* Proveer reportes claros a los usuarios.
* Facilitar los procesos internos de revisión de documentos electrónicos.

# Alcance del Sistema
## El sistema SÍ hace:
* Recepción manual de archivos XML.
* Validación de campos obligatorios.
* Verificación de estructura básica.
* Análisis de errores de formato.
* Generación de reportes de validación.
* Registro de historial de validaciones.

## El sistema NO hace:
* No envía archivos a la DIAN.
* No firma electrónicamente documentos.
* No genera CUFE.
* No timbra ni autoriza documentos.
* No funciona como proveedor tecnológico.

# Requisitos para el uso del sistema

Para utilizar el sistema se necesita:
* Un navegador actualizado (Chrome, Firefox o Edge).
* Un archivo XML válido.
* Acceso a internet.
* Usuario y contraseña registrados.

# Acceso al Sistema

Para ingresar:
1. Abrir la plataforma web.
1. Introducir correo electrónico.
1. Introducir contraseña.
1. Presionar el botón Iniciar Sesión.

En caso de error, el sistema mostrará un mensaje de autenticación fallida.

# Carga Manual de Documentos XML

Este es el proceso principal del sistema.

## Pasos:
1. Ingresar al menú Validación de Documentos.
1. Seleccionar la opción Cargar XML.
1. Buscar el archivo en tu computadora.
1. Presionar Validar Documento.

El sistema procesará el archivo y mostrará el resultado.

# Resultados de la Validación

El resultado se muestra de forma clara con:

## Estados posibles:

1. Documento Válido

1. Documento con Advertencias

1. Documento con Errores

# Tipos de errores detectados

El sistema puede detectar:
* Etiquetas XML mal cerradas
* Campos obligatorios vacíos
* Formatos incorrectos de fechas
* Números con decimales inválidos
* Estructura no conforme al estándar esperado

# Reporte de Validación

Luego de la validación, el usuario puede:
* Ver los errores en pantalla
* Descargar el reporte
* Descargar el mismo XML con anotaciones

# Historial de Validaciones

El sistema guarda automáticamente:
* Nombre del archivo
* Fecha y hora
* Usuario que realizó la validación
* Resultado

# Gestión de Usuarios

El módulo administrativo permite:
* Crear usuarios
* Modificar roles
* Desactivar usuarios
* Asignar permisos

# Seguridad del Sistema

El sistema implementa:
* Cifrado de contraseñas
* Control de sesiones
* Registro de actividad

#  Preguntas Frecuentes (FAQ)

¿El sistema envía documentos a la DIAN?
No. Solo valida.

¿Quién envía los documentos reales?
La empresa emisora desde su sistema.

¿Se puede pagar desde la plataforma?
No.

# Limitaciones del Sistema

Este sistema tiene como propósito:
* Validar estructura
* Detectar errores técnicos

No reemplaza a un proveedor tecnológico ni a la DIAN.

