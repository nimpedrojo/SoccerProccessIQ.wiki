El panel web es la interfaz mínima para interactuar con el sistema sin necesidad de usar la terminal.
Permite **lanzar scrapers**, **consultar estado de las colas** y, en el futuro, **resolver manualmente captchas o validar acciones**.

---

## 📌 Acceso al panel

* URL por defecto en local: [http://localhost:3000/panel](http://localhost:3000/panel)
* En despliegue: `https://TU_DOMINIO/panel`

### 🔑 Autenticación

* Usuario y contraseña definidos en `.env`:

  ```env
  PANEL_BASIC_USER=admin
  PANEL_BASIC_PASS=loquesea
  ```
* Se utiliza **auth básica HTTP** → el navegador te pedirá credenciales al entrar.

---

## 🏠 Vista principal

Al abrir el panel verás:

### 1. **Bloque: Lanzar scraping FutbolAragón**

* Campos a rellenar:

  * `Temporada` → ej: `2025/2026`
  * `Categoría` → ej: `Preferente`
  * `Jornada` → ej: `1`
* Botón **Ejecutar** → encola un job en `scrape:futbolaragon`.
* Resultado: muestra el `jobId` en la cola.

---

### 2. **Bloque: Estado de colas**

* Botón **Actualizar** → consulta el endpoint `/jobs/status`.
* Muestra estadísticas:

  * `waiting` → jobs en espera.
  * `active` → jobs en ejecución.
  * `completed` → completados.
  * `failed` → fallidos.

Ejemplo:

```json
{
  "waiting": 0,
  "active": 1,
  "completed": 12,
  "failed": 2
}
```

---

## 📸 Flujos de uso habituales

### 🔍 Lanzar un scraping manual

1. Rellenar temporada/categoría/jornada.
2. Pulsar **Ejecutar**.
3. Ver respuesta con `jobId`.
4. Revisar logs del worker en consola o en `job_runs` de BD.

---

### ⚠️ Resolver un CAPTCHA o login asistido (futuro)

* Cuando el worker detecte un **captcha** o **2FA** en gesdep.net:

  * El job pasará a estado `paused`.
  * Desde el panel aparecerá un botón **“Reanudar asistido”**.
  * Al pulsarlo, el sistema abrirá un navegador **headful** (visible) en el servidor/local para que el operador complete el paso manual.
  * Una vez resuelto, el worker continuará automáticamente.

*(Este flujo está planificado, aún no implementado en el esqueleto inicial).*

---

### 📊 Consultar diferencias (DIFFs) detectadas

*(Fase M5)*

* Se añadirá un bloque **“Cambios detectados”** en el panel.
* Permitirá ver partidos nuevos o resultados modificados respecto a la última ejecución.
* Ejemplo esperado:

```json
{
  "nuevos": [ { "jornada": 3, "local": "Equipo A", "visitante": "Equipo B" } ],
  "cambiados": [ { "matchId": "abc123", "antes": "2-1", "después": "2-2" } ]
}
```

---

## 🛠️ Troubleshooting desde el panel

* **Error 401** → revisa credenciales en `.env`.
* **No carga el panel** → confirma que `npm run dev:web` está corriendo y el puerto es accesible.
* **Jobs no avanzan** → verifica que el **worker** esté arrancado (`npm run dev:worker`) y Redis esté disponible.

---

👉 Próxima página sugerida en la wiki: **📖 Guía de scraping FutbolAragón** (cómo se construyen las URLs, qué datos se extraen, limitaciones y buenas prácticas).

