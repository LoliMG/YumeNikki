<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b0a1f,50:2a2160,100:8b7cf6&height=220&section=header&text=YumeNikki%20%E5%A4%A2%E6%97%A5%E8%A8%98&fontSize=56&fontColor=f5e9c8&fontAlignY=36&desc=A%20dream%20journal%20for%20dreams%2C%20lucidity%20and%20waking%20life&descAlignY=58&descSize=18&animation=fadeIn" width="100%" alt="YumeNikki" />

<img src="https://img.shields.io/badge/React-20232a?style=for-the-badge&logo=react" alt="React" />
<img src="https://img.shields.io/badge/Vite-20232a?style=for-the-badge&logo=vite" alt="Vite" />
<img src="https://img.shields.io/badge/Express-20232a?style=for-the-badge&logo=express" alt="Express" />
<img src="https://img.shields.io/badge/PostgreSQL-20232a?style=for-the-badge&logo=postgresql" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Recharts-20232a?style=for-the-badge" alt="Recharts" />
<img src="https://img.shields.io/badge/Tested_with-Vitest_&_node:test-8b7cf6?style=for-the-badge" alt="Tests" />

</div>

**YumeNikki** (夢日記, "dream diary") is a web app to record, explore and analyze your dreams, track how your lucid dreaming develops, and connect what happens at night with your waking life.

When you wake up, dream memories fade fast. Writing them down trains your recall, makes dreams more vivid and is the first step towards **lucid dreaming**. YumeNikki goes beyond a plain notebook and organizes that practice around a few key tools.

---

## 🔮 Features

<table>
<tr>
<td width="50%" valign="top">

### 📝 Dream chronicle
Log the story of each dream with characters, places, symbols, notes from your day and a gallery for sketches and illustrations.

### 🌗 Lucidity & consciousness
Dream incubation (an intention before sleep, checked in the morning), lucidity level from 1 to 5, vividness, dream type (*shadow, premonitory, guide visit, astral…*), the dream's message and an action to take while awake.

### ✨ Synchronicities
Record real-life events and coincidences that a dream anticipated. The app calculates how long it took for them to happen.

### 📖 Personal symbol glossary
Your own dictionary of symbols and what they mean to you, with search, filters and an automatic count of how often each one appears in your dreams.

</td>
<td width="50%" valign="top">

### 🏷️ Tags
Eight default tags plus your own custom tags, which you can archive.

### 🌌 Real-time astronomy engine
Calculates the **moon phase** (8 phases) and the **zodiac sign** for each night at 03:00 local time, using `astronomy-engine` and adjusting for daylight saving time.

### 🩸 Cycle tracking (optional)
Optional menstrual cycle tracking, shown on the calendar and compared with your dream types in the stats.

### 📊 Dream analytics
Interactive charts: dream types, evolution over time, a lunar radar and time-of-night distribution.

### 🛡️ Privacy first
Your dreams are yours: a legal and privacy center at `/legal` and a clear commitment that your entries are **never used to train AI**.

</td>
</tr>
</table>

> 📚 Full feature guide (in Spanish): [`docs/FUNCIONALITIES.md`](docs/FUNCIONALITIES.md)

---

## 🛠️ Tech stack

| Area | How it's done |
|---|---|
| **Frontend** | React 18 + Vite, React Router v6, Bootstrap 5 + Sass with a dark cosmic theme and an interactive canvas starfield background |
| **Charts & icons** | Recharts (donut, area and radar charts) and Lucide React |
| **HTTP client** | A single `fetch` helper that sends credentials with every request |
| **Backend** | Node.js + Express (ES modules), organized in layers: `route → controller → service → DAL` |
| **Database** | PostgreSQL (`pg`) with a connection pool and parameterized queries; schema in `Server/database/schema.sql` |
| **Auth** | JWT in secure `httpOnly` cookies (with a Bearer header fallback), passwords hashed with bcrypt |
| **Astronomy** | `astronomy-engine` for moon phases and zodiac signs |
| **Files** | Multer uploads for dream illustrations through a storage adapter that also deletes them when they're no longer needed |
| **Security** | Helmet, restrictive CORS, rate limiting per IP and validation with Zod |
| **Tests** | Backend with the Node.js test runner and Supertest; frontend with Vitest + React Testing Library |

---

## 🚀 Run it locally

**1. Database (Docker)**
```bash
docker-compose up -d
```
Starts PostgreSQL on port `5434`. Then load the schema from [`Server/database/schema.sql`](Server/database/schema.sql) into the `yume_nikki` database.

**2. Install and start**
```bash
npm run install-all   # installs Server and Client dependencies
npm run dev           # starts the API and the React app together
```

The app runs at `http://localhost:5173`. The server needs a `.env` file with the database connection (`DATABASE_URL` or `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`), `JWT_SECRET` and `CLIENT_URL`; the client uses `VITE_API_URL`.

**3. Tests**
```bash
npm test   # runs the backend and frontend test suites
```

---

## 📁 Project structure

```text
YumeNikki/
├── Client/                     # React + Vite frontend
│   └── src/
│       ├── components/         # Logo, Navbar, CosmicBackground, UI components
│       ├── pages/              # Home (calendar), Dreams, Stats, Profile, Legal
│       ├── routes/             # Public and protected routes
│       └── __tests__/          # Frontend tests (Vitest)
├── Server/                     # Express API
│   ├── database/               # schema.sql
│   ├── middlewares/            # verifyToken, uploads, error handler
│   ├── modules/                # user, dream, synchronicity, glossary, tag, dayNote, menstrual, stats
│   ├── utils/                  # Moon calculations and JWT
│   └── tests/                  # Backend tests (node:test)
├── docs/                       # Feature guide and architecture notes (in Spanish)
└── docker-compose.yml          # Local PostgreSQL
```

---

## 📚 More documentation (in Spanish)

- 📖 [Feature guide](docs/FUNCIONALITIES.md): every module and tool in detail.
- 🏛️ [Architecture](docs/ARQUITECTURA.md): the 4-layer flow, transactions, storage and security decisions.

---

<div align="center">

Made by **Loli Mariscal**
<br/>
[Portfolio](https://loli-mariscal.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/loli-mariscal-gonzalez-466416330) · [GitHub](https://github.com/LoliMG)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8b7cf6,50:2a2160,100:0b0a1f&height=100&section=footer" width="100%" alt="" />

</div>
