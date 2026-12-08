<div align="center">

# 🧬 ThyroBiomeAI — Mobile-First Edition
### *Responsive Clinical Thyroid & Gut-Axis AI Platform with Hardened Auth Callbacks*

<p>
  <a href="https://thyrobiome-ai.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/LIVE_DEPLOYMENT-Vercel-0F766E?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Deployment" />
  </a>
  <a href="https://github.com/AdeepMohamed/Thyrobiomeai">
    <img src="https://img.shields.io/badge/BASE_REPO-Thyrobiomeai-1E293B?style=for-the-badge&logo=github" alt="Base Repo" />
  </a>
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Prisma_%2B_Neon-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" />
</p>

**Updated deployment branch of [ThyroBiomeAI](https://github.com/AdeepMohamed/Thyrobiomeai) featuring mobile-responsive patient/clinician dashboards and hardened NextAuth safe-redirect authentication callbacks.**

</div>

---

## 🔄 What's Refined in This Edition

- **Mobile-Responsive Clinical UI**: Optimized responsive layouts across `/patient/*` (`dashboard`, `analysis`, `diet-plan`, `gut-health`, `lifestyle`, `report/upload`, `report/review`) and `/admin/*` (`dashboard`, `alerts`, `analytics`, `patients`).
- **Hardened Auth Redirects**: Added safe-redirect validation callbacks in NextAuth (`fix(auth): add safe redirect callback`) to prevent open-redirect vulnerabilities during sign-in flows.
- **Full Clinical Stack Preserved**: Retains deterministic safety engine (`src/lib/medical/safety.ts`), lab parser (`src/lib/extraction/lab-parser.ts`), Grok 3 analysis, Vercel Blob uploads, Prisma + Neon PostgreSQL, and Vitest test coverage.

---

## 🚀 Local Setup

```bash
git clone https://github.com/AdeepMohamed/ThyrobiomeAi-1.git
cd ThyrobiomeAi-1
npm install
npx prisma generate
npm run dev
```

---

<div align="center">
  <sub>Built by <a href="https://github.com/AdeepMohamed">Adeep Mohamed P</a> • <a href="https://thyrobiome-ai.vercel.app">Live v2 App</a></sub>
</div>
