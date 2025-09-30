El sistema depende de **scraping web**, **automatización RPA** y **sincronización de datos**.
Es fundamental contar con un plan de **QA (Quality Assurance)** que combine pruebas unitarias, integradas y end-to-end.

---

## 🎯 Objetivos de QA

* Validar que los **scrapers** extraen datos correctos aun cuando cambie el HTML.
* Garantizar que los **robots RPA** (Gesdep) siguen funcionando tras cambios en la interfaz.
* Asegurar la **idempotencia** de los jobs → un mismo scraping no duplica datos.
* Comprobar el **manejo de errores** (timeouts, 429, captchas, etc.).
* Verificar la **integración completa**: FutbolAragón → BD → Gesdep/Sheets.

---

## 🧩 Tipos de pruebas

### 1. **Pruebas unitarias**

* Funciones puras (ej: normalización de nombres de equipos).
* Librerías de soporte (`utils`, parsers).
* Framework sugerido: **Jest** o **Vitest**.

Ejemplo:

```ts
test('normaliza nombres de equipos', () => {
  expect(normalizeTeamName("C.D. Zaragoza ")).toBe("Zaragoza");
});
```

---

### 2. **Pruebas de scraping (Playwright)**

* Ejecutar scrapers contra **HTML mockeado** en lugar de la web real.
* Guardar **fixtures** con ejemplos de páginas de FutbolAragón.
* Validar que el parser extrae correctamente partidos, equipos, resultados.

Ejemplo:

```ts
test('parsea jornada desde HTML de fixture', () => {
  const html = fs.readFileSync('__fixtures__/jornada5.html', 'utf8');
  const partidos = parsePartidos(html);
  expect(partidos.length).toBeGreaterThan(0);
});
```

---

### 3. **Pruebas RPA Gesdep**

* Usar entorno **staging** de Gesdep si existe.
* Automatizar login con credenciales de prueba.
* Validar:

  * Login correcto.
  * Manejo de error de credenciales.
  * Rellenado de un formulario de partido.

Ejemplo:

```ts
test('login gesdep correcto', async () => {
  const { storage } = await loginGesdep({ user: "demo", pass: "demo" });
  expect(storage.cookies.length).toBeGreaterThan(0);
});
```

---

### 4. **Pruebas de resiliencia**

Simular condiciones adversas:

* **429 Too Many Requests** → forzar reintentos.
* **Timeout** → confirmar que el job se marca como `failed`.
* **Error de red** → probar reconexiones.

---

### 5. **Pruebas end-to-end (E2E)**

* Lanzar un scraping real.
* Detectar DIFF.
* Publicar en Gesdep (staging).
* Exportar a Google Sheets.
* Verificar logs y `job_runs`.

Estas pruebas se ejecutan en **staging**, nunca en producción.

---

## 🔄 Automatización de pruebas

* **CI/CD**: configurar GitHub Actions para:

  * Linter + unit tests en cada push.
  * Scraper tests contra fixtures.
  * RPA tests opcionales (solo en entorno seguro).

Ejemplo de workflow:

```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm install
      - run: npm test
```

---

## 📊 Reportes de QA

* **JUnit** o **Allure** → exportar resultados de tests.
* **Playwright Trace Viewer** → revisar ejecuciones fallidas.
* **Coverage** → medir qué porcentaje del código está cubierto.

---

## ⚠️ Buenas prácticas

* Mantener **fixtures actualizados** cuando cambie la web de FutbolAragón.
* Nunca usar **credenciales reales** en tests automáticos.
* Diferenciar claramente entornos:

  * `dev` → pruebas locales.
  * `staging` → E2E controlados.
  * `prod` → solo observabilidad.


