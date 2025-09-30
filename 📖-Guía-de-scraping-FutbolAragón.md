El **scraper de FutbolAragón** permite obtener información de competiciones, jornadas y partidos directamente desde la web oficial.
Dado que la página **no ofrece API**, se utilizan **Playwright + Cheerio** para automatizar la navegación y parsear el HTML.

---

## 🌍 Construcción de URLs

FutbolAragón organiza los datos mediante **parámetros en la URL**.
Algunos ejemplos típicos (los valores pueden cambiar según temporada/categoría):

* Página de una competición:

  ```
  https://www.futbolaragon.com/index_new.php?datos=liga&id=12345
  ```

* Página de una jornada concreta:

  ```
  https://www.futbolaragon.com/index_new.php?datos=liga&id=12345&jornada=5
  ```

* Clasificación:

  ```
  https://www.futbolaragon.com/index_new.php?datos=clasificacion&id=12345
  ```

> 🔎 **Nota:** Los IDs (`id=12345`) identifican cada liga/competición.
> Puedes obtenerlos explorando la web o guardándolos tras el primer scraping.

---

## 🏗️ Flujo del scraper

1. **Construir URL** con temporada, categoría y jornada.
2. **Abrir página con Playwright**:

   * Bloquear imágenes, anuncios y recursos innecesarios.
   * Esperar a que cargue la tabla de partidos.
3. **Extraer HTML** con `page.content()`.
4. **Parsear con Cheerio** para obtener filas de la tabla.
5. **Normalizar datos**:

   * Fecha/hora.
   * Equipo local y visitante.
   * Marcador (si está disponible).
   * Estado del partido (pendiente, jugado, aplazado…).
6. **Guardar en BD** → tabla `matches`, relacionando con `teams` y `competitions`.
7. **Calcular hash del HTML** → permite detectar cambios en resultados sin reprocesar todo.

---

## 📊 Datos extraíbles

* **Competición**: nombre, temporada, ID.
* **Partidos**: fecha, jornada, equipos, marcador, estado, URL fuente.
* **Clasificación** *(opcional)*: puntos, victorias, empates, derrotas, goles a favor/en contra.

---

## 🧭 Buenas prácticas

* **Rate limiting**: máximo 1–2 requests/segundo para no sobrecargar el sitio.
* **Respetar robots.txt y Términos de Uso**.
* **Cachear resultados** en la BD y solo volver a pedir páginas si cambia el `hash`.
* **Evitar scraping masivo en horas punta** (ej: justo tras partidos de domingo).

---

## ⚠️ Limitaciones

* El HTML puede cambiar sin previo aviso → requiere ajustar selectores.
* No todos los partidos tienen siempre datos completos (ej: horarios pendientes).
* Puede haber **bloqueos anti-bot** (CAPTCHA o cambios de estructura).
* No se recomienda usar scraping para cargas muy frecuentes → solo para sincronizaciones periódicas.

---

## 🛠️ Ejemplo de código

```ts
import { chromium } from 'playwright';
import * as cheerio from 'cheerio';

async function scrapeJornada({ ligaId, jornada }) {
  const url = `https://www.futbolaragon.com/index_new.php?datos=liga&id=${ligaId}&jornada=${jornada}`;
  const browser = await chromium.launch({ headless: true });
  const page = await (await browser.newContext()).newPage();

  await page.route('**/*', (route) => {
    const type = route.request().resourceType();
    if (['image','font','media','stylesheet'].includes(type)) return route.abort();
    route.continue();
  });

  await page.goto(url, { waitUntil: 'domcontentloaded' });

  const $ = cheerio.load(await page.content());
  const partidos = [];

  $('table.partidos tr').each((_, el) => {
    const cols = $(el).find('td');
    if (cols.length > 0) {
      partidos.push({
        fecha: $(cols[0]).text().trim(),
        local: $(cols[1]).text().trim(),
        visitante: $(cols[2]).text().trim(),
        marcador: $(cols[3]).text().trim() || null,
      });
    }
  });

  await browser.close();
  return partidos;
}
```

---

👉 Próxima página recomendada en la wiki: **📖 Guía de automatización Gesdep (RPA)**, explicando cómo se hace login, cómo mapear campos del formulario y cómo manejar captchas/errores.
