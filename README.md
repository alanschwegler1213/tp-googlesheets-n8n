# Trabajo Practico - Integracion Google Sheets, PostgreSQL y n8n

## Descripcion

Este repositorio contiene una integracion local con n8n para cargar registros desde un formulario web y enviarlos a un workflow que guarda la informacion en Google Sheets y PostgreSQL.

La entrega incluye:

- Un formulario web moderno y responsive en HTML, CSS y JavaScript puro.
- Un workflow de n8n con Webhook `POST`.
- Integracion con Google Sheets.
- Integracion con PostgreSQL.
- Documentacion de configuracion, ejecucion y pruebas.

## Tecnologias utilizadas

- HTML
- CSS
- JavaScript puro
- n8n
- Google Sheets API
- Google Drive API
- PostgreSQL
- GitHub

## Archivos principales

| Archivo | Descripcion |
|---|---|
| `formulario.html` | Formulario web que envia los datos al Webhook de n8n usando `fetch()` y JSON. |
| `workflow-google-sheets-n8n.json` | Workflow original del TP de Google Sheets. |
| `workflow-integracion-webhook-n8n.json` | Workflow actualizado con Webhook, Google Sheets y PostgreSQL. |
| `database/schema.sql` | Script SQL para crear la base `tp_n8n` y la tabla `registros`. |
| `CapturasDelProceso/` | Capturas del proceso realizado. |

## Formulario web

El archivo `formulario.html` puede abrirse directamente desde el navegador o servirse con Live Server.

Campos del formulario:

- `nombre`
- `apellido`
- `email`
- `fecha_registro`

El formulario envia un `POST` al Webhook local de n8n:

```text
http://localhost:5678/webhook/cargar-registro
```

El cuerpo se envia en formato JSON:

```json
{
  "nombre": "...",
  "apellido": "...",
  "email": "...",
  "fecha_registro": "..."
}
```

El formulario incluye:

- Validaciones basicas de campos requeridos.
- Envio con `fetch()`.
- Header `Content-Type: application/json`.
- Mensaje de exito.
- Mensaje de error.
- Estado de carga en el boton.
- Limpieza del formulario despues de enviar correctamente.

## Workflow de n8n

El workflow actualizado recibe datos por Webhook y luego procesa el registro para guardarlo en Google Sheets y PostgreSQL.

Configuracion del Webhook:

| Campo | Valor |
|---|---|
| Metodo | `POST` |
| Path | `cargar-registro` |
| URL de produccion | `http://localhost:5678/webhook/cargar-registro` |

Importante:

- La URL `/webhook-test/cargar-registro` es solo para pruebas manuales desde el canvas de n8n.
- La URL `/webhook/cargar-registro` es la URL de produccion.
- Para que el formulario funcione sin tocar **Execute workflow** cada vez, el workflow debe estar activo/publicado en n8n.

## PostgreSQL

La base de datos no se sube a GitHub como una instancia viva. Lo que se versiona es el script SQL necesario para recrearla.

Archivo incluido:

```text
database/schema.sql
```

Base de datos utilizada:

```sql
CREATE DATABASE tp_n8n;
```

Tabla esperada para los registros:

```sql
CREATE TABLE registros (
  id SERIAL PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  apellido VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL,
  fecha_registro DATE NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Para verificar datos:

```sql
SELECT * FROM registros;
```

El nodo PostgreSQL del workflow exportado esta configurado para insertar en la tabla `registros`.

## Google Sheets

Se configuro una hoja de calculo compartida con una cuenta de servicio de Google Cloud.

APIs utilizadas:

- Google Sheets API
- Google Drive API

Por seguridad, el archivo JSON de credenciales de la cuenta de servicio no se sube al repositorio.

## Como ejecutar localmente

1. Iniciar n8n:

```powershell
n8n start
```

2. Abrir el editor de n8n:

```text
http://localhost:5678
```

3. Importar el workflow:

```text
workflow-integracion-webhook-n8n.json
```

4. Crear la base de datos y la tabla:

```powershell
psql -U postgres -f database/schema.sql
```

5. Configurar las credenciales necesarias:

- Google Sheets
- PostgreSQL

6. Activar/publicar el workflow desde n8n.

7. Abrir el formulario:

```text
formulario.html
```

o mediante un servidor local:

```text
http://127.0.0.1:8000/formulario.html
```

8. Completar el formulario y enviar.

## Pruebas realizadas

Se verifico el Webhook de produccion con dos envios consecutivos, sin tocar **Execute workflow** entre un envio y otro:

```text
POST http://localhost:5678/webhook/cargar-registro
200 {"message":"Workflow was started"}
```

Esto confirma que el workflow quedo activo y que el formulario puede enviar registros sin activacion manual por cada carga.

## Repositorio

Este repositorio contiene el formulario, los workflows exportados, capturas y documentacion del trabajo practico.
