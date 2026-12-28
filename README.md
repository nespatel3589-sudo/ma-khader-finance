# MA Khader Finance – Free Web App Prototype

## Run locally
Open `index.html` in a modern browser. For install/PWA testing, serve this folder over HTTPS or localhost.

## Deploy free (static hosting)
1. Create a GitHub account and a new public or private repository.
2. Upload `index.html`, `manifest.webmanifest`, and `sw.js`.
3. In repository Settings → Pages, enable deployment from the main branch/root.
4. Use the HTTPS URL GitHub Pages provides. You can also use a free static hosting provider.
5. On Android Chrome or iPhone Safari, open the URL and choose Add to Home Screen.

Free hosting tiers, terms and availability can change. A public static site is not a secure production backend.

## Demo access
Use the role selector at the top to switch between Admin, Investor and Agent.
Admin can add demo investors, create investment records, approve/reject payout schedules, record payment references, and log manual notifications.
All records are stored only in the current browser's localStorage. Reset demo restores sample records.

## Critical limitations
This is a front-end demonstration, NOT a production financial application:
- No real authentication, user accounts, server, shared database or role enforcement.
- Local browser storage is not secure and does not synchronize across devices.
- Do not enter real investor, KYC, bank, identity or confidential data.
- Notifications are only logged; no SMS, email, WhatsApp or push is sent.
- Payment recording is simulated; no bank/payment gateway is connected.
- The payout example uses a simple illustrative formula and is not legal, tax, accounting or investment advice.
Before real deployment, implement secure backend authentication, server-side permissions, encrypted storage, verified agreement-specific calculation rules, immutable audit logs, backups, data protection controls, security testing, and legal/regulatory review of the company's financial activities.
