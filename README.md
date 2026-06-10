# Trabajo Práctico - Google Sheets y n8n

## Descripción

Este trabajo práctico tiene como objetivo implementar una integración entre Google Sheets y n8n utilizando APIs de Google Cloud.  
Se configuró un proyecto en Google Cloud Console, se habilitaron las APIs de Google Sheets y Google Drive, se generaron credenciales de servicio y se conectó una hoja de cálculo con un workflow de n8n.

El flujo permite:

- Leer registros existentes desde Google Sheets.
- Insertar nuevos registros desde n8n.
- Verificar la conexión entre Google Cloud, Google Sheets y n8n.

## Tecnologías utilizadas

- Google Cloud Console
- Google Sheets API
- Google Drive API
- Google Sheets
- n8n
- GitHub
- Google Docs

## Pasos realizados

### 1. Creación del proyecto en Google Cloud

Se creó un proyecto en Google Cloud Console llamado:

`tp-n8n-sheets`

Desde este proyecto se gestionaron las APIs y las credenciales necesarias para conectar Google Sheets con n8n.

### 2. Habilitación de APIs

Dentro del proyecto se habilitaron las siguientes APIs:

- Google Sheets API
- Google Drive API

Estas APIs permiten que n8n pueda acceder a la hoja de cálculo, leer datos e insertar nuevos registros.

### 3. Creación de cuenta de servicio

Se creó una cuenta de servicio llamada:

`n8n-sheets-service-account`

Luego se generó una clave en formato JSON para utilizarla como credencial dentro de n8n.

Por motivos de seguridad, el archivo JSON de credenciales no se sube a este repositorio.

### 4. Creación y configuración de Google Sheets

Se creó una hoja de cálculo con las siguientes columnas:

| id | nombre | email | fecha_registro |
|---|---|---|---|

Luego se compartió la hoja con el correo de la cuenta de servicio, asignándole permisos de editor.

### 5. Configuración de credenciales en n8n

En n8n se creó una credencial de Google utilizando la cuenta de servicio generada en Google Cloud.

Se utilizaron los datos del archivo JSON:

- client_email
- private_key

### 6. Creación del workflow en n8n

Se creó un workflow con los siguientes nodos:

1. Manual Trigger
2. Google Sheets - Leer registros
3. Set/Edit Fields - Crear nuevo registro
4. Google Sheets - Insertar registro

El primer nodo de Google Sheets obtiene los datos existentes de la hoja.  
Luego se genera un nuevo registro de prueba.  
Finalmente, el segundo nodo de Google Sheets inserta ese registro en la hoja.

### 7. Pruebas realizadas

Se realizaron dos pruebas principales:

- Lectura de datos desde Google Sheets.
- Inserción de un nuevo registro desde n8n.

Luego de ejecutar el workflow, se verificó que el nuevo registro fue agregado correctamente en la hoja.

## Capturas

Las capturas del proceso se encuentran en la carpeta `/CapturasDelProceso`.

Incluyen:

- Proyecto creado en Google Cloud.
- APIs habilitadas.
- Cuenta de servicio.
- Hoja compartida con la cuenta de servicio.
- Datos iniciales de Google Sheets.
- Workflow creado en n8n.
- Resultado de la lectura.
- Resultado de la inserción.
- Hoja final con el nuevo registro.

## Archivo del workflow

El workflow exportado desde n8n se encuentra en el archivo:

`workflow-google-sheets-n8n.json`

## Documento de Google Docs

El proceso completo también fue documentado en un Google Docs compartido públicamente.

Link al documento:

[Agregar acá el link del Google Docs]

## Repositorio

Este repositorio contiene la documentación, capturas y archivo JSON del workflow utilizado para el trabajo práctico.
