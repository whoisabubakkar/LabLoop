# 🔁 LabLoop

**Rent. Share. Buy. Sell. Exchange.**
A campus marketplace that keeps electronics and microcontroller gear in circulation — featuring **read-only Google Gemini AI condition audits**, **working demo videos**, **token-protected contact unlocking**, and a **multimodal AI inventory assistant**.

---

## 📌 Description

LabLoop is a web platform where university students list electronics hardware they own (microcontrollers, sensors, test equipment, power & actuators, components) so classmates can **rent, buy, sell, share, or exchange** it on campus. Every listing can include guided angle photos, a short functional demo video, and a tamper-resistant **Gemini AI condition rating**. An integrated **AI inventory chatbot** accepts plain-language requests (or component photos) and returns live PostgreSQL listings or partner store coupon fallbacks directly in the chat.

**Suggested topics:** `react` `typescript` `vite` `tailwindcss` `framer-motion` `fastapi` `postgresql` `gemini-ai` `google-genai` `marketplace` `chatbot` `tool-calling` `jwt` `campus` `electronics`

---

## 🎯 The Problem

| | |
|---|---|
| **Cost** | Boards, sensors, and scopes add up, but projects need them for weeks — not years. |
| **Waste** | Working hardware sits idle in drawers after a course or thesis ends. |
| **Discovery & Trust** | Facebook groups offer no search, no availability tracking, no condition verification, and expose students' contact info publicly. |

**Target users:** undergraduates, graduate researchers, and project teams (EEE, CSE, and related departments).

## 💡 The Solution

LabLoop creates a **campus gear loop**: *Search or ask AI → Inspect AI rating & demo video → Unlock contact / Request → Meet → Return.*

| | Searchable | Condition Verified | Demo Video | Rent / Share / Swap | AI Search + Photo Lookup |
|---|:-:|:-:|:-:|:-:|:-:|
| Facebook groups | ✗ | ✗ | ✗ | ✗ | ✗ |
| Generic marketplace | ✓ | ✗ | Rare | ✗ | ✗ |
| Lab stock | ✗ | ✓ | ✗ | ✗ | ✗ |
| **LabLoop** | ✓ | ✓ | ✓ | ✓ | ✓ |

---

## ✨ Key Features

### Modern Campus Marketplace UI
- **Viridis-Derived Light & Dark Theme** — WCAG AA verified design tokens, `Space Grotesk` + `Inter` typography, frosted glass header, and persistent theme toggle.
- **Lazy-Loaded Motion** — Uses `framer-motion` (`LazyMotion` + async `domAnimation` chunk) for smooth spring tab indicators, lightbox zoom, and step transitions without bloating the initial bundle.
- **Rich Discovery & Filtering** — Bento hero showcase (live inventory stats + demo video badges), quick-category icon bar, `With Demo Video` filter, active filter chips, sorting, and **Grid / Compact List** view switcher.
- **Keyboard Friendly** — `⌘K` / `Ctrl+K` or `/` focuses search; arrow keys and `Esc` navigate the fullscreen media lightbox, tabs, modals, and dropdowns.

### Lab Gear Demo Video Uploads
- **Proof-of-Working Clips** — Attach an optional short video per listing (power-on LED, OLED boot screen, sensor readout, servo sweep).
- **Limits & Compatibility** — `1` video per listing (MVP), max **60 seconds**, max **50 MB**. Primary formats: **MP4** and **WebM**. **MOV** is accepted with a browser compatibility warning (optional H.264 MP4 transcoding when `ENABLE_MOV_TRANSCODE=true` and `ffmpeg` is installed).
- **Client-Side Checks & Poster Capture** — Validates format, size, and duration and captures a JPEG poster frame in the browser (no server-side `ffmpeg` required).
- **Streaming Upload & Range Seeking** — Backend streams uploads in 1 MB chunks, verifies file magic bytes (rejects spoofed files), and serves clips with HTTP `Range` (`206 Partial Content`) support. Frontend shows real upload progress via XHR.
- **Unified Media Theater** — Switch between `Photos` and `Demo Video` tabs, open a fullscreen `MediaLightbox`, and upload/replace/remove clips as the listing owner.

### Read-Only Gemini AI Image Condition Rating
- **Angle-Labeled Inspection** — Upload 1–3 guided photos (`front`, `back`, `angled_pins`). Each photo is sent with its angle label to **Google Gemini** (`gemini-3.8-flash` via the official `google-genai` SDK with fallback chain).
- **Auto-Grade with Guardrails** — Automatically runs after a **`~3s` debounce** when photos change (capped at **3 automatic runs** per draft session), plus a manual **Analyze / Re-grade** button and a **non-blocking submit-time fallback**.
- **Structured Audit Report** — Overall `0–10` score, tier label (`Mint` / `Excellent` / `Good` / `Fair` / `Poor` / `Broken`), confidence %, 4-metric breakdown (`Physical Integrity`, `Pins & Connectors`, `Cleanliness & Wear`, `Completeness`), severity-tagged defects (`minor` / `moderate` / `critical`), summary, and recommended handoff checks.
- **Tamper-Resistant Trust** — AI ratings are **read-only** and verified on submit using HMAC-signed grade tokens bound to the uploaded photo hashes. Owners can add separate **`Owner Condition Notes`** and trigger **Re-grade with AI** at any time.
- **Guided 3-Step Listing Studio** — Split-pane workflow (`Media → AI Rating → Details`) with animated AI scan-beam overlay, circular `ScoreGauge`, and a **sticky live marketplace preview**.

### Multimodal AI Inventory Assistant
- **Natural Language + Photo Lookup** — Ask *"Find an ESP32 to rent"* or upload a photo of an electronics component to identify it and search live campus listings.
- **Tool Calling + Partner Fallback** — Queries PostgreSQL via `search_inventory` and falls back to `get_partner_fallback` to suggest partner store links with pre-applied, copyable LabLoop coupon codes when gear is unavailable on campus.

### Campus Trust, Tokens & Dashboard
- **Token-Gated Contact Unlock** — Owners' phone numbers and Messenger handles stay masked until a requester spends **20 LabLoop tokens** (new users start with `50`). Unique `(buyer_id, item_id)` ledger prevents double-charging.
- **Specialty Add-Ons & Rental Reminders** — Optional extra-fee offerings (e.g., pre-flashed firmware, jumper kits), approve/reject/return workflow, due dates, and pre-expiration **Due Soon / Overdue** banners.
- **Tabbed Dashboard** — Manage `Incoming Requests`, `Outgoing Requests`, and **`My Listings`** with KPI cards, visual status timelines (`Pending → Approved → Returned`), AI rating badges, and video management shortcuts.

---

## 🚀 What Makes LabLoop Different (USP)

1. **Tamper-Resistant AI Condition Grading**: angle-labeled visual audits with 4-metric breakdowns, read-only scores, and working demo video proof.
2. **Grounded AI Inventory Assistant**: plain-language *and* photo-based lookup backed by live PostgreSQL tool calling and partner coupon fallbacks.
3. **Campus Privacy & Trust**: student profiles, refundable deposits, and 20-token masked contact unlocking to prevent spam.

---

## 🏗️ System Architecture

```text
Browser (React 19 + Vite 8 + Tailwind v4 + lazy framer-motion)
        │  HTTPS / REST + Multipart Uploads (XHR progress)
        ▼
Optional Cloudflare Tunnel
        │
        ▼
FastAPI (JWT auth, media streaming, AI tools) ───► PostgreSQL (psycopg v3, JSONB, TIMESTAMPTZ)
        │                                       └──► Local static uploads (images + Range videos)
        ▼
Google Gemini API (google-genai · gemini-3.8-flash)
  ├── Condition Grading (angle-labeled structured Pydantic JSON + HMAC token)
  └── Inventory Chatbot (search_inventory & get_partner_fallback tool calling)
```

---

## 🧰 Tech Stack

| Layer | Technology | Why |
|---|---|---|
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS v4, `framer-motion` (lazy-loaded) | Reusable UI system, fast builds, lean initial bundle |
| **Backend** | Python, FastAPI, SQLAlchemy 2.0, Pydantic v2 (`pydantic-settings`), PyJWT | Async API, strict validation, auto-generated Swagger docs |
| **Database** | PostgreSQL (`psycopg[binary]` v3) | Reliable relational schema with `JSONB` & `TIMESTAMPTZ` |
| **AI** | Google Gemini (`google-genai`, `gemini-3.8-flash`) | Fast multimodal photo inspection & tool-calling chat |
| **DevOps** | Local Ubuntu dev + optional Cloudflare Tunnel | Free HTTPS exposure for demos |

---

## 📁 Project Structure

```text
LabLoopProject/
├── backend/
│   ├── core/            # config.py (pydantic-settings) & security.py (JWT/bcrypt)
│   ├── db/              # session.py, init_db.py, seed.py, migrations/
│   ├── models/          # User, Item, ItemPhoto, ItemVideo, ContactUnlock, Request, PartnerLink, Review
│   ├── routers/         # auth.py, items.py, transactions.py, ai_chat.py
│   ├── schemas/         # Pydantic v2 schemas
│   ├── services/        # gemini_service.py & media_service.py
│   ├── static/uploads/  # Seed images + ignored user uploads & videos/
│   ├── .env.example
│   ├── main.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── api/         # Centralized API client + XHR upload progress
│   │   ├── components/  # Navbar, Footer, ItemCard, VideoUploader, AIConditionAuditCard, AIChatWidget, ui/
│   │   ├── context/     # Auth, Theme, Toast contexts
│   │   ├── pages/       # MarketplacePage, ItemDetailPage, CreateListingPage, DashboardPage
│   │   ├── types/       # Shared TypeScript interfaces
│   │   └── utils/       # imageCompression.ts, videoValidation.ts, format.ts
│   ├── package.json
│   └── vite.config.ts
├── schema.dbml          # PostgreSQL ER diagram in DBML
├── start-labloop.sh     # Local helper (PostgreSQL + tmux backend/frontend)
└── stop-labloop.sh      # Stops local tmux sessions
```

---

## 🗄️ Data Model & Security

- **Entities:** `users`, `items`, `item_photos`, `item_videos`, `contact_unlocks`, `requests`, `partner_links`, `reviews` (see [schema.dbml](schema.dbml)).
- Hashed passwords (`bcrypt`) and **JWT** authentication.
- Read-only AI condition fields verified via **HMAC-signed grade tokens** bound to photo digests.
- Video upload protections: chunked streaming size cap (`50 MB`), duration cap (`60s`), and **magic-byte container verification**.
- Chatbot tools are **read-only, parameterized SQLAlchemy queries** — cannot mutate or leak private contact details.
- Owner contact info stays masked until unlocked via the `contact_unlocks` ledger.

---

## 🗺️ Modules & Milestones

| Phase | Module | Scope | Status |
|:-:|---|---|:-:|
| 1 | Foundation | PostgreSQL schema, JWT auth, demo seeding | ✅ |
| 2 | Core | Listings, search, filters, Viridis light/dark UI | ✅ |
| 3 | Transactions | Requests, deposits, 20-token contact unlock, due-soon reminders | ✅ |
| 4 | AI & Media | Gemini photo condition rating, demo video uploads, AI chatbot & partner links | ✅ |

## ⚠️ Risks & Mitigation

| Risk | Mitigation |
|---|---|
| Late or missing returns | Refundable deposits, due-soon/overdue banners, and transaction tracking |
| Spoofed/oversized video uploads | Client validation + backend chunked streaming & magic-byte checks |
| AI score tampering or downtime | Read-only HMAC-verified scores, non-blocking submit fallback, rate limits, 3-run auto-grade cap |
| Local hosting uptime | Optional Cloudflare Tunnel for demos; deployable to cloud VPS later |

## 🔭 Roadmap

- [ ] Video-assisted Gemini functional checks (verify power-on/display from demo clips)
- [ ] In-browser webcam demo recording (`MediaRecorder` API)
- [ ] Post-transaction reviews UI & reputation badges
- [ ] Push notifications for due dates & requests
- [ ] Campus lab-stock integration & mobile app

---

## ⚙️ Getting Started

**Prerequisites:** Python 3.11+, Node.js 20+, PostgreSQL 14+ (with a `labloop` database), and a **Google Gemini API key**. *(Optional: `ffmpeg` only if enabling server-side `.mov` → `.mp4` transcoding.)*

```bash
# 1. Clone
git clone https://github.com/whoisabubakkar/LabLoop
cd LabLoop

# 2. Backend
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # set DATABASE_URL, GEMINI_API_KEY, JWT_SECRET
python db/init_db.py
python db/seed.py
uvicorn main:app --reload --port 8000   # Swagger docs at http://localhost:8000/docs

# 3. Frontend
cd ../frontend
npm install
npm run dev                 # App at http://localhost:5173
```

**Upgrading an existing database:**
```bash
psql "postgresql://postgres:postgres@localhost:5432/labloop" \
  -f backend/db/migrations/001_add_item_videos_and_ai_metadata.sql
```

**Linux helper scripts:**
```bash
./start-labloop.sh          # Starts PostgreSQL + backend & frontend tmux sessions
./stop-labloop.sh           # Stops tmux sessions
```

**Optional: public HTTPS via Cloudflare Tunnel**
```bash
cloudflared tunnel --url http://localhost:5173
```

### Demo Accounts (from `backend/db/seed.py`)

| Name | Email | Password | Starter Tokens |
|---|---|---|---|
| Alex Chen | `alex.chen@campus.edu` | `password123` | `50` |
| Maya Patel | `maya.patel@campus.edu` | `password123` | `50` |

### Key Environment Variables (`backend/.env`)

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | — | Required (`postgresql+psycopg://...`) |
| `GEMINI_API_KEY` | — | Required Google Gemini API key |
| `GEMINI_MODEL` | `gemini-3.8-flash` | Primary Gemini model |
| `JWT_SECRET` | — | Required secret for JWTs & signed AI grade tokens |
| `CORS_ORIGINS` | `http://localhost:5173` | Allowed frontend origins |
| `MAX_VIDEO_BYTES` | `52428800` | Max video upload size (`50 MB`) |
| `MAX_VIDEO_DURATION_SECONDS` | `60` | Max video duration (`60s`) |
| `ENABLE_MOV_TRANSCODE` | `false` | Optional `.mov` → `.mp4` transcode via `ffmpeg` |

---

## 🔌 API Overview

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `POST` | `/api/auth/register` | Register student account (`50` tokens) | Public |
| `POST` | `/api/auth/login` | Sign in and obtain JWT | Public |
| `GET` | `/api/auth/me` | Current user profile & token balance | Required |
| `GET` | `/api/items` | List/filter (`search`, `category`, `listing_type`, `status`, `owner_id`, `has_video`) | Optional |
| `GET` | `/api/items/{item_id}` | Listing details, media, AI audit & masked/unmasked contact | Optional |
| `POST` | `/api/items` | Create listing with photos, optional demo video & AI rating | Required |
| `POST` | `/api/items/grade-condition` | Grade 1–3 angle-labeled photos & return signed `grade_token` | Public |
| `POST` | `/api/items/{item_id}/grade` | Re-run Gemini AI condition audit on stored photos | Owner |
| `PATCH` | `/api/items/{item_id}/notes` | Update separate editable `owner_condition_notes` | Owner |
| `POST` | `/api/items/{item_id}/videos` | Upload or replace listing demo video (+ poster) | Owner |
| `DELETE` | `/api/items/{item_id}/videos/{video_id}` | Delete demo video and stored files | Owner |
| `POST` | `/api/items/{item_id}/unlock-contact` | Spend 20 tokens to unlock owner phone/Messenger | Required |
| `POST` | `/api/requests` | Submit rental, sale, share, or exchange request | Required |
| `GET` | `/api/requests` | List requests (`role=all\|requester\|owner`) | Required |
| `GET` | `/api/requests/due-soon` | Active rentals due soon or overdue | Required |
| `PATCH` | `/api/requests/{request_id}/status` | Approve, reject, or mark returned | Owner |
| `POST` | `/api/ai/chat` | Multimodal Gemini inventory assistant + partner fallback | Public |
| `GET` | `/health` | Health check | Public |

---

## 👥 Team

| Name | Student ID |
|---|---|
| Md. Mahabub Hossain | 0112230137 |
| Mahadin Islam | 0112230380 |
| Abu Bakkar | 0112230090 |
| Suriya Islam | 011221553 |

*Course project: Software Engineering Lab, Section E.*
*Course Instructor: Zobaer Ibn Razzaque.*

---

**Less waste. Lower cost. Faster projects.**
