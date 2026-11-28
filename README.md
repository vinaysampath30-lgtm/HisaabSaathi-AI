# 🎙️ HisaabSaathi AI — A Voice-Powered Work & Wage Assistant

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-Vite-3178C6?logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind"/>
  <img src="https://img.shields.io/badge/PWA-Offline_Ready-18B6A4" alt="PWA"/>
  <img src="https://img.shields.io/badge/Languages-5-orange" alt="Languages"/>
</p>

<p align="center"><b>Every hour counts. Every rupee matters.</b></p>

> HisaabSaathi AI helps daily-wage workers track **work hours, wages, advances and pending payments** by simply speaking in their own language. It is a mobile-first, voice-first, client-side web app: records stay on the user's device, with no backend, no account and no external LLM.

🌐 **Live demo:** https://hisaab-qeabrbzb.manus.space

---

## 📖 Table of Contents
[Problem](#-the-problem) · [Features](#-features) · [Tech Stack](#%EF%B8%8F-tech-stack) · [Accounting Rule](#-accounting-rule) · [Getting Started](#-getting-started) · [Project Structure](#-project-structure) · [Routes](#-routes) · [Privacy & Limits](#-privacy--limits) · [Roadmap](#-roadmap)

---

## 🎯 The Problem

Daily-wage workers such as construction, domestic and delivery workers usually keep no written record of the days they worked, the wages agreed, the advances taken and the amounts still unpaid. Disputes over pending wages are common, and most bookkeeping apps assume literacy, typing in English and a stable internet connection.

**HisaabSaathi AI** removes those barriers: speak a sentence, review the parsed record, confirm, and the ledger updates instantly.

> *"I worked for eight hours today, earned 600 rupees, and received 200 rupees as an advance."*
> → Hours **8** · Wage **₹600** · Advance **₹200** · Pending **₹400**

---

## ✨ Features

| Area | What it does |
|------|--------------|
| 🎤 **Voice assistant** | Speech-to-text via the browser Web Speech API, a rule-based command parser, spoken replies through Speech Synthesis, and a manual text fallback when voice is unsupported. Parsed records are **never saved until the user confirms**. |
| 🌍 **Multilingual** | English, हिन्दी, తెలుగు, தமிழ் and ಕನ್ನಡ across navigation, dashboard and assistant, with the choice persisted between sessions. |
| 📒 **Wage ledger** | Work records (date, employer, job, hours, wage, advance, payment received, notes) with search, filters, editing, delete confirmation and CSV export. |
| 💸 **Payment tracker** | Payments and advances with method (Cash, UPI, Bank transfer, Other) and a chronological timeline. Status shown as paid, partial or pending. |
| 🧑‍🔧 **Employer balances** | Employer-wise wages earned, money received and pending balance. |
| 📊 **Reports** | Month-selectable summary, weekly earnings bars, income trend and payment-status charts (Recharts). |
| 🔔 **Reminders** | Optional reminders for logging work and checking pending payments, with text derived from real records. |
| 🏢 **Business Mode** | Contractor ledger with a worker roster, a worker-consent acknowledgement, worker-wise totals, and weekly or monthly audit summaries exportable as CSV or printable from the browser. |
| 🧪 **Demo mode** | 12 sample workdays across multiple employers, kept isolated from real data, with a reset action. |
| ♿ **Low-literacy mode** | Large buttons and simplified, icon-led navigation. |
| 📴 **Offline / PWA** | Web manifest and a service worker that caches the app shell. |

---

## 🛠️ Tech Stack

| Domain | Technologies |
|--------|--------------|
| Frontend | React, TypeScript, Vite, React Router |
| Styling | Tailwind CSS 3.4, PostCSS, Lucide React icons |
| Charts | Recharts |
| Voice | Web Speech API (`SpeechRecognition`, `SpeechSynthesis`) |
| Storage | Browser `localStorage` (device-local) |
| Offline | Service Worker + Web App Manifest |
| Tooling | pnpm |

---

## 🧮 Accounting Rule

One rule is applied everywhere in the app:

```
Pending = Total wages earned − Total money received
```

Advances are a kind of money received, so they are included in *received* and are **never double-counted**. Answers and reports are calculated only from stored records, and the assistant never invents figures.

---

## 🚀 Getting Started

**Prerequisites:** Node.js 18+ and [pnpm](https://pnpm.io/).

```bash
# clone
git clone https://github.com/vinaysampath30-lgtm/HisaabSaathi-AI.git
cd HisaabSaathi-AI

# install dependencies
pnpm install

# start the dev server (http://localhost:3000)
pnpm dev

# type-check and build for production
pnpm build

# preview the production build
pnpm preview
```

> Voice input needs a browser that supports the Web Speech API (e.g. Chrome or Edge) and microphone permission. Without it, use the manual text box.

---

## 📁 Project Structure

```
HisaabSaathi-AI/
├── public/
│   ├── manifest.webmanifest   # PWA manifest
│   ├── manus-routes.json      # Route list
│   └── sw.js                  # Service worker (app-shell cache)
├── src/
│   ├── main.tsx               # Entry point + service worker registration
│   ├── App.tsx                # App shell, routes, pages, voice parser, i18n
│   ├── styles.css             # Styles
│   └── vite-env.d.ts
├── index.html
├── plan.md                    # Approved scope and design direction
├── TODO.md                    # Acceptance criteria
├── tailwind.config.js
├── postcss.config.js
├── vite.config.ts
├── tsconfig.json
└── package.json
```

---

## 🧭 Routes

`/` Home · `/onboarding` · `/dashboard` · `/voice` · `/records` · `/add` · `/payments` · `/employers` · `/reports` · `/reminders` · `/settings` · `/profile` · `/help` · `/business`

---

## 🔒 Privacy & Limits

- All records, preferences and reminders are stored **on this device only**. There is no cloud sync, and clearing browser data removes them.
- The onboarding login and OTP screen is a **demo UI** and does not verify real phone numbers.
- HisaabSaathi AI is a **personal recordkeeping aid**. It is not legal proof, certified payroll, or a guarantee of wage recovery.
- Business Mode has no shared access control, payroll processing or statutory and tax calculations. Identifiable worker records require a consent acknowledgement.

---

## 🗺️ Roadmap

- Optional cloud sync with real OTP login
- LLM-backed understanding of free-form speech
- Employer-facing payment confirmation
- Native app packaging

---

## 👥 Contributors

- [@vinaysampath30-lgtm](https://github.com/vinaysampath30-lgtm)

*Built as a hackathon project.*
