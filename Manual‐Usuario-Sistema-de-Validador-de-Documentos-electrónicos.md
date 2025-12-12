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

# Guía Detallada de Acceso y Uso del Sistema FluxData

## 1. Acceso a la Plataforma

Para ingresar al sistema:
1.Abre tu navegador favorito (Chrome, Firefox o Edge).
<img width="1365" height="673" alt="image" src="https://github.com/user-attachments/assets/05a46434-3c1a-4d0d-9016-e0099a893c16" />


2.En la barra de búsqueda escribe FluxData o ingresa directamente al siguiente enlace:
 https://fluxdata-phi.vercel.app/inicio

<img width="1355" height="631" alt="image" src="https://github.com/user-attachments/assets/ab1afe37-0b6f-4002-b567-c82e808ea704" />


3.Una vez cargue la página verás las opciones:
* Registrarse
* Iniciar Sesión

## 2. Registro de Usuario Nuevo

Si aún no tienes una cuenta registrada:
* Haz clic en Registrarse.
* Ingresa tu correo electrónico.
* Recibirás un código de verificación en tu correo.
* Ingresa el código en el campo correspondiente.
* Crea tu contraseña y completa el registro.

<img width="1351" height="633" alt="image" src="https://github.com/user-attachments/assets/b96d2d50-eae5-4662-9831-8f04fef911d9" />
<br>
<img width="606" height="434" alt="image" src="https://github.com/user-attachments/assets/efbb3105-5924-4909-bd1d-0dc3afc3fa35" />


## 3. Inicio de Sesión
Si ya tienes una cuenta creada:
* Ingresa tu correo electrónico.
* Escribe tu contraseña.
* Haz clic en Iniciar Sesión.

Si las credenciales son correctas, accederás a tu panel dentro del sistema.

<img width="1351" height="634" alt="image" src="https://github.com/user-attachments/assets/c2afd01d-7491-4b2a-aac2-8ff6836460c8" />

# Roles dentro del Sistema

Dependiendo del tipo de usuario que tengas, podrás ver diferentes módulos:
* Usuario estándar
* Administrador

Cada uno cuenta con secciones diferentes en la interfaz.

# Uso del Sistema – Rol Usuario

Si ingresas como Usuario, tendrás acceso a las siguientes secciones:

## 4.1 Dashboard

En este panel podrás:
* Subir archivos XML para validación.
* Ver tus facturas emitidas.
* Revisar el estado de cada documento.
* Ver notas crédito y notas débito.
* Revisar el estado general de todos tus documentos.
* Ver el total de documentos y totales por documento.
* Acceder a la sección Documentos enviados.

<img width="1349" height="634" alt="image" src="https://github.com/user-attachments/assets/07cbf3eb-26b8-46fe-9a1d-64036880bd8e" />

## 4.2 Documentos

Aquí puedes:
* Consultar todos los documentos validados previamente.
* Abrir el detalle de cada documento.
* Descargar el XML con anotaciones.
* Descargar el reporte de validación.

<img width="1364" height="632" alt="image" src="https://github.com/user-attachments/assets/c59d01fc-cda3-4b95-aa1d-747e9e3684ff" />

## 4.3 Reportes

En esta sección podrás visualizar:
* Resumen de documentos emitidos.
* Cantidad por tipo de documento.
* Distribución por estados (Aceptado, Con advertencias, Rechazado).
* Total facturado.

<img width="1365" height="632" alt="image" src="https://github.com/user-attachments/assets/5e5433ba-fcae-4f49-8a61-752fe1470ef4" />

## 4.4 Ayuda (FAQ)

Aquí encontrarás información sobre preguntas comunes como:
* ¿El sistema envía documentos a la DIAN?
* ¿Qué tipos de errores se pueden detectar?
* ¿Qué formatos se aceptan?
* ¿Qué hacer si un documento es rechazado?

<img width="1350" height="630" alt="image" src="https://github.com/user-attachments/assets/94b2c7d4-0d4b-47f4-94b5-577ca9825cab" />

# Uso del Sistema – Rol Administrador

Los usuarios con rol Administrador tienen acceso a módulos adicionales.

## 5.1 Dashboard Administrativo

Permite visualizar:
* Número de empresas registradas.
* Documentos procesados.
* Documentos rechazados.
* Actividad general del sistema.

Ilustración: Dashboard administrativo
<img width="1880" height="885" alt="Captura de pantalla 2025-12-12 163552" src="https://github.com/user-attachments/assets/f9031118-52cd-46f5-bf8c-deb563feb40f" />

## 5.2 Gestión de Empresas

Aquí puedes:
* Revisar todas las empresas registradas.
* Consultar información detallada de cada una.
* Deshabilitar o habilitar cuentas.
* Revisar documentos procesados por cada empresa.

Ilustración: Gestión de empresas
<img width="1889" height="879" alt="Captura de pantalla 2025-12-12 163614" src="https://github.com/user-attachments/assets/3444bc6a-f914-42cc-be14-55eac0c057b8" />


## 5.3 Módulo de Registro

Se utiliza para:
* Registrar nuevas empresas dentro del sistema.
* Ingresar los datos básicos del cliente.
* Asignar credenciales iniciales.

Ilustración: Formulario de registro de empresa
<img width="1911" height="879" alt="Captura de pantalla 2025-12-12 163630" src="https://github.com/user-attachments/assets/b03bb87e-58df-4b20-83ed-b2ac382fa333" />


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

