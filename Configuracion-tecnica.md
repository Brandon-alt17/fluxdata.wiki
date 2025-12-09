# Configuración Técnica

Esta sección describe los componentes, tecnologías y parámetros necesarios para desplegar FACTA correctamente como VALIDADOR ELECTRÓNICO ante la DIAN. Incluye infraestructura, servicios, dependencias, archivos de configuración y lineamientos para entornos de desarrollo, pruebas y producción.

## 1. Arquitectura General del Sistema

FLUXDATA está diseñado bajo una arquitectura modular para garantizar escalabilidad, seguridad y tolerancia a fallos:

### Componentes principales
* ### API Backend (Facta-Core)

Procesa la facturación, valida estructura, aplica reglas DIAN, firma electrónica y comunica con la DIAN.
* ### Frontend Web (Facta-Panel)

Panel de administración para empresas emisoras y para el administrador validador.
* ### Base de Datos
Motor relacional (MySQL / PostgreSQL) para almacenamiento de:
* Empresas registradas
* Certificados
* Facturas
* Documentos enviados
* Eventos DIAN
* Logs y auditoría

* ### Servicio de Firma Digital
Encargado de aplicar:
* Firma XAdES-EPES
* Política de firma DIAN
* Sellos de tiempo

* ### Conector DIAN
Módulo que realiza:
* Envío UBL
* Validación previa
* Descarga de acuses
* Consulta del estado del documento

* ### Cola de Procesos (Opcional pero recomendado)
Para procesamiento asincrónico de grandes volúmenes.

* ### Servicio de Logs y Monitoreo
Centraliza auditoría y fallos.

## 2. Requerimientos del Servidor
### Hardware recomendado

|Rol|CPU|RAM|Almacenimiento|
|---|---|---|--------------|
|Producción (mínimo)|4 vCPU|8 GB|100 GB SSD|
|Producción (ideal)|8 vCPU|16 GB|200 GB SSD|
|Desarrollo|2 vCPU|4 GB|40 GB|

### Sistema operativo
* Ubuntu Server 20.04 LTS o superior
* Windows Server solo si se requiere Active Directory (no recomendado)

### Dependencias necesarias
* NGINX / Apache (preferido NGINX)
* PHP 8.1+ ó Node.js 18+ (según versión del backend)
* Composer o npm
* MySQL 8+ o PostgreSQL 13+
* Redis (si se usa cola)
* Certbot (si se usan certificados Let’s Encrypt)
* OpenSSL actualizado (obligatorio para firma)

##  3. Configuración del Backend
### Variables de entorno

Ejemplo .env:
```APP_ENV=production
APP_URL=https://facta.com
DB_HOST=localhost
DB_NAME=facta
DB_USER=facta_user
DB_PASS=********

MAIL_HOST=smtp.office365.com
MAIL_USER=notificaciones@facta.com
MAIL_PASS=********

DIAN_AMBIENTE=1   # 1 = pruebas, 2 = producción
DIAN_URL_VALIDACION=https://vpfe-hab.dian.gov.co/...
DIAN_CLIENT_ID=xxxx
DIAN_CLIENT_SECRET=xxxx
```
### Configuración de firma digital
```CERT_PATH=/opt/facta/certificados/
CERT_PASS=********
POLITICA_FIRMA=https://facturaelectronica.dian.gov.co/politicas...
```

### Configuración de logs
```LOG_CHANNEL=daily
LOG_RETENTION_DAYS=60
```

## 4. Configuración del Frontend
### Variables del panel
```VITE_API_URL=https://api.facta.com
VITE_TITLE=FACTA - Panel de Empresas
```
### Assets y cache
* Activar minificación
* Activar cache busting
* Usar CDN para librerías pesadas

## 5. Configuración de Base de Datos
### Estructura clave
Tabla empresas
Tabla facturas
Tabla eventos_dian
Tabla envios_dian
Tabla certificados
Tabla usuarios
Tabla log_auditoria

### Optimización
Índices en campos:
* cufe
* nit_empresa
* fecha_emision
* estado_dian

Particiones por mes si se alcanza volumen alto

## 6. Configuración del Conector DIAN

FACTA debe conectarse como VALIDADOR, no intermediario, lo que implica:
### Configuraciones necesarias
* Obtener token OAuth2 correctamente
* Enviar XML UBL 2.1
* Validar estructura antes de enviar
* Cumplir obligatoriamente:
  * Resolución de facturación
  * Prefijos
  * Rangos
  * Procedimientos de validación previa
* Recibir y guardar ApplicationResponse
* Guardar en BD los códigos de respuesta

## 7. Configuración de Seguridad
### Cifrado
* Contraseñas con Argon2 o bcrypt
* Documentos sensibles en AES-256
### Red
* Firewall UFW
* Bloqueo de puertos
* HTTPS obligatorio
* Deshabilitar acceso externo a la BD
### Acceso
* Autenticación con roles
* Doble factor para admin validador
* Registros de auditoría obligatorios

## 8. Configuración para Entornos
### Ambiente de pruebas DIAN
* URL Habilitación
* Certificado de pruebas
* Empresas de prueba
* Logs extendidos
### Ambiente de producción
* Certificados reales
* Dominio con SSL
* Optimizaciones de rendimiento
* Cifrado estricto

## 9. Despliegue e Integración Continua
### Recomendado
* GitHub Actions
* Pipelines:
  * Linter
  * Pruebas unitarias
  * Pruebas de integración
  * Deploy automatizado
  * Generación de documentación