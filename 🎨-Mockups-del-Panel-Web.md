Esta página define una **guía de diseño inicial** del panel web de integración.
Los mockups muestran pantallas principales, flujos de usuario y componentes clave.

---

## 🏠 Pantalla principal: Panel de inicio

```plaintext
------------------------------------------------------
| 🏟️ Integración FutbolAragón ↔ Gesdep ↔ Sheets       |
------------------------------------------------------

[🔄 Lanzar scraping FutbolAragón]
  Temporada: [2025/2026________]
  Categoría: [Preferente_______]
  Jornada:   [5__]   [ Ejecutar ]

Resultado Job:
{ "jobId": "abc123", "enqueued": true }

------------------------------------------------------

[📊 Estado de colas]
  waiting: 0   active: 1   completed: 23   failed: 2
  [ 🔄 Actualizar estado ]

------------------------------------------------------

[📝 Últimos jobs ejecutados]
  #id      Tipo       Estado     Fecha
  abc123   scrape     OK         2025-09-30 02:15
  abc122   publish    Error      2025-09-29 23:05
  abc121   scrape     OK         2025-09-29 02:15
```

---

## 📊 Pantalla de diffs detectados (fase M5)

```plaintext
------------------------------------------------------
| 📊 Cambios detectados en FutbolAragón               |
------------------------------------------------------

Nuevos partidos:
 - Jornada 6: Zaragoza vs Huesca (12/10/2025)

Resultados modificados:
 - Match #xyz:
   Antes: 2-1
   Después: 2-2

Partidos eliminados:
 - Jornada 4: Partido amistoso CDX vs CDY

[ ✅ Publicar en Gesdep ]   [ 📤 Exportar a Sheets ]
```

---

## ✍️ Pantalla de publicación en Gesdep (RPA)

```plaintext
------------------------------------------------------
| 📝 Publicación en Gesdep                            |
------------------------------------------------------

Partidos pendientes de publicar:
  [ ] Jornada 5 - Zaragoza 2 : 1 Huesca
  [ ] Jornada 5 - Teruel 0 : 0 Ejea

[ ▶️ Publicar seleccionados ]   [ ⏸️ Pausar / Reanudar asistido ]

Estado actual:
  Última publicación: OK (2025-09-30 03:10)
  Próxima programada: 2025-10-01 03:00
```

---

## 📑 Pantalla de sincronización con Google Sheets

```plaintext
------------------------------------------------------
| 📑 Sincronización con Google Sheets                 |
------------------------------------------------------

[📥 Importar hoja → BD]
  Hoja: Hoja1  | Rango: A2:D20  | Última importación: 2025-09-28

[📤 Exportar BD → Hoja]
  Hoja: Hoja2  | Rango: A1:F50  | Última exportación: 2025-09-29

Estado:
  Importaciones: 12   Exportaciones: 8
```

---

## 🔐 Pantalla de login (auth básica HTTP)

> ⚠️ Esta pantalla la gestiona el navegador al usar **auth básica**.
> No habrá UI dedicada de login en la primera versión.
> A futuro puede evolucionar a un **formulario propio con JWT**.

---

## 🎨 Guía visual de diseño

* **Estilo minimalista**, similar a Bootstrap 5 (cards, botones primarios/ secundarios).
* **Layout responsive** (columna única en móviles, dos columnas en escritorio).
* **Colores suaves** (azul/gris claro).
* **Íconos** (lucide-react o fontawesome):

  * 🔄 para acciones,
  * 📊 para estadísticas,
  * 📝 para formularios,
  * 📑 para hojas,
  * ⚠️ para alertas.
* **Tipografía**: system-ui (ej: Segoe UI, Roboto).
* **Cards** → cada bloque en caja con borde redondeado y título.

---

## 🗂️ Próximos pasos en diseño

1. Definir **componentes reutilizables** (Card, Table, Button).
2. Crear **tema visual** (paleta de colores y espaciados).
3. Pasar a un prototipo clickable en Figma o similar si el proyecto crece.

