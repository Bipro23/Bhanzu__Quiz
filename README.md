# Bhanzu Live Quiz Platform

A deployable full-stack quiz portal seeded from `SOP Test Quiz.xlsx`.

## Run Locally

```powershell
node server.js
```

Open `http://localhost:4173`.

For testing on another device on the same Wi-Fi, start the server and open:

```text
http://YOUR-COMPUTER-IP:4173
```

For example, if your computer IP is `192.168.1.24`, open `http://192.168.1.24:4173` on the phone or tablet.

## Upload / Live Deployment

Upload this full folder to any Node.js hosting provider such as Render, Railway, Fly.io, Azure App Service, AWS Elastic Beanstalk, or a VPS.

Recommended deployment settings:

```text
Build command: none
Start command: node server.js
Environment:
  NODE_ENV=production
  ADMIN_PASSWORD=<set-a-strong-password>
  PORT=<provided-by-host>
```

After deployment, the hosting provider will give you a public HTTPS URL. Agents and admins can use that same URL from any desktop, tablet, or mobile device.

Admin login:

```text
Password: Bhanzu@123
```

Set `ADMIN_PASSWORD` in production.

## What Is Included

- Agent login with name plus employee ID, email, or phone
- 17 Bhanzu SOP quiz categories and 217 seeded MCQs
- Randomized questions and randomized answer options
- One-question-at-a-time quiz flow with mandatory answers
- Quiz timer and auto-submit support
- Final score, percentage, correct/incorrect counts, answer review, and printable certificate
- Leaderboard and agent attempt history
- Secure admin session login
- Admin analytics dashboard with average score, top performers, lowest performers, attempt count, and completion rate
- Agent records with search and pagination
- CSV, Excel-compatible, and PDF exports
- CSV/XLSX upload conversion into quiz batches
- Manual question add/delete workflows
- Scheduling and team assignment controls
- Dark/light mode and responsive UI

## Upload Format

CSV and XLSX uploads should include these columns:

```text
Question,A,B,C,D,Correct,Explanation
```

`Correct` must be one of `A`, `B`, `C`, or `D`.

## Production Notes

The current data store is JSON-backed for immediate deployment and demonstration. For high-volume production, keep the same API boundaries and replace `data/store.json` with PostgreSQL, MySQL, or another managed database. Place the Node server behind HTTPS, set a strong `ADMIN_PASSWORD`, and add your preferred email or WhatsApp provider credentials in the notification layer.
