# Integración Google Sheets + PostgreSQL con n8n

Trabajo práctico de automatización: un formulario web envía registros a un **webhook de n8n**, y el workflow los guarda en **Google Sheets** y en **PostgreSQL**, sin escribir un backend propio.

<p align="center">
  <img src="docs/formulario.jpg" alt="Formulario de carga de registro" width="360">
</p>

## Cómo funciona

```mermaid
flowchart LR
    A[Formulario HTML<br/>fetch + JSON] -->|POST| B[Webhook n8n<br/>/webhook/cargar-registro]
    B --> C[Edit Fields<br/>arma el registro]
    C --> D[(Google Sheets<br/>Append row)]
    D --> E[(PostgreSQL<br/>tabla registros)]
    B -.-> F[Get row/s in sheet<br/>lectura de la hoja]
```

1. El usuario completa el formulario (`formulario.html`).
2. El navegador envía los datos como JSON por `POST` al webhook de n8n.
3. n8n arma el registro, lo agrega a la hoja de Google Sheets y luego lo inserta en PostgreSQL.

## Tecnologías

HTML · CSS · JavaScript (sin frameworks) · n8n · Google Sheets API · Google Drive API · PostgreSQL

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `formulario.html` | Formulario que envía los datos al webhook de n8n con `fetch()` y JSON. |
| `workflow-integracion-webhook-n8n.json` | Workflow final: Webhook → Google Sheets → PostgreSQL. |
| `workflow-google-sheets-n8n.json` | Workflow inicial del TP (solo Google Sheets, ejecución manual). |
| `database/schema.sql` | Script para crear la base `tp_n8n` y la tabla `registros`. |
| `CapturasDelProceso/` | Capturas de la configuración de Google Cloud y n8n. |
| `docs/` | Imágenes de este README. |

## Formulario web

`formulario.html` se puede abrir directamente en el navegador o servir con Live Server.

Campos: `nombre`, `apellido`, `email`, `fecha_registro`.

Envía un `POST` con `Content-Type: application/json` a:

```text
http://localhost:5678/webhook/cargar-registro
```

```json
{
  "nombre": "Ana",
  "apellido": "Pérez",
  "email": "ana.perez@email.com",
  "fecha_registro": "2026-06-01"
}
```

Incluye validación de campos requeridos, estado de carga en el botón, mensajes de éxito y de error, y limpieza del formulario tras un envío correcto.

## Workflow de n8n

| Configuración del Webhook | Valor |
|---|---|
| Método | `POST` |
| Path | `cargar-registro` |
| URL de producción | `http://localhost:5678/webhook/cargar-registro` |

- `/webhook-test/cargar-registro` sirve solo para pruebas manuales desde el canvas de n8n.
- `/webhook/cargar-registro` es la URL de producción y requiere que el workflow esté **activo** (publicado), para no tener que pulsar *Execute workflow* en cada envío.

## PostgreSQL

La base no se versiona como instancia viva: se versiona el script que la recrea (`database/schema.sql`).

```sql
CREATE DATABASE tp_n8n;

CREATE TABLE registros (
  id SERIAL PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  apellido VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL,
  fecha_registro DATE NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

El nodo de PostgreSQL inserta en `registros` mapeando cada columna a un campo del registro, sin armar consultas SQL a mano. Para verificar los datos:

```sql
SELECT * FROM registros;
```

## Google Sheets

La hoja se comparte como *Editor* con una **cuenta de servicio** de Google Cloud, con estas APIs habilitadas:

- Google Sheets API
- Google Drive API

El proceso paso a paso está documentado con capturas:

<details>
<summary>Ver capturas del proceso</summary>

| Paso | Captura |
|---|---|
| Habilitar la API | ![APIs y servicios](CapturasDelProceso/APIs%20y%20Servicios.png) |
| Crear la cuenta de servicio y su clave | ![Creación de clave](CapturasDelProceso/Creaci%C3%B3n%20de%20Clave-CuentaDeServicio.png) |
| Compartir la hoja con la cuenta de servicio | ![Compartir hoja](CapturasDelProceso/Compartir%20la%20hoja%20con%20la%20cuenta%20de%20servicio.png) |
| Configurar la credencial en n8n | ![Credencial en n8n](CapturasDelProceso/SetupCredencials.png) |
| Credencial funcionando | ![Credencial creada](CapturasDelProceso/CredencialCreada.png) |

</details>

## Cómo ejecutarlo localmente

1. Iniciar n8n:
   ```bash
   n8n start
   ```
2. Abrir el editor en http://localhost:5678
3. Importar `workflow-integracion-webhook-n8n.json`.
4. Crear la base y la tabla:
   ```bash
   psql -U postgres -f database/schema.sql
   ```
5. Configurar en n8n las credenciales de **Google Sheets** (cuenta de servicio) y de **PostgreSQL**, y elegir tu propia hoja de cálculo en los nodos de Google Sheets.
6. Activar el workflow.
7. Abrir `formulario.html` (o servirlo en http://127.0.0.1:8000/formulario.html), completar y enviar.

## Pruebas realizadas

Se verificó el webhook de producción con dos envíos consecutivos, sin ejecutar el workflow manualmente entre uno y otro:

```text
POST http://localhost:5678/webhook/cargar-registro
200 {"message":"Workflow was started"}
```

Esto confirma que el workflow quedó activo y que el formulario puede cargar registros de forma continua.

## Seguridad

- La clave JSON de la cuenta de servicio **no se sube al repositorio**. El workflow exportado solo referencia las credenciales por su ID interno de n8n.
- Los mensajes del formulario se muestran con `textContent` (sin `innerHTML`), por lo que no hay inyección de HTML desde las respuestas.
- Este proyecto está pensado para ejecutarse **en local**. El webhook no tiene autenticación: cualquiera que conozca la URL podría enviarle registros.

### Para llevarlo a producción

- Proteger el nodo *Webhook* con autenticación (por ejemplo *Header Auth*) y restringir los orígenes permitidos.
- Validar los campos también dentro del workflow (formato de email, longitudes) y no solo en el navegador.
- Poner el endpoint detrás de HTTPS y limitar la cantidad de peticiones.
