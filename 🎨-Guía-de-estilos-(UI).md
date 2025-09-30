Esta guía define la **paleta de colores**, **tipografía** y **principios de diseño** que usará el panel web.
El objetivo es mantener una interfaz **clara, funcional y coherente** con el uso del sistema por coordinadores y entrenadores.

---

## 🌈 Paleta de colores

| Rol          | Color HEX                  | Uso principal                          |
| ------------ | -------------------------- | -------------------------------------- |
| Primario     | `#2563eb` (azul)           | Botones principales, enlaces           |
| Secundario   | `#64748b` (gris azulado)   | Botones secundarios, texto de apoyo    |
| Fondo        | `#f8fafc` (gris muy claro) | Fondo general de la app                |
| Card / Panel | `#ffffff` (blanco)         | Bloques de contenido                   |
| Éxito (OK)   | `#16a34a` (verde)          | Mensajes de éxito, estados completados |
| Error (Fail) | `#dc2626` (rojo)           | Mensajes de error, jobs fallidos       |
| Advertencia  | `#f59e0b` (amarillo)       | Alertas, validaciones pendientes       |
| Info         | `#0ea5e9` (celeste)        | Mensajes informativos                  |

---

## 🔠 Tipografía

* **Fuente base**: `system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif`
  👉 se adapta al SO/navegador, asegurando legibilidad.

* **Jerarquía de texto**:

  * Títulos (h1, h2): tamaño grande, `font-weight: 600`.
  * Texto normal: tamaño base (16px), `font-weight: 400`.
  * Notas/ayudas: tamaño reducido (14px), color secundario.

Ejemplo CSS con Tailwind:

```css
.text-title { @apply text-xl font-semibold text-gray-900; }
.text-subtitle { @apply text-lg font-medium text-gray-700; }
.text-body { @apply text-base text-gray-800; }
.text-muted { @apply text-sm text-gray-500; }
```

---

## 🖼️ Componentes UI básicos

* **Cards**

  ```css
  .card {
    @apply bg-white shadow rounded-2xl p-4;
  }
  ```

* **Botones**

  * Primario (azul sólido)
  * Secundario (gris bordeado)
  * Destructivo (rojo)

  Ejemplo con Tailwind:

  ```css
  .btn-primary { @apply bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700; }
  .btn-secondary { @apply border border-gray-400 text-gray-700 px-4 py-2 rounded-lg hover:bg-gray-100; }
  .btn-danger { @apply bg-red-600 text-white px-4 py-2 rounded-lg hover:bg-red-700; }
  ```

* **Tablas**

  ```css
  .table {
    @apply w-full text-left border-collapse;
  }
  .table th { @apply bg-gray-100 px-3 py-2 font-semibold; }
  .table td { @apply border-t px-3 py-2; }
  ```

---

## 📐 Principios de diseño

* **Consistencia** → mismos colores y estilos en toda la app.
* **Jerarquía visual clara** → los botones principales deben destacar sobre secundarios.
* **Responsividad** → usar grid/flex, diseño fluido para móviles.
* **Accesibilidad**:

  * Contraste AA mínimo (ej: azul `#2563eb` sobre blanco).
  * Textos nunca menores de 14px.
  * Botones con área de clic ≥ 44px.

---

## 📊 Ejemplo de layout

```plaintext
-----------------------------------------------------
| Header (azul primario)                            |
|   Logo / Título                                   |
-----------------------------------------------------
| Sidebar (opcional futuro) | Contenido principal   |
|                           |   Cards              |
|                           |   Botones            |
-----------------------------------------------------
| Footer (gris claro)                               |
```


