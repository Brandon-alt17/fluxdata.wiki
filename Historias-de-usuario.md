# ROL: Empresa emisora
> ## HU-01 – Enviar facturas XML

| Parámetro        | Especificación                                                                 |
|------------------|---------------------------------------------------------------------------------|
| Como             | Empresa emisora (usuario registrado)                                            |
| Quiero           | Enviar mis facturas en XML                                                      |
| Para             | Que el sistema las firme y las envíe automáticamente a la DIAN                 |
| Criterios        | - El sistema debe validar estructura XML<br>- Debe generar firma digital<br>- Debe enviar a DIAN y mostrar respuesta |
| Prioridad        | Alta                                                                            |
<br>

> ## HU-02 – Ver estado de facturas enviadas

| Parámetro        | Especificación                                                      |
|------------------|----------------------------------------------------------------------|
| Como             | Empresa emisora                                                      |
| Quiero           | Ver el estado de mis facturas                                       |
| Para             | Saber si fueron aceptadas o rechazadas por la DIAN                  |
| Criterios        | - Mostrar estado (Aceptada, Rechazada, En proceso)<br>- Mostrar motivo de rechazo si aplica |
| Prioridad        | Alta                                                                 |
<br>

> ## HU-03 – Cargar certificado digital

| Parámetro   | Especificación                                                                 |
|-------------|---------------------------------------------------------------------------------|
| Como        | Empresa emisora                                                                 |
| Quiero      | Cargar mi certificado digital (.p12/.pfx)                                       |
| Para        | Que el sistema pueda firmar mis facturas                                        |
| Criterios   | - Validar formato<br>- Validar contraseña<br>- Guardar certificado de forma segura |
| Prioridad   | Alta |
<br>

> ## HU-04 – Descargar PDF y XML

| Parámetro   | Especificación                                                                    |
|-------------|------------------------------------------------------------------------------------|
| Como        | Empresa emisora                                                                    |
| Quiero      | Descargar PDF y XML de cada factura                                                |
| Para        | Archivarlas o reenviarlas                                                          |
| Criterios   | - Descargar ambos archivos<br>- PDF con representación gráfica válida              |
| Prioridad   | Media |
<br>

> ## HU-05 – Registrar notas crédito

| Parámetro   | Especificación                                                               |
|-------------|-------------------------------------------------------------------------------|
| Como        | Empresa emisora                                                               |
| Quiero      | Registrar notas crédito                                                        |
| Para        | Anular o corregir una factura emitida                                         |
| Criterios   | - Nota debe asociarse a factura<br>- Debe seguir estándar DIAN               |
| Prioridad   | Alta |
<br>

> ## HU-06 – Notificaciones de rechazo

| Parámetro   | Especificación                                                                       |
|-------------|---------------------------------------------------------------------------------------|
| Como        | Empresa emisora                                                                       |
| Quiero      | Recibir notificaciones cuando la DIAN rechace una factura                             |
| Para        | Corregirla rápidamente                                                                |
| Criterios   | - Enviar correo o alerta en sistema<br>- Incluir motivo de rechazo                   |
| Prioridad   | Alta |
<br>

> ## HU-07 – Consultar estado de una factura

| Parámetro   | Especificación                                                                  |
|-------------|----------------------------------------------------------------------------------|
| Como        | Usuario de empresa                                                               |
| Quiero      | Consultar el estado de una factura enviada                                       |
| Para        | Saber si fue aceptada o rechazada por la DIAN                                    |
| Criterios   | - Mostrar estado, fecha, mensaje de la DIAN                                      |
| Prioridad   | Media |
<br>

> ## HU-08 – Emitir factura electrónica

| Parámetro   | Especificación                                                                    |
|-------------|------------------------------------------------------------------------------------|
| Como        | Usuario de empresa                                                                 |
| Quiero      | Emitir una factura electrónica desde el sistema                                    |
| Para        | Que sea firmada y enviada automáticamente a la DIAN                                |
| Criterios   | - Validación de datos<br>- Cálculo de impuestos<br>- Firma y envío automático       |
| Prioridad   | Alta |
<br>

> ## HU-09 – Registrar cliente

| Parámetro   | Especificación                                                                       |
|-------------|---------------------------------------------------------------------------------------|
| Como        | Usuario de empresa                                                                    |
| Quiero      | Registrar un nuevo cliente                                                            |
| Para        | Asociarlo a una factura                                                               |
| Criterios   | - Validar NIT<br>- Validar correo<br>- Guardar datos obligatorios                    |
| Prioridad   | Media |
<br>

> ## HU-10 – Actualizar cliente

| Parámetro   | Especificación                                                          |
|-------------|--------------------------------------------------------------------------|
| Como        | Usuario de empresa                                                       |
| Quiero      | Actualizar los datos de un cliente                                       |
| Para        | Mantener su información correcta                                         |
| Criterios   | - Validar cambios<br>- Guardar histórico (opcional)                      |
| Prioridad   | Media |
<br>

> ## HU-11 – Eliminar cliente

| Parámetro   | Especificación                                              |
|-------------|--------------------------------------------------------------|
| Como        | Usuario de empresa                                           |
| Quiero      | Eliminar un cliente                                          |
| Para        | Cuando ya no se necesite                                     |
| Criterios   | - Verificar que no tenga facturas activas                    |
| Prioridad   | Baja |
<br>

> ## HU-12 – Buscar cliente

| Parámetro   | Especificación                                                         |
|-------------|-------------------------------------------------------------------------|
| Como        | Usuario de empresa                                                      |
| Quiero      | Buscar un cliente por nombre o NIT                                      |
| Para        | Seleccionarlo al emitir una factura                                     |
| Criterios   | - Búsqueda predictiva<br>- Filtrado por NIT o nombre                    |
| Prioridad   | Media |
<br>

> ## HU-13 – Actualizar datos fiscales/técnicos

| Parámetro   | Especificación                                                                    |
|-------------|------------------------------------------------------------------------------------|
| Como        | Usuario de empresa                                                                 |
| Quiero      | Actualizar mis datos fiscales y técnicos                                           |
| Para        | Que el sistema use información actualizada en comunicaciones con la DIAN          |
| Criterios   | - Validar campos<br>- Guardar configuración                                        |
| Prioridad   | Media |
<br>

> ## HU-14 – Buscar factura

| Parámetro   | Especificación                                                                    |
|-------------|------------------------------------------------------------------------------------|
| Como        | Usuario de empresa                                                                 |
| Quiero      | Buscar una factura por número o cliente                                            |
| Para        | Revisarla o descargarla                                                            |
| Criterios   | - Buscar por número de factura<br>- Buscar por nombre del cliente                  |
| Prioridad   | Media |
<br>

> ## HU-15 – Filtrar facturas por fecha

| Parámetro   | Especificación                                                                |
|-------------|--------------------------------------------------------------------------------|
| Como        | Usuario de empresa                                                             |
| Quiero      | Filtrar facturas por rango de fechas                                           |
| Para        | Revisarlas mensualmente o trimestralmente                                      |
| Criterios   | - Filtro por fecha inicial y final                                              |
| Prioridad   | Baja |
<br>

> ## HU-16 – Ver detalle de factura

| Parámetro   | Especificación                                                                      |
|-------------|--------------------------------------------------------------------------------------|
| Como        | Usuario de empresa                                                                   |
| Quiero      | Ver el detalle completo de una factura                                               |
| Para        | Revisar productos, CUFE y totales                                                    |
| Criterios   | - Mostrar ítems<br>- Mostrar CUFE<br>- Mostrar impuestos y totales                   |
| Prioridad   | Media |
<br>

> ## HU-17 – Descargar PDF/XML

| Parámetro   | Especificación                                                        |
|-------------|------------------------------------------------------------------------|
| Como        | Usuario de empresa                                                     |
| Quiero      | Descargar el PDF y XML de una factura                                  |
| Para        | Archivarla o enviarla al cliente                                      |
| Criterios   | - Permitir descarga independiente de PDF y XML                         |
| Prioridad   | Media |
<br>

# ROL: Administrador
> ## HU-A1 – Registrar nuevas empresas emisoras

| Parámetro   | Especificación                                                                      |
|-------------|--------------------------------------------------------------------------------------|
| Como        | Administrador                                                                        |
| Quiero      | Registrar nuevas empresas emisoras                                                   |
| Para        | Que puedan usar el sistema                                                           |
| Criterios   | - Validar campos obligatorios<br>- Asignar estado inicial “Pendiente”<br>- Crear usuario administrador de empresa |
| Prioridad   | Alta                                                                                 |
<br>

> ## HU-A2 – Ver facturas procesadas por empresa

| Parámetro   | Especificación                                                                 |
|-------------|---------------------------------------------------------------------------------|
| Como        | Administrador                                                                   |
| Quiero      | Ver todas las facturas procesadas por cada empresa                              |
| Para        | Controlar el estado general del sistema                                         |
| Criterios   | - Mostrar listado por empresa<br>- Permitir filtrar por estado (Aceptada/Rechazada/En proceso) |
| Prioridad   | Alta                                                                            |
<br>

> ## HU-A3 – Ver errores de conexión con DIAN

| Parámetro   | Especificación                                                                       |
|-------------|---------------------------------------------------------------------------------------|
| Como        | Administrador                                                                         |
| Quiero      | Ver los errores de conexión con la DIAN                                               |
| Para        | Detectar fallas y solucionarlas rápidamente                                           |
| Criterios   | - Mostrar mensaje de error<br>- Registrar fecha y empresa afectada<br>- Indicador de severidad |
| Prioridad   | Alta |
<br>

> ## HU-A4 – Validar datos de empresa

| Parámetro   | Especificación                                                                        |
|-------------|----------------------------------------------------------------------------------------|
| Como        | Administrador                                                                          |
| Quiero      | Validar que los datos de una empresa sean correctos                                    |
| Para        | Habilitar su cuenta en el sistema                                                      |
| Criterios   | - Revisar NIT<br>- Validar correo<br>- Verificar representante legal                  |
| Prioridad   | Alta |
<br>

> ## HU-A5 – Estadísticas generales del sistema

| Parámetro   | Especificación                                                                              |
|-------------|----------------------------------------------------------------------------------------------|
| Como        | Administrador                                                                                |
| Quiero      | Ver estadísticas generales                                                                   |
| Para        | Conocer cuántas facturas han sido procesadas y cuántas fueron aceptadas                     |
| Criterios   | - Mostrar gráfico de totales<br>- Tasa de aceptación/rechazo<br>- Total por empresa         |
| Prioridad   | Media |
<br>

> ## HU-A6 – Reportes globales del sistema

| Parámetro   | Especificación                                                                        |
|-------------|----------------------------------------------------------------------------------------|
| Como        | Administrador                                                                          |
| Quiero      | Generar y exportar reportes de facturación global                                      |
| Para        | Analizar el comportamiento del sistema y de las empresas registradas                   |
| Criterios   | - Exportar a PDF/Excel<br>- Permitir filtros por fecha<br>- Agrupar por empresa        |
| Prioridad   | Media |
<br>

> ## HU-A7 – Resumen de facturas emitidas

| Parámetro   | Especificación                                                                  |
|-------------|----------------------------------------------------------------------------------|
| Como        | Usuario de empresa                                                               |
| Quiero      | Ver un resumen de mis facturas emitidas                                          |
| Para        | Tener control de la actividad mensual                                            |
| Criterios   | - Mostrar cantidad total del mes<br>- Mostrar aceptadas/rechazadas<br>- Totales monetarios |
| Prioridad   | Media |
<br>



