El módulo de **automatización Gesdep** se encarga de **escribir datos en la plataforma gesdep.net**, simulando la interacción humana con su interfaz web.
Como no existe API pública, se utiliza **Playwright** en modo **RPA (Robotic Process Automation)**.

---

## 🔑 Flujo general

1. **Login**

   * Acceder a la página de inicio de sesión de Gesdep.
   * Completar usuario y contraseña.
   * Capturar tokens de sesión (cookies, CSRF).
   * Guardar sesión de forma cifrada para reuso.

2. **Navegación hasta el formulario deseado**

   * Ej: añadir resultado de un partido, registrar asistencia, etc.
   * Localizar los selectores relevantes.

3. **Rellenado de campos**

   * Usar datos normalizados de BD (`matches`, `teams`, etc.).
   * Completar inputs y selects en la página.

4. **Envío del formulario y validación**

   * Detectar mensaje de éxito (toast, banner, redirección).
   * Capturar errores (validación, campos faltantes).

5. **Registro en BD**

   * Guardar en `job_runs` estado de la ejecución.
   * Si falla, almacenar captura de pantalla y trace.

---

## 🛠️ Ejemplo de flujo de login

```ts
import { chromium } from 'playwright';

export async function loginGesdep({ user, pass }) {
  const browser = await chromium.launch({ headless: true });
  const context = await browser.newContext();
  const page = await context.newPage();

  await page.goto('https://gesdep.net/login');

  await page.fill('input[name="username"]', user);
  await page.fill('input[name="password"]', pass);
  await page.click('button[type="submit"]');

  await page.waitForLoadState('networkidle');

  // Validar login correcto
  if (await page.$('text=Credenciales incorrectas')) {
    throw new Error('Login fallido en Gesdep');
  }

  // Guardar cookies/sesión para reutilizar
  const storage = await context.storageState();
  return { browser, context, storage };
}
```

---

## 🔒 Seguridad de sesiones

* Guardar el `storageState` (cookies + localStorage) en la tabla `credentials`.
* **Cifrar** antes de almacenar (ej: con `crypto` y una clave en `.env`).
* Reutilizar la sesión en lugar de hacer login en cada job.
* Renovar si expira o Gesdep fuerza logout.

---

## ⚠️ Manejo de CAPTCHA / 2FA

* Si aparece un CAPTCHA o validación 2FA:

  * El worker pausa el job (`status = paused`).
  * El panel web mostrará la opción **“Reanudar asistido”**.
  * El operador abre un navegador **headful** y completa el paso manual.
  * Luego el job continúa automáticamente.

---

## 🧭 Ejemplo de escritura de resultado de partido

```ts
export async function registrarResultado(page, { matchId, golesLocal, golesVisitante }) {
  await page.goto(`https://gesdep.net/partidos/${matchId}/editar`);

  await page.fill('input[name="goles_local"]', String(golesLocal));
  await page.fill('input[name="goles_visitante"]', String(golesVisitante));
  await page.click('button.guardar');

  await page.waitForSelector('text=Guardado con éxito', { timeout: 5000 });
}
```

---

## 📊 Validación y logging

Cada ejecución debe:

* Registrar `job_run` en la BD.
* Guardar:

  * `status` = `"ok"` o `"error"`.
  * Captura (`screenshot.png`) en caso de error.
  * `trace.zip` opcional para depuración.

---

## ✅ Buenas prácticas

* **Idempotencia** → no registrar dos veces el mismo partido (usar claves naturales).
* **Reintentos** → hasta 3 intentos con backoff exponencial.
* **Ventanas de ejecución** → programar fuera de horas de máxima carga.
* **Tests de staging** → si Gesdep tiene entorno de pruebas, usarlo para validar cambios de selectores.

---

👉 Próxima página recomendada en la wiki: **📖 Guía de integración con Google Sheets** (cómo se configura la Service Account, ejemplos de import/export y mapeos).

