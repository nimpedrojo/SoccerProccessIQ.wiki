El sistema se conecta con **Google Sheets** para usar hojas de cálculo como fuente de datos flexible y colaborativa.
Esto permite a entrenadores, coordinadores o directiva **editar datos en una hoja** y que el sistema los sincronice automáticamente con la base de datos o con Gesdep.

---

## 🔑 Configuración inicial

### 1. Crear un **Service Account**

1. Entra en [Google Cloud Console](https://console.cloud.google.com/).
2. Crea un **proyecto nuevo** o usa uno existente.
3. Activa la API de **Google Sheets**.
4. Crea una **Service Account** (IAM → Service Accounts).
5. Genera una **clave JSON** → descárgala.

---

### 2. Compartir la hoja con el Service Account

* Abre tu hoja de Google Sheets.
* Pulsa en **Compartir**.
* Introduce el email de la Service Account (ej: `mi-servicio@mi-proyecto.iam.gserviceaccount.com`).
* Dale permisos de **Editor**.

---

### 3. Variables de entorno

Copia el JSON en tu `.env` (ejemplo simplificado):

```env
GCP_SA_JSON={"type":"service_account","project_id":"...","private_key_id":"...","private_key":"-----BEGIN PRIVATE KEY-----\\n...\\n-----END PRIVATE KEY-----\\n","client_email":"mi-servicio@mi-proyecto.iam.gserviceaccount.com","client_id":"..."}
SHEETS_SPREADSHEET_ID=TU_ID_DE_HOJA
```

> El `SHEETS_SPREADSHEET_ID` está en la URL de la hoja:
> `https://docs.google.com/spreadsheets/d/<ID>/edit`

---

## 🛠️ Uso desde el sistema

### Leer un rango

```ts
import { readRange } from '../services/src/sheets';

const rows = await readRange('Hoja1!A2:D10');
console.log(rows);
```

### Escribir un rango

```ts
import { writeRange } from '../services/src/sheets';

await writeRange('Hoja1!A1:B2', [
  ['Equipo', 'Goles'],
  ['Equipo A', 3],
  ['Equipo B', 1],
]);
```

---

## 📊 Mapeo BD ↔ Sheets

En la tabla `sheets_bindings` se define cómo se conectan las hojas con las tablas internas.
Ejemplo:

| sheetName | range   | mapping (JSON)                                         |
| --------- | ------- | ------------------------------------------------------ |
| Hoja1     | A2:D100 | `{ "Equipo": "teams.name", "Goles": "matches.score" }` |

Esto permite:

* **Importar** → leer la hoja y actualizar la BD.
* **Exportar** → tomar datos de la BD y escribirlos en la hoja.

---

## ✅ Ejemplos de flujos

### Importar hoja → BD

1. El coordinador actualiza una hoja con la lista de jugadores.
2. El sistema lee el rango configurado.
3. Se normalizan los datos en `players`.

### Exportar BD → hoja

1. El sistema actualiza una hoja con los resultados de la última jornada.
2. Todos los entrenadores lo ven en tiempo real en Google Sheets.

---

## ⚠️ Buenas prácticas

* Mantener rangos **definidos** (ej: `A1:D20`) en lugar de usar la hoja completa.
* Usar nombres de columnas consistentes en el mapping.
* Validar que la hoja tiene permisos correctos (si no → error `PERMISSION_DENIED`).
* No almacenar claves sensibles en la hoja (solo datos deportivos).

---

👉 Próxima página recomendada en la wiki: **📖 Orquestación y Jobs programados**, explicando cómo se gestionan los cron jobs con BullMQ, cómo encadenar scraping → diff → publicación, y cómo configurar la frecuencia.

