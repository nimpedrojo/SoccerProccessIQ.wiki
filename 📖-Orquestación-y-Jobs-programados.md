El sistema utiliza **BullMQ + Redis** para gestionar colas de trabajo y programar tareas periódicas.
Esto permite controlar la **frecuencia de scraping**, la **publicación de datos en Gesdep** y la **sincronización con Google Sheets** de forma fiable y escalable.

---

## 🧩 Conceptos clave

* **Queue (cola)** → agrupa trabajos de un mismo tipo (ej: `scrape:futbolaragon`).
* **Job (trabajo)** → unidad de ejecución (ej: “Scraping jornada 5 de Preferente”).
* **Worker** → proceso que ejecuta los jobs de la cola.
* **QueueEvents** → escucha eventos (`completed`, `failed`, etc.).
* **Repeatable jobs** → trabajos que se programan de forma recurrente (cron).

---

## 📦 Colas principales

1. **`scrape:futbolaragon`**

   * Obtiene datos de FutbolAragón.
   * Periodicidad: configurable (ej: cada noche a las 02:00).

2. **`publish:gesdep`**

   * Envía datos procesados a Gesdep.
   * Se ejecuta solo si el scraper detectó cambios.

3. **`sync:sheets`**

   * Lee/escribe datos de Google Sheets.
   * Puede programarse (ej: cada hora) o lanzarse manualmente.

---

## 🔄 Flujo encadenado típico

```mermaid
flowchart LR
  A[⏰ Cron job] --> B[scrape:futbolaragon]
  B -->|genera DIFF| C[normalizador]
  C -->|si hay cambios| D[publish:gesdep]
  C -->|opcional| E[sync:sheets]
  B -->|logs| DB[(Postgres job_runs)]
```

1. Se lanza scraping (manual o programado).
2. Se comparan datos nuevos con los existentes (DIFF).
3. Si hay cambios → se encola job en `publish:gesdep`.
4. En paralelo, se actualizan hojas de Google Sheets si está configurado.
5. Se registran los resultados en `job_runs`.

---

## ⏰ Programación de jobs

Ejemplo con BullMQ:

```ts
import { Queue } from 'bullmq';
import Redis from 'ioredis';

const connection = new Redis(process.env.REDIS_URL!);

const scrapeQueue = new Queue('scrape:futbolaragon', { connection });

await scrapeQueue.add(
  'scrape',
  { temporada: '2025/2026', categoria: 'Preferente' },
  { repeat: { cron: '0 2 * * *' } } // todos los días a las 02:00
);
```

---

## 📊 Monitorización

* **Cola vacía o atascada** → revisar logs del worker.
* **Job fallido** → almacenado en `job_runs` con `status = "error"`.
* **Reintentos** → configurados con backoff exponencial.
* **Panel web** → muestra estado de las colas y permitirá relanzar jobs.

---

## ⚠️ Buenas prácticas

* **Frecuencia razonable**: scraping 1–2 veces/día suele ser suficiente.
* **Dependencias claras**: `publish:gesdep` debe depender del DIFF para evitar duplicados.
* **Ventanas horarias**: programar scraping fuera de horas pico (ej: madrugada).
* **Alertas**: configurar notificaciones si hay más de N fallos seguidos.
* **Dead Letter Queue**: mover jobs que fallan repetidamente para revisión manual.

---

## ✅ Ejemplos de cron recomendados

* Scraping de FutbolAragón → `0 2 * * *` (02:00 todos los días).
* Publicación a Gesdep → inmediatamente después del scraping si hay cambios.
* Sincronización con Sheets → cada 60 min (`0 * * * *`).

---

👉 Próxima página sugerida en la wiki: **📖 Observabilidad y logs**, con detalles de cómo revisar logs, capturas de pantalla/trace en fallos, y cómo configurar métricas y alertas.

