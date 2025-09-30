# ⚙️ Guía de instalación local

Esta guía explica cómo poner en marcha el proyecto **en tu máquina local** para desarrollo y pruebas.

---

## 📋 Requisitos previos

* **Node.js** v20+
  👉 Recomendado: instalar con [[nvm](https://github.com/nvm-sh/nvm)](https://github.com/nvm-sh/nvm).

* **npm** o **pnpm** (npm viene con Node).

* **Docker** + **Docker Compose**
  👉 Para levantar Redis y Postgres en local.

* **GitHub CLI (`gh`)** (opcional, para automatizar issues).

---

## 🛠️ Pasos de instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/TU_ORG/tu-repo.git
cd tu-repo
```

---

### 2. Instalar dependencias

```bash
npm install
```

Esto instalará dependencias del proyecto, incluido **Playwright**.
Al terminar, instala también los navegadores de Playwright:

```bash
npx playwright install
```

---

### 3. Configurar variables de entorno

Copia el archivo de ejemplo y edítalo:

```bash
cp .env.example .env
```

Configura:

* Puerto de la API/panel.
* Credenciales básicas para el panel.
* Conexiones a Redis y Postgres.
* Claves de **Google Service Account** y **Spreadsheet ID**.

---

### 4. Levantar servicios locales

Usa Docker Compose para levantar Redis y Postgres:

```bash
docker compose up -d redis postgres
```

Verifica que estén corriendo:

```bash
docker ps
```

---

### 5. Preparar base de datos

Aplica el esquema inicial con Prisma:

```bash
npm run db:push
```

Esto creará tablas y modelos básicos en Postgres.

---

### 6. Ejecutar servicios en modo desarrollo

En **dos terminales separadas**:

```bash
npm run dev:web     # Arranca la API + panel
npm run dev:worker  # Arranca los workers (scraping, RPA)
```

---

### 7. Probar API y panel

* Abre en el navegador: [http://localhost:3000/health](http://localhost:3000/health)
  → debería responder `{ ok: true }`.

* Accede al **panel web**: [http://localhost:3000/panel](http://localhost:3000/panel)
  👉 te pedirá usuario/contraseña configurados en `.env`.

---

### 8. Lanzar un scraping de prueba

Desde el panel:

* Introduce temporada, categoría y jornada de prueba.
* Pulsa **Ejecutar**.
* Observa resultados en la cola y logs.

---

## 🔍 Troubleshooting

* **Error de conexión a Postgres** → confirma que `docker compose up` está corriendo y `.env` apunta a `localhost:5432`.
* **Redis no disponible** → comprueba `docker ps` y que `REDIS_URL` sea `redis://localhost:6379`.
* **Playwright error de dependencias** → ejecuta:

  ```bash
  npx playwright install --with-deps
  ```
* **No entra al panel** → revisa credenciales `PANEL_BASIC_USER` y `PANEL_BASIC_PASS`.

---

👉 Próximos pasos: ver la [[📖 Guía de despliegue en la nube](https://chatgpt.com/c/Gu%C3%ADa-de-despliegue-en-la-nube.md)](./Guía-de-despliegue-en-la-nube.md) (pendiente).

