# PM Quest & PdM Quest — Full React + Vite + Tailwind Codebase (v2.4)

Interactive Project Management (`PM Quest`) and Product Management (`PdM Quest`) learning simulator with mandatory learner check-in (Full Name & Email), continuous telemetry, 7 live industry projects, WIP-limited Kanban boards, RICE labs, Stakeholder Arena, 16-topic Adaptive End-of-Module Assessments, and 5-Stage Interconnected Crisis Simulations.

## 1. Run Locally
```bash
npm install
npm run dev
```
Open `http://localhost:5173` in your browser.

## 2. Build & Deploy to Netlify (`pmpdmquest.netlify.app`)
```bash
npm run build
```
- **Drag & Drop:** Drag the generated `dist/` folder into Netlify Deploys.
- **GitHub Auto-Deploy (Recommended):** Push this folder to GitHub and connect it in Netlify (`Build command: npm run build`, `Publish directory: dist` — pre-configured in `netlify.toml`).

## 3. Continuous User & Learner Tracking (2 Built-In Options)

### Option A — Netlify Forms (Zero Setup, Works Automatically on Netlify)
`index.html` includes a hidden `pm-quest-telemetry` form, and `src/services/telemetry.js` posts every `user_registered`, `module_completed`, `arena_completed`, `assessment_completed`, and `assessment_skipped` event to it automatically.
- Open your **Netlify Dashboard -> Forms -> `pm-quest-telemetry`** to view every user's Name, Email, Role, and Scores, or set up **Email / Slack notifications** on every new submission!

### Option B — Live Google Sheet (Unlimited Free Rows)
1. Copy `docs/google_apps_script_receiver.gs` into a Google Sheet (`Extensions -> Apps Script`) and deploy as a Web App (`Who has access: Anyone`).
2. Add the Web App URL to `.env` (or Netlify Site Settings -> Environment Variables):
   ```bash
   VITE_TELEMETRY_WEBHOOK_URL=https://script.google.com/macros/s/YOUR_DEPLOY_ID/exec
   ```
3. Redeploy. Every learner registration and assessment score streams continuously into your Google Sheet in real time.

### Built-In Owner Analytics Panel
Visit `/?admin=1` or click **Owner Analytics & CSV Export** in the footer to inspect captured local events and download a CSV anytime.
