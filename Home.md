# 🏟️ Proyecto de Integración FutbolAragón ↔ Gesdep ↔ Google Sheets

## 📌 Objetivo

Este proyecto conecta **fuentes de datos de fútbol amateur** con las herramientas de gestión y análisis usadas en el club:

* **Lectura** de información desde [[futbolaragon.com](https://www.futbolaragon.com/)](https://www.futbolaragon.com) (clasificaciones, jornadas, resultados).
* **Escritura** de datos en [[gesdep.net](https://gesdep.net/)](https://gesdep.net) (gestión de equipos y partidos).
* **Sincronización** bidireccional con **Google Sheets** para usar hojas como fuente de datos flexible y colaborativa.

El sistema **automatiza flujos repetitivos** que hoy requieren interacción manual y poco eficiente.

---

## 🏗️ Arquitectura básica

* **API + Panel (Express + Node.js)**
  Panel web sencillo para lanzar trabajos, ver estado y logs.

* **Workers (BullMQ + Playwright)**
  Ejecutan scrapers (lectura FutbolAragón) y automatizaciones RPA (escritura Gesdep).

* **Servicios auxiliares**

  * Conector Google Sheets (lectura/escritura).
  * Normalizador de datos (detectar cambios, diffs).

* **Infraestructura**

  * Redis → colas y coordinación de jobs.
  * PostgreSQL → almacenamiento de entidades normalizadas y logs de ejecución.
  * Docker Compose → entorno local (Redis + Postgres).

---

## ⚙️ Flujo principal

```mermaid
flowchart LR
  FA[📖 FutbolAragón] -->|scraping| W(👷 Workers)
  GS[📊 Google Sheets] <--> |conector| W
  W -->|escritura RPA| GD[📝 Gesdep]
  W -->|estado/logs| DB[(🗄️ PostgreSQL)]
  UI[🖥️ API + Panel] <--> W
  UI <--> DB
```

---

## 🚀 Roadmap inicial

1. **M1 — Base del proyecto**
   Configuración Node.js + TS, estructura carpetas, linters, logging.

2. **M2 — Infra de datos y colas**
   PostgreSQL + Prisma, Redis + BullMQ.

3. **M3 — API + Panel mínimo**
   Endpoints básicos, panel HTML con auth.

4. **M4 — Scraper FutbolAragón**
   Playwright + Cheerio, parseo partidos.

5. **M5 — Normalización y DIFF**
   Comparar cambios y persistir en BD.

6. **M6 — Automatización Gesdep (RPA)**
   Login, envío de formularios, validación.

7. **M7 — Google Sheets Connector**
   Import/export a hojas.

8. **M8+** — Orquestación, observabilidad, despliegue y documentación.

---

## 📂 Estructura del repositorio

```
/api        → API + panel web
/workers    → Scrapers y automatización (Playwright)
/services   → Conectores y lógica auxiliar (Sheets, normalizador)
/db         → Esquema Prisma, migraciones
/prisma     → schema.prisma
/infra      → Infra local (docker-compose)
/docs       → Documentación y guías
```

---

## 🔑 Principios del proyecto

* **Automatización segura** → Respetar términos de uso, límites de carga y evitar bloqueos.
* **Idempotencia** → Cada job debe poder reintentarse sin duplicar datos.
* **Transparencia** → Logs claros, panel simple y documentación accesible.
* **Escalabilidad** → Diseño preparado para crecer (nuevos orígenes/destinos de datos).

---

👉 Próximos pasos: añadir páginas en la wiki con:

* Guía de **instalación local**.
* Guía de **despliegue en la nube**.
* Detalle de **esquema de base de datos**.
* Manual de **uso del panel**.

