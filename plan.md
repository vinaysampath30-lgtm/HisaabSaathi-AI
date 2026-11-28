# HisaabSaathi AI — Implementation Plan

## Product scope and assumptions

Build the requested mobile-first, voice-first wage-recordkeeping application as a client-side React website. It runs without a backend: records, preferences, and reminders stay in the browser on this device. No cloud sync, real OTP, or external LLM is configured. Individual and business records remain device-local. The app must state that this is a recordkeeping aid, not legal proof or a wage-recovery guarantee. Parsed worker work records require review and explicit save confirmation. Business mode is a small-contractor ledger, not payroll processing or a shared multi-user service.

## Implementation approach

Use React with TypeScript and Vite, Tailwind CSS, Lucide React, and Recharts. Keep structured locale dictionaries for English, Hindi, Telugu, Tamil, and Kannada. Store worker/work/payment data in browser local storage. Apply one accounting rule everywhere: pending = wages earned − all money received; advances are a kind of received money and never counted twice. Answers and reports are calculated only from records.

Provide individual worker tracking plus a separate Business Mode for contractors to register worker names, record workdays and agreed wages, capture receipts/advances, see worker-wise earned/received/pending balances, and preserve consent by requiring a worker-consent acknowledgement before adding identifiable records. Business audit reports offer a selectable weekly or monthly period, summarize worker/day/hour/wage/payment/advance/pending figures and period totals, and export a CSV suitable for spreadsheet review; the user can also print/save a formatted report from the browser. Include the selected period and export generation date, but never imply the output is certified payroll or legal proof.

Keep the existing voice flow, voice/manual fallback, rule-based assistant, weekly/monthly charts, reminders, onboarding, demo dataset, CSV work history export, and PWA/offline shell. Clearly disclose device-local storage and no cloud sync. No server, database, or secret key is needed.

## Project structure

- `src/app/`: app shell, routes, navigation, responsive layouts.
- `src/components/`: reusable panels, forms, dialog and feedback UI.
- `src/features/records/`: worker records, payments, ledger calculations and exports.
- `src/features/business/`: business-mode worker roster, consent acknowledgement, wage entries and weekly/monthly audit reports.
- `src/features/assistant/`: voice adapters, command parsing, record review and data-grounded answers.
- `src/features/reports/`: individual month summaries and chart aggregation.
- `src/i18n/`: locale dictionaries and persisted language selection.
- `src/storage/`: device-local records and demo separation.
- `public/`: route manifest, app manifest and service worker.
- `plan.md`, `TODO.md`: approved scope and complete acceptance criteria.

## Design direction

Three uncommon style alternatives considered: **Monsoon Ledger / 0.06**, **Workshop Signal / 0.03**, **Coastal Night Market / 0.08**. Choose **Monsoon Ledger**: contemporary Indian fintech editorial, clear ledger-like panels, navy trust surfaces, warm light cards, and River Teal (`#18B6A4`) for voice/progress, with green/amber/red payment states. Use stacked mobile cards and spacious desktop workspace; large, forgiving buttons; concise respectful language; short 160–240 ms transitions; reduced-motion support. Use DM Sans/Manrope with Noto Sans fallbacks. Signature motifs are sound-ring microphone, ledger slips, and earned/received/pending balance bars. Brand is grounded, reassuring, capable. Headline “Every hour counts. Every rupee matters.” Wordmark mark: an H ledger-column form joined by a sound-wave stroke.

## Review boundary

The user approved the client-side app scope. Business Mode and audit-period report exports are now included. Multi-user access control, backend payroll, statutory/tax calculations, and cloud synchronization remain out of scope.
