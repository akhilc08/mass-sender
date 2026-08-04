

# mass-sender

Envío masivo de correos electrónicos usando OAuth de Gmail o Outlook. Envía correos personalizados desde un archivo CSV o XLSX con limitación de tasa y soporte para modo de prueba.

## Características

- OAuth2 de Gmail y Outlook (sin almacenamiento de contraseñas)
- Soporte para entrada de archivos CSV y XLSX
- Retardo por correo para evitar límites de tasa
- Modo de prueba para previsualizar sin enviar
- Adjuntos de archivos opcionales a través de una carpeta `files/`
- Soporte para CC

## Configuración

```bash
npm install
```

Copia `.env.example` a `.env` y completa tus credenciales:

```bash
cp .env.example .env
```

### Gmail

```bash
node setup-gmail-auth.js
```

Sigue el flujo de OAuth. Tu token de actualización se guardará en `.env`.

### Outlook

```bash
node setup-outlook-auth.js
```

## Uso

```bash
node scripts/send-prewritten.js [options]
```

| Bandera | Predeterminado | Descripción |
|------|---------|-------------|
| `--input` | `contacts.csv` | Ruta al archivo CSV o XLSX |
| `--provider` | `gmail` | `gmail` u `outlook` |
| `--limit` | `9999` | Máximo de correos a enviar |
| `--delay` | `30` | Segundos entre envíos |
| `--cc` | — | Dirección CC para todos los correos |
| `--dry-run` | — | Previsualizar sin enviar |

**Ejemplos:**

```bash
# Ejecución de prueba para previsualizar
node scripts/send-prewritten.js --input example_emails.csv --dry-run

# Enviar vía Gmail con un retraso de 60s
node scripts/send-prewritten.js --input contacts.csv --delay 60

# Enviar vía Outlook, limitar a 20
node scripts/send-prewritten.js --provider outlook --limit 20
```

## Formato CSV

Consulta `example_emails.csv` como referencia. Columnas requeridas:

| Columna | Descripción |
|--------|-------------|
| `contact_email` | Dirección del destinatario (también funciona `email`) |
| `subject` | Asunto del correo |
| `body` | Cuerpo completo del correo (admite varias líneas) |

## Adjuntos

Coloca cualquier archivo en una carpeta `files/` en la raíz del proyecto; se adjuntarán automáticamente a cada correo.

## Variables de Entorno

| Variable | Descripción |
|----------|-------------|
| `SENDER_NAME` | Tu nombre para mostrar |
| `SENDER_EMAIL` | Tu dirección de envío |
| `GOOGLE_CLIENT_ID` | ID de cliente de Google OAuth |
| `GOOGLE_CLIENT_SECRET` | Secreto de cliente de Google OAuth |
| `GMAIL_REFRESH_TOKEN` | Token de actualización de Gmail (configurado por el script de instalación) |
| `AZURE_CLIENT_ID` | ID de cliente de la aplicación de Azure |
| `AZURE_CLIENT_SECRET` | Secreto de cliente de la aplicación de Azure |
| `OUTLOOK_REFRESH_TOKEN` | Token de actualización de Outlook (configurado por el script de instalación) |
