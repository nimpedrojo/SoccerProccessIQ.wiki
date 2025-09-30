El proyecto utiliza **PostgreSQL** como base de datos relacional para almacenar información normalizada y trazabilidad de procesos.

El esquema está gestionado con **Prisma**, pero puede adaptarse fácilmente a **Knex** u otro ORM.

---

## 📋 Tablas principales

### `competitions`

Contiene los torneos/ligas.

| Campo       | Tipo     | Notas                       |
| ----------- | -------- | --------------------------- |
| `id`        | String   | PK (UUID/cuid)              |
| `faId`      | String   | ID original en FutbolAragón |
| `name`      | String   | Nombre del torneo           |
| `season`    | String   | Ej: `"2025/2026"`           |
| `createdAt` | DateTime | Alta                        |
| `updatedAt` | DateTime | Última actualización        |

---

### `teams`

Equipos normalizados.

| Campo  | Tipo   | Notas                      |
| ------ | ------ | -------------------------- |
| `id`   | String | PK                         |
| `faId` | String | ID en FutbolAragón (único) |
| `name` | String | Nombre                     |

---

### `players` *(opcional, a futuro)*

Jugadores por equipo.

| Campo       | Tipo   | Notas                     |
| ----------- | ------ | ------------------------- |
| `id`        | String | PK                        |
| `faId`      | String | ID original si disponible |
| `teamId`    | String | FK → `teams.id`           |
| `name`      | String | Nombre completo           |
| `birthDate` | Date   | Opcional                  |

---

### `matches`

Partidos de competición.

| Campo           | Tipo     | Notas                               |
| --------------- | -------- | ----------------------------------- |
| `id`            | String   | PK                                  |
| `faId`          | String   | ID único en FutbolAragón            |
| `competitionId` | String   | FK → `competitions.id`              |
| `jornada`       | Int      | Número de jornada                   |
| `date`          | DateTime | Fecha/hora (si disponible)          |
| `homeTeamId`    | String   | FK → `teams.id`                     |
| `awayTeamId`    | String   | FK → `teams.id`                     |
| `score`         | String   | Ej. `"2-1"` o `null` si pendiente   |
| `status`        | String   | `"pendiente"`, `"jugado"`, etc.     |
| `urlFuente`     | String   | URL scrapeada de FutbolAragón       |
| `contentHash`   | String   | Hash del HTML para detectar cambios |

---

### `events` *(opcional, a futuro)*

Acciones dentro de un partido (goles, tarjetas…).

| Campo      | Tipo   | Notas                           |
| ---------- | ------ | ------------------------------- |
| `id`       | String | PK                              |
| `matchId`  | String | FK → `matches.id`               |
| `minute`   | Int    | Minuto de juego                 |
| `type`     | String | `"gol"`, `"amarilla"`, `"roja"` |
| `playerId` | String | FK → `players.id` (opcional)    |

---

## 📊 Tablas operativas

### `sync_jobs`

Definición de trabajos programados o manuales.

| Campo      | Tipo   | Notas                         |
| ---------- | ------ | ----------------------------- |
| `id`       | String | PK                            |
| `jobType`  | String | `"scrape"`, `"publish"`, etc. |
| `params`   | JSON   | Parámetros de ejecución       |
| `schedule` | String | Cron expression (opcional)    |

---

### `job_runs`

Ejecuciones de un trabajo.

| Campo        | Tipo     | Notas                           |
| ------------ | -------- | ------------------------------- |
| `id`         | String   | PK                              |
| `jobType`    | String   | Tipo de trabajo                 |
| `startedAt`  | DateTime | Inicio                          |
| `finishedAt` | DateTime | Fin                             |
| `status`     | String   | `"ok"`, `"error"`, `"retrying"` |
| `details`    | JSON     | Información de salida/logs/diff |

---

### `sheets_bindings`

Relación entre Google Sheets y tablas locales.

| Campo       | Tipo   | Notas                          |
| ----------- | ------ | ------------------------------ |
| `id`        | String | PK                             |
| `sheetName` | String | Nombre de la hoja              |
| `range`     | String | Ej. `"Hoja1!A1:D20"`           |
| `mapping`   | JSON   | Mapear columnas ↔ campos de BD |

---

### `credentials` *(opcional)*

Almacena sesiones/cookies cifradas para gesdep.net.

| Campo      | Tipo   | Notas                          |
| ---------- | ------ | ------------------------------ |
| `id`       | String | PK                             |
| `provider` | String | `"gesdep"`                     |
| `type`     | String | `"cookie"`, `"password"`, etc. |
| `data`     | JSON   | Contenido cifrado              |

---

## 🔄 Relaciones principales

```mermaid
erDiagram
  competitions ||--o{ matches : incluye
  teams ||--o{ matches : juega
  matches ||--o{ events : genera
  players ||--o{ events : participa
  teams ||--o{ players : tiene
  sync_jobs ||--o{ job_runs : ejecuta
```

---

## ✅ Ejemplos de consultas

### Obtener últimos resultados de un equipo

```sql
SELECT m.date, t1.name as local, t2.name as visitante, m.score
FROM matches m
JOIN teams t1 ON m.homeTeamId = t1.id
JOIN teams t2 ON m.awayTeamId = t2.id
WHERE (t1.name = 'Equipo X' OR t2.name = 'Equipo X')
  AND m.status = 'jugado'
ORDER BY m.date DESC
LIMIT 5;
```

### Ver diferencias detectadas en última ejecución de scraping

```sql
SELECT details
FROM job_runs
WHERE jobType = 'scrape'
ORDER BY startedAt DESC
LIMIT 1;
```

---

👉 Próxima página recomendada en la wiki: **📖 Manual de uso del panel web** (capturas, cómo lanzar jobs, ver diffs, resolver CAPTCHA/pausa asistida).

¿Quieres que prepare esa página también?
