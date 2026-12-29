# 🎓 CAP College Predictor – MHT-CET Cutoffs & Merit Rank Explorer

A full-stack college prediction, cutoff search, and CAP preference-list builder for **Maharashtra State CET Cell (MHT-CET) Engineering CAP** admissions. Built on a normalized **Supabase (PostgreSQL)** backend and a zero-build frontend deployed on **Vercel**.

---

## ✨ Key Features

* **College Predictor (`Safe` / `Moderate` / `Dream`):** Filters live multi-year CAP cutoffs by percentile, category (`OPEN`, `OBC`, `SEBC`, `SC`, `ST`, `VJ`, `NT-1/2/3`), gender, Home University (`H` / `O` / `S` seat allocation), special quotas (`TFWS`, `EWS`, `Defence`, `PWD`, `Minority`, `Orphan`), and institute type.
* **All College Cutoffs & Merit Rank Explorer:** Fast, server-side paginated search across ~200,000+ cutoff records by college name, DTE institute code, branch name, or choice code—sortable by **Cutoff Percentile** or **State General Merit Rank**.
* **PCB-Branch Signal Filter:** Includes a default-ON toggle (`Hide PCB branches`) to filter out PCB-eligible engineering programs (*Bio Technology*, *Food Technology*, *Agricultural Engineering*) where high-scoring MHT-CET PCB / NEET aspirants compete, with `PCB/PCM` badges when toggled off.
* **Per-Student Accounts & Cloud-Synced CAP List:** Powered by **Supabase Auth** and **Row Level Security (RLS)**. Each student's filter profile and ordered CAP preference list persist across devices, complete with betterment-order warnings (`Dream → Moderate → Safe`) and **CSV export**.

---

## 🏗️ Architecture & Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Data Extraction** | Python (`pdfplumber`, `openpyxl`, `ProcessPoolExecutor`) | Parallel coordinate-grid parser that extracts Institute codes, Choice codes, Categories, State Merit Ranks, and 7-decimal percentiles from official CET Cell CAP PDFs |
| **Database & API** | Supabase (PostgreSQL + PostgREST RPC) | Normalized schema (`institutes`, `branches`, `cutoffs`, `student_profiles`, `student_preferences`) with composite indexes and SQL RPC functions (`predict_student_colleges`, `search_cutoffs`, `get_filter_options`) |
| **Auth & Security** | Supabase Auth + Row Level Security (RLS) | Email/password student accounts isolated via `auth.uid() = user_id` policies |
| **Frontend & Hosting** | Vanilla HTML5 / CSS3 / JS + Supabase JS v2 on Vercel | Single-file, mobile-responsive web app with automatic CI/CD deploys from GitHub |

---

## 📊 Data Pipeline Highlights

* **Zero Silent Drops:** Recovers multi-page institute overflow blocks and alphanumeric branch choice codes that standard text scrapers miss.
* **Header & Grid Integrity:** Reconstructs wrapped category headers (e.g., `DEFRSEBC`, `PWDROBC`), splits adjacent status metadata, and pairs State General Merit Ranks with exact 7-decimal cutoff percentiles by bounding-box coordinates.
* **Server-Side Performance:** Replaces heavy client-side JSON bundles with indexed PostgreSQL RPC functions and `LIMIT`/`OFFSET` pagination for instant search on both desktop and mobile.

---

## 🚀 Setup & Deployment

### 1. Database Setup (Supabase)
1. Create a new project in [Supabase](https://supabase.com/).
2. Create the core tables (`institutes`, `branches`, `cutoffs`), student tables (`student_profiles`, `student_preferences`), RLS policies, and RPC functions (`get_filter_options`, `search_cutoffs`, `predict_student_colleges`) via the **SQL Editor**.
3. Load the extracted CAP cutoff datasets into `institutes`, `branches`, and `cutoffs`.
4. Under **Authentication → Sign In / Providers → Email**, configure email confirmation according to your testing or production preference.

### 2. Frontend Configuration
Open `index.html` and update your project credentials from **Project Settings → API**:

```javascript
const SUPABASE_URL      = "https://YOUR_PROJECT_REF.supabase.co";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_OR_PUBLISHABLE_KEY";
```

> **Security Note:** Only use the public `anon` / publishable key in `index.html`. Never expose your `service_role` key or database password in client code or commit them to GitHub.

### 3. Run Locally or Deploy on Vercel
* **Local:** Open `index.html` directly in a browser or serve it with VS Code **Live Server**.
* **Production:** Push `index.html` to your GitHub `main` branch and import the repository into [Vercel](https://vercel.com/) (Framework Preset: **Other**, Output Directory: `./`). Every push to `main` triggers an automatic redeployment.

---

## 📁 Repository Structure

```text
├── index.html        # Complete frontend (Auth, Predictor, Cutoffs Explorer, Preference Drawer)
├── .gitignore        # Excludes virtual environments, raw PDFs, spreadsheets, and DB upload scripts
└── README.md         # Project documentation
```

---

## ⚠️ Disclaimer

Cutoff ranks and percentiles are compiled from official Maharashtra State CET Cell CAP allotment notifications for reference and counseling preparation. Always verify final choice codes, seat matrices, and eligibility rules on the official CET Cell portal during live CAP rounds.