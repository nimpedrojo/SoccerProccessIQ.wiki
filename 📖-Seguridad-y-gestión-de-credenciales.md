El sistema maneja datos sensibles (credenciales de Gesdep, claves de Google Service Account, sesiones web).
Es imprescindible aplicar buenas prácticas de **seguridad y gestión de secretos**.

---

## 🔑 Variables de entorno

Todas las credenciales se definen en el archivo `.env`:

```env
# Panel de administración
PANEL_BASIC_USER=admin
PANEL_BASIC_PASS=contraseña_segura

# Conexión a Redis y Postgres
REDIS_URL=redis://default:password@host:6379
DATABASE_URL=postgresql://user:pass@host:5432/integracion

# Google Service Account
GCP_SA_JSON={...}
SHEETS_SPREADSHEET_ID=...

# Gesdep (opcional, si no se usa session cookie)
GESDEP_USER=...
GESDEP_PASS=...
```

⚠️ **Nunca** subir `.env` al repositorio.
El archivo `.env.example` sirve solo de referencia.

---

## 🔒 Credenciales de Gesdep

### Opción 1: Usuario/contraseña

* Guardar en `.env` → `GESDEP_USER`, `GESDEP_PASS`.
* Usar solo en **login inicial**.

### Opción 2: Cookies de sesión (preferida)

* Tras login con Playwright, exportar `storageState` (cookies + localStorage).
* Guardar en tabla `credentials`.
* **Cifrar antes de guardar** usando `crypto` en Node.js.

Ejemplo de cifrado AES-256:

```ts
import crypto from 'crypto';

const secret = process.env.CRED_SECRET!;

export function encrypt(data: string) {
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv('aes-256-gcm', Buffer.from(secret, 'hex'), iv);
  let encrypted = cipher.update(data, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  return { iv: iv.toString('hex'), data: encrypted, tag: cipher.getAuthTag().toString('hex') };
}
```

---

## 🔐 Claves de Google Service Account

* Se guardan en `GCP_SA_JSON` dentro del `.env`.
* No subir nunca el archivo JSON al repo.
* Rotar la clave cada 6–12 meses en Google Cloud.
* Compartir la hoja de Google Sheets **solo con el email de la SA**.

---

## 🔏 Acceso al panel web

* Protegido con **auth básica HTTP** (usuario/contraseña).
* Usar contraseñas largas y únicas.
* En despliegue, poner el panel tras **HTTPS** obligatorio.
* Opcional: restringir por IP o añadir **2FA** a futuro.

---

## 🛡️ Buenas prácticas

1. **Principio de mínimo privilegio** → solo dar permisos estrictamente necesarios (ej: Google Sheets → Editor solo en la hoja usada).
2. **Rotación periódica** → cambiar contraseñas de Gesdep y regenerar claves de Service Account.
3. **No persistir en texto plano** → cifrar sesiones/cookies en BD.
4. **Backups seguros** → encriptar backups de BD si contienen credenciales.
5. **Segregar entornos** → `.env` distintos para `dev`, `staging` y `prod`.

---

## 🔍 Checklist de seguridad

* [ ] `.env` está en `.gitignore`.
* [ ] Claves sensibles **no** están en repositorio.
* [ ] Contraseñas robustas para `PANEL_BASIC_USER/PASS`.
* [ ] Redis y Postgres gestionados → **no expuestos a internet**.
* [ ] HTTPS activado en el dominio del panel.
* [ ] Logs sanitizados (sin credenciales).
* [ ] Procedimiento de rotación documentado.


