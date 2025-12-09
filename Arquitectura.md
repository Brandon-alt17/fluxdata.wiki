# DOCUMENTO DE ARQUITECTURA — FLUXDATA

## 1. Introducción

Este documento describe la arquitectura del sistema FluxData, una plataforma web enfocada en la validación técnica de documentos XML UBL 2.1 antes de su uso en procesos contables o tributarios. El objetivo de esta arquitectura es garantizar una estructura clara, modular, mantenible y coherente con el flujo operativo del sistema, permitiendo validar, almacenar y representar documentos electrónicos de forma sencilla y segura.

### El documento presenta:

* La estructura general del sistema
* Los componentes principales (frontend, backend y base de datos)
* El flujo de procesamiento del XML
* La organización interna del backend
* La comunicación entre módulos
* Las decisiones arquitectónicas que sustentan el diseño
* Las restricciones y consideraciones técnicas del ecosistema

***

## 2. Visión General del Sistema

FluxData se construye bajo un esquema cliente-servidor tradicional, donde:

* El frontend es una aplicación web desarrollada con React.
* El backend es una API interna construida en Node.js (Express), encargada de procesar XML, gestionar usuarios y comunicarse con la base de datos.
* La base de datos persiste usuarios, clientes, documentos XML procesados y productos extraídos de dichos documentos.

El sistema no opera con integraciones externas ni expone una API pública; su arquitectura está enfocada exclusivamente en uso interno a través de la interfaz web.

***

## 3. Arquitectura General
### 3.1 Estilo Arquitectónico

El sistema adopta una arquitectura monolítica modular, descrita así:

* Monolítica, porque todo el backend corre en un solo servidor, dentro de un mismo proyecto Node.js.
* Modular, porque internamente está dividido por responsabilidad (rutas, controladores, servicios, validadores y modelos Prisma).
* Cliente-Servidor, con React en cliente y Express en servidor.

Este enfoque se seleccionó por:

* Simplicidad de despliegue
* Coherencia con el tamaño del proyecto
* Facilidad de mantenimiento por un equipo pequeño
* Bajo costo computacional

### 3.2 Componentes Principales

### Frontend (React)

* Renderiza la interfaz gráfica.
* Maneja autenticación por cookies.
* Permite subir XML y visualizar resultados.
* Consume únicamente la API interna del backend.

### Backend (Node.js + Express)

* Recibe y valida sesión mediante JWT.
* Procesa el archivo XML.
* Ejecuta validaciones técnicas del documento.
* Persiste información en la base de datos.
* Devuelve datos estructurados al frontend.

### Base de datos (Prisma + PostgreSQL o equivalente)

* Guarda usuarios, clientes, documentos y productos.
* Permite históricos, análisis y consultas del dashboard.

### Módulo de validación XML

* Procesa XML UBL 2.1.
* Identifica tipo de documento.
* Extrae CUFE o lo calcula si no viene presente.
* Analiza emisor, receptor, totales, líneas e impuestos.
* Valida campos mínimos para determinar si el documento está “Aceptado” o “Rechazado”.

### Módulo de subida de archivos

* Gestiona la recepción del archivo XML.
* Asegura el tipo MIME adecuado.
* Maneja almacenamiento temporal en disco.

***

## 4. Diagrama Conceptual del Sistema

Representación textual del sistema:

      ┌────────────────┐           ┌─────────────────────────┐
      │    FRONTEND    │  HTTP     │         BACKEND         │
      │    (React)     │──────────▶│   Node.js + Express     │
      └────────────────┘           │                         │
                ▲                  │  - Rutas internas       │
                │                  │  - Validación XML       │
                │                  │  - Controladores        │
                │                  └──────────┬──────────────┘
                │                             │
                │                             ▼
                │                   ┌────────────────────┐
                │                   │    BASE DE DATOS   │
                └───────────────────│ (Prisma / SQL)     │
                                    └────────────────────┘

***

## 5. Arquitectura del Backend
### 5.1 Estructura Lógica

### El backend se organiza en:

**Servidor principal (server.js)**

* Configura Express.
* Registra middlewares globales (cookies, CORS, JSON).
* Define las rutas importadas (dashboard-xml).
* Maneja errores globales y peticiones por defecto.

**Rutas (Routes)**

* Agrupan endpoints según su módulo.
* Ejemplo: /api/dashboard-xml/*

**Controladores**

* Procesan la petición recibida por la ruta.
* Orquestan:

    * Validación de sesión
    * Subida de archivo
    * Parseo XML
    * Validación documental
    * Persistencia en BD

**Servicios**

* Contienen la lógica compleja:

    * Conversión XML → JSON
    * Validación estructural
    * Normalización de namespaces
    * Cálculo CUFE
    * Extracción de ítems, totales, fechas, emisor y receptor

**Base de datos y ORM (Prisma)**

* Provee acceso estructurado a tablas y relaciones.
* Permite crear documentos y productos asociados.
* Mantiene integridad y consistencia.

**Almacenamiento de archivos**

* Carpeta local uploads/ para XML subidos.
* Ruta guardada en la base de datos.

***

## 6. Arquitectura del Frontend

La aplicación React cumple estas funciones arquitectónicas:

1. Manejar autenticación por JWT almacenado en cookie.
1. Proveer un flujo sencillo para subir XML.
1. Consumir los endpoints internos y renderizar:

    * Resultados de validación
    * Historial
    * Dashboard estadístico
    * Vista del XML original

1. Navegar mediante React Router entre páginas:

    * Dashboard
    * Historial
    * Cargar XML
    * Ver documentos
    * Login

La comunicación entre frontend y backend se realiza únicamente por HTTPS, enviando cookies y formularios con archivos.

***

## 7. Flujo Interno de Procesamiento del XML

De forma resumida, el flujo arquitectónico es:

1. Usuario → Subir archivo desde navegador
2. Frontend → Enviar archivo al backend (form-data)
3. Middleware → Verifica cookie JWT
4. Backend → Recibe archivo y valida tipo
5. Backend → Parsea XML (con manejo de namespaces y AttachedDocument)
6. Backend → Extrae datos clave (ID, fechas, emisor, receptor, totales)
7. Backend → Identifica tipo de documento
8. Backend → Calcula CUFE si no existe
9. Backend → Valida campos mínimos para estado “Aceptado” o “Rechazado”
10. Backend → Persiste documento y productos
11. Backend → Registra auditoría
12. Backend → Devuelve respuesta JSON
13. Frontend → Muestra resultado y permite acciones posteriores

***

## 8. Componentes de Datos y Base de Datos
### 8.1 Tablas Principales

El sistema contempla (según lo observado en las operaciones):

* Usuarios
* Clientes
* Documentos_XML
* Producto_Factura
* Registros_Sistema

Relaciones clave:

* Un usuario puede subir múltiples documentos.
* Un documento pertenece a un cliente identificado en el XML.
* Un documento contiene múltiples productos (ítems).
* Cada procesamiento queda registrado en auditoría.

***

## 9. Decisiones Arquitectónicas Relevantes
### 1. Arquitectura monolítica

Se elige por simplicidad y rapidez de desarrollo. El volumen de validaciones y uso del sistema no justifica microservicios.

### 2. Uso de JWT en cookies

* Evita manejo manual de tokens en headers.
* Simplifica autenticación desde React.

### 3. Validación XML en el servidor

Toda la lógica de validación se concentra en un único componente del backend para asegurar consistencia.

### 4. Uso de Prisma como ORM

Permite un modelo de datos claro, tipado y fácil de mantener.

### 5. Manejo del archivo XML en filesystem

Es la solución más simple para almacenar temporalmente archivos de entrada.

### 6. Eliminación de namespaces

Se decidió normalizar los nombres de nodos para evitar fallos por prefijos en XML UBL.

***

## 10. Consideraciones Técnicas y Restricciones

### Limitaciones inherentes:

* El sistema no valida contra XSD oficial (aunque podría adicionarse).
* El cálculo de CUFE es una simulación interna, no oficial.
* Se utiliza almacenamiento local para XML (no S3).
* No existe cola de procesamiento ni sistema de tareas asíncronas.
* El consecutivo interno de documentos depende del conteo en base de datos (susceptible a concurrencia alta).

### Requisitos técnicos:

* Node.js versión estable.
* Servidor con soporte para almacenamiento local temporal.
* Base de datos SQL configurada.
* Variables de entorno: JWT_SECRET y CLAVE_TECNICA.

***

## 11. Riesgos y Posibles Mejoras Futuras

1. Escalabilidad limitada:
    La arquitectura monolítica puede saturarse si aumenta el volumen de validaciones.

1. Consecutivos no seguros:
    La generación secuencial interna puede fallar en casos de concurrencia.

1. Sin validación XSD:
    El sistema podría incrementar precisión validando contra los esquemas DIAN.

1. Limpieza de XMLs almacenados:
    Se recomienda implementar un sistema de limpieza automática.

1. Verificación de integridad documental:
    Puede incluirse validación matemática entre totales y líneas.

1. Aislamiento en servicios:
    La validación podría migrarse en el futuro a un módulo independiente.

***

## 12. Conclusión

La arquitectura de FluxData está diseñada para ser clara, comprensible, mantenible y estable, enfocándose en un flujo principal: recibir XML, validarlo técnicamente y registrar resultados. El diseño monolítico modular, combinado con React en frontend y una base de datos estructurada, proporciona un entorno robusto para proyectos educativos, empresariales pequeños o sistemas internos de validación documental.

El documento establece una visión completa que servirá de guía para el desarrollo, mantenimiento y escalabilidad del sistema a futuro.