Esta página muestra cómo se conectan las **pantallas del panel web** entre sí, definiendo el flujo de navegación que seguirán los usuarios (coordinadores, entrenadores, administradores).

---

## 🏠 Pantallas principales

1. **Inicio / Dashboard**

   * Lanzar scraping FutbolAragón.
   * Ver estado de colas.
   * Últimos jobs ejecutados.

2. **Cambios detectados (Diffs)**

   * Listado de partidos nuevos/modificados/eliminados.
   * Acciones: publicar en Gesdep, exportar a Sheets.

3. **Publicación en Gesdep**

   * Lista de partidos pendientes de publicar.
   * Botones de publicar, pausar, reanudar asistido.

4. **Sincronización con Google Sheets**

   * Importar hoja → BD.
   * Exportar BD → hoja.
   * Estado de sincronizaciones.

5. **Observabilidad**

   * Logs recientes.
   * Jobs fallidos.
   * Descarga de capturas/trace en errores.

---

## 🌐 Diagrama de navegación

```mermaid
flowchart TD
  A[🏠 Inicio / Dashboard]
  B[📊 Cambios detectados (Diffs)]
  C[📝 Publicación en Gesdep]
  D[📑 Sincronización con Google Sheets]
  E[🔍 Observabilidad / Logs]

  A --> B
  A --> C
  A --> D
  A --> E

  B --> C
  B --> D
  C --> E
```

---

## 🔄 Flujo de usuario típico

1. **Inicio**

   * El usuario lanza un scraping manual o espera al cron programado.

2. **Cambios detectados**

   * Revisa nuevos partidos o resultados modificados.
   * Decide qué hacer con ellos.

3. **Publicación en Gesdep**

   * Publica resultados directamente desde el panel.
   * Si ocurre un captcha, entra en modo asistido.

4. **Google Sheets**

   * Importa/exporta datos para compartir con entrenadores o directiva.

5. **Observabilidad**

   * Revisa logs y estado de trabajos.
   * Atiende errores en scraping o publicación.

---

## 📑 Roadmap visual de evolución

* **MVP (versión inicial)**

  * Inicio (scraping + estado colas).
  * Publicación manual en Gesdep.
  * Import/export Sheets básicos.

* **Versión 2**

  * Página de cambios detectados (diffs).
  * Panel de observabilidad (logs, fallos).

* **Versión 3**

  * Modo asistido con Playwright visible.
  * Dashboard avanzado con métricas y gráficas.

