La observabilidad es clave para entender **qué está ocurriendo en el sistema**, detectar errores y garantizar que los datos se están sincronizando correctamente entre FutbolAragón, Gesdep y Google Sheets.

---

## 📝 Logging

Se utiliza [**[pino](https://github.com/pinojs/pino)**](https://github.com/pinojs/pino) y [**[pino-http](https://github.com/pinojs/pino-http)**](https://github.com/pinojs/pino-http) para generar logs estructurados en formato JSON.

### Ejemplo de log

```json
{
  "time": "2025-09-30T02:15:20.123Z",
  "level": "info",
  "msg": "Scraping completado",
  "job_run_id": "abc123",
  "queue": "scrape:futbolaragon",
  "duration_ms": 5321
}
```

### Buenas prácticas

* **Correlación por job** → cada ejecución lleva un `job_run_id`.
* **Nivelado**:

  * `info` → eventos normales (inicio, fin de job).
  * `warn` → situaciones anómalas pero no críticas.
  * `error` → fallos en scraping, RPA o conexión externa.

---

## 📸 Evidencias en fallos

Cuando un worker falla:

1. Se guarda un **screenshot** (`error.png`).
2. Se guarda un **trace** (`trace.zip`) de Playwright (opcional).
3. Se registra en `job_runs` → `status = "error"` + `details`.

Esto facilita reproducir y depurar el fallo.

Ejemplo en `details`:

```json
{
  "error": "Selector .resultado no encontrado",
  "screenshot": "/traces/job_abc123.png",
  "trace": "/traces/job_abc123.zip"
}
```

---

## 📊 Métricas

El sistema puede exponer un endpoint `/metrics` compatible con **Prometheus**:

* `jobs_completed_total{queue="scrape:futbolaragon"}`
* `jobs_failed_total{queue="publish:gesdep"}`
* `job_duration_seconds_bucket{queue="scrape:futbolaragon"}`

Esto permite integrarse con **Grafana** o servicios gestionados de monitorización.

---

## 📧 Alertas

Configura alertas básicas:

* **Job fallido repetido** → notificar por email o webhook.
* **Más de X fallos consecutivos** en `scrape` o `publish`.
* **Tiempo de ejecución anómalo** (ej: scraping > 60s).

Opciones:

* Usar el sistema de alertas del proveedor (Render, Railway, Fly).
* O integrar con Slack/Discord via Webhooks.

---

## 👀 Panel de observabilidad

### API `/jobs/status`

Muestra número de jobs en cola, completados y fallidos.

### API `/diffs/latest` *(fase M5)*

Permite ver últimos cambios detectados en FutbolAragón.

### Futuro

Un dashboard con:

* Últimos jobs ejecutados.
* Jobs fallidos recientes.
* Estado de colas y workers.

---

## ⚠️ Buenas prácticas

* **Sanitizar logs**: nunca guardar contraseñas ni tokens.
* **Rotación de logs**: en despliegue, configurar almacenamiento (máx. 7–14 días).
* **Nivel adecuado**: no abusar de `debug` en producción.
* **Monitorizar Redis y Postgres** además del propio sistema.

