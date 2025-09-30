
# 🌐 Guía de despliegue en la nube

Esta guía explica cómo desplegar la aplicación para que sea accesible desde internet, usando un proveedor de **hosting de contenedores** con servicios gestionados de **Postgres** y **Redis**.

---

## 📋 Requisitos previos

* Cuenta en un proveedor compatible (ejemplos: [[Render](https://render.com/)](https://render.com), [[Railway](https://railway.app/)](https://railway.app), [[Fly.io](https://fly.io/)](https://fly.io), [[AWS Lightsail](https://aws.amazon.com/lightsail/)](https://aws.amazon.com/lightsail/)).
* Docker (para construir imágenes en local o CI/CD).
* Acceso al repositorio en GitHub (o GitLab).

---

## 🏗️ Infraestructura mínima en la nube

* **App Web (API + Panel)**
  → Ejecuta el servidor Express en puerto `3000`.

* **Worker**
  → Procesa colas BullMQ, hace scraping y RPA.

* **PostgreSQL gestionado**
  → Base de datos transaccional.

* **Redis gestionado**
  → Colas y coordinación de jobs.

* **Dominio + HTTPS**
  → El proveedor suele dar un subdominio HTTPS gratis (ej: `https://tuapp.onrender.com`).
  Opcional: configurar dominio propio.

---

## 🚀 Pasos de despliegue

### 1. Crear servicios gestionados

En tu proveedor:

* **Postgres** → guarda la URL de conexión.
* **Redis** → guarda la URL de conexión.

Ejemplo de conexión:

```
DATABASE_URL=postgresql://user:pass@host:5432/integracion?schema=public
REDIS_URL=redis://default:pass@host:6379
```

---

### 2. Configurar secretos en el proveedor

Define como **environment variables**:

* `PORT=3000`
* `PANEL_BASIC_USER` / `PANEL_BASIC_PASS`
* `DATABASE_URL` (desde Postgres gestionado)
* `REDIS_URL` (desde Redis gestionado)
* `GCP_SA_JSON` (contenido del Service Account de Google, en formato JSON)
* `SHEETS_SPREADSHEET_ID`

---

### 3. Desplegar API + Panel

Crea un servicio web (ejemplo con Render):

* Build command:

  ```bash
  npm install && npm run build
  ```
* Start command:

  ```bash
  npm run start:web
  ```
* Puerto: `3000` (Render detecta automáticamente).

---

### 4. Desplegar Worker

Crea un servicio de tipo **background worker** en el proveedor:

* Build command:

  ```bash
  npm install && npm run build
  ```
* Start command:

  ```bash
  npm run start:worker
  ```

El worker comparte el mismo repositorio, pero ejecuta el proceso de colas.

---

### 5. Migrar la base de datos en la nube

Ejecuta el comando de migración Prisma apuntando a la DB gestionada:

```bash
DATABASE_URL="postgresql://..." npm run db:push
```

Puedes hacerlo desde tu máquina local o configurando un job temporal en el proveedor.

---

### 6. Probar despliegue

* API de salud: `https://TU_DOMINIO/health` → debería responder `{ ok: true }`.
* Panel: `https://TU_DOMINIO/panel` → pide auth básica.

---

### 7. Configurar tareas programadas (cron jobs)

En Render o Railway:

* Configura un **cron job** que llame a tu API `/jobs/run` con parámetros cada noche.
* Alternativa: usa `repeat` de BullMQ (ya soportado en los workers).

---

## 🔒 Consideraciones de seguridad

* Usa **usuarios distintos** para Postgres y Redis (no `root`).
* Cambia `PANEL_BASIC_USER` / `PASS` por valores robustos.
* No expongas Redis ni Postgres a internet (solo accesibles desde los servicios internos).
* Cifra `GCP_SA_JSON` en variables de entorno, nunca en el repo.

---

## 📈 Observabilidad

* Logs: disponibles desde el panel del proveedor.
* Alertas: configura notificaciones por email/webhook cuando un worker falla.
* Opcional: añade endpoint `/metrics` para Prometheus/Grafana.

---

👉 Próximos pasos: crear en la wiki la página **📖 Esquema de base de datos** con detalle de tablas (`competitions`, `teams`, `matches`, etc.) y ejemplos de consultas.

