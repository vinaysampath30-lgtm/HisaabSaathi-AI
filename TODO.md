# HisaabSaathi AI — Outcomes and Acceptance Criteria

## Landing, onboarding, navigation, and privacy
- Provide a responsive landing page with the HisaabSaathi AI logo, Home, Features, How it Works, About, Login/Get Started, a language selector, the headline “Your Work. Your Wages. Your Voice.”, the supplied subheading, Start Tracking and Try Voice Assistant actions, and a worker/voice/wage visual. Describe feature capabilities rather than inventing real-world statistics.
- Include feature cards for voice wage recording, multilingual assistance, wage calculations, work history, advances, monthly reports, offline mode, and employer-wise records; explain the four steps (speak, understand, calculate, check pending); and provide About, Privacy, Contact, Help, and project information in the footer.
- Provide onboarding fields for phone number, demo OTP UI, name, preferred language, and worker type: Construction worker, Daily-wage worker, Domestic worker, Delivery worker, Contractor, or Other. Clearly label demo login and do not claim real OTP verification.
- Make every navigation route/action functional: Landing, Login/Onboarding, Dashboard, Voice Assistant, Wage Records, Add Work Entry, Payment Tracker, Employer Management, Monthly Reports, Reminders, Settings & Language, and Help & About. Include mobile bottom navigation for Home, Voice, Records, Reports, Profile and a prominent voice entry point on important screens.
- Explain consent, device-local privacy/storage, and limits: these records are a private recordkeeping aid, not legal proof or a wage-recovery guarantee. Do not expose records publicly; include safe data deletion.

## Dashboard and wage ledger
- Show the personalized dashboard greeting “Namaste! Ready to track your work today?”, total earnings this month, total received, pending amount, total advances, today’s hours/wage/employer/status, quick actions to record work/add payment/add advance/view history/monthly report, an understandable daily/weekly chart, and recent wage/payment activity.
- Maintain wage earned, payments received, advances received, and pending separately. Apply `Pending = Total wages earned − Total payments received`; treat advances as money received against wages and include them in received payments without double-counting. Show clear paid (green), partial (orange), and pending (red) status.
- Provide Add Work Record fields for date, employer, job type, hours, agreed wage, additional earnings, advance received, payment received, and notes; accept manual form input and voice input; validate inputs.
- Provide payment capture fields for employer, amount, date, method (Cash, UPI, Bank transfer, Other), and notes; advance capture includes employer, amount, date, and notes. Show a chronological payment timeline.
- Provide employer profiles with optional contact details and work type, total wages, received, pending balance, and work history; display employer-wise balances.
- Provide searchable work history with employer/month/date filters, editable entries, deletion with confirmation, and CSV export. On small screens use cards rather than a wide table.

## Voice assistant and data-grounded chat
- Provide a dedicated voice page with a large animated microphone, listening animation/waveform, Ready/Listening/Processing/Record saved status, recognized speech, chat-style response, speak response, retry, and manual text fallback.
- Use `SpeechRecognition`/`webkitSpeechRecognition` only when available and `SpeechSynthesis` for spoken responses where available. Let the user select recognition language. Do not fake microphone support; show a helpful unsupported/microphone-unavailable fallback.
- Understand the provided demo command (“I worked for eight hours today, earned 600 rupees, and received 200 rupees as an advance.”) and extract hours, earned amount, advance amount, and date. Compute earned ₹600, advance ₹200, pending ₹400. Show a Today’s Record confirmation with Working Hours 8 hours, Total Wage ₹600, Advance ₹200, Pending ₹400, and Save Record/Edit Details/Cancel. Never save parsed voice/text records until explicit confirmation.
- Answer sample questions (month earnings, pending, days worked this week, advances, yesterday’s records, employer owing balance, last month income) from actual stored wage records only; provide short, simple calculation-grounded responses and speak them in the selected language when supported. Never invent earnings/payments.

## Reports, reminders, languages, and offline behavior
- Provide month-selectable reporting for monthly earnings, received, pending, advances, workdays, hours, and average daily earnings; include weekly earnings bar chart, monthly income trend line, payment-status chart, and a functional “Explain My Report” summary using real records.
- Include optional reminders for recording today’s work, pending-payment checks, weekly earnings review, and payment follow-up. Allow reminders to be enabled/disabled; reminder text must derive pending values from actual records.
- Provide English, Hindi, Telugu, Tamil, and Kannada throughout navigation, buttons, dashboard, assistant messages, voice prompts, notifications, and wage summaries. Use structured translation dictionaries, persist selection between sessions, and provide a graceful manual fallback when recognition language is unavailable.
- Implement offline-friendly PWA support, application shell caching/service worker, manifest, offline status, local record persistence, and cached interface. Since cloud sync is not configured, disclose that records are saved on this device; do not claim a pending cloud sync. Do not delete local records before any successful sync (no cloud sync in this demo).

## Demo, accessibility, and application quality
- Provide a clearly labeled Try Demo mode with 12 workdays, varied wages, multiple employers, advances, fully paid, partly paid, and pending balances. Keep demo data isolated from real user data and provide a demo reset action.
- Include the demo voice command with 8 hours, ₹600 earned, and ₹200 received. Include copy/share actions for a polite pending-wage reminder, AI voice summary of actual records, and low-literacy mode with large buttons, minimal text, icons with spoken explanations, simplified navigation, and guided voice prompts.
- Ensure mobile, tablet, laptop, and desktop layouts; accessible contrast and labels; loading/empty/error/success states; form validation; confirmation dialogs; and useful success messages. No buttons or routes should be dead or merely placeholders.
- The end-to-end core journey must work: open website → start demo → speak or enter work details → review record → save → see dashboard update → ask a pending-wage question → receive an accurate answer → hear a spoken response where supported → view the report.

## Business Mode and audit reports (approved extension)
- Provide a distinct Business Mode for small contractors alongside the individual-worker experience. Business Mode supports a worker roster and worker-specific work records; capture worker name, work date, hours, job type, agreed wage, additional earnings, advances, payments, and notes.
- Require a worker-consent acknowledgement before adding identifiable worker records. Keep the business ledger separate from individual personal records, private and device-local; do not imply shared access control, payroll processing, statutory calculations, certified payroll, or legal proof.
- Show worker-wise totals for wages earned, money received (including advances, counted once), and pending balance, with the same rule `Pending = wages earned − all money received`.
- Allow the business user to select a weekly or monthly period and export a wage summary report suitable for business audit review. Include period bounds, report generation date, worker-wise workdays/hours, earned wages, payments, advances, pending balances and period totals. Provide a spreadsheet-friendly CSV export and browser print/save option, and label the report as an unverified recordkeeping summary.

## Business Mode localization (approved extension)
- Business Mode headings, weekly/monthly period controls, audit export/print actions, worker-summary table labels, consent prompt, add-worker form labels, and notices follow the persisted app language: English, Hindi, Telugu, Tamil, or Kannada. The language switcher remains available across the app.
