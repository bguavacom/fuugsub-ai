# Attached Content Audit for FUUGSUB AI

The attached brief asks for a complete AI video generator platform with a specific Next.js, NextAuth, Uploadthing, Stripe, and Vercel architecture. The current project is already built on the approved Manus web template with React, Express, tRPC, Manus OAuth, Prisma, SQLite for development, and platform-managed deployment. Therefore, architecture-level instructions from the pasted brief should not be applied directly because they conflict with the existing project scaffolding and deployment constraints.

The current app already includes a branded landing page, pricing, FAQ, Manus OAuth sign-in, protected dashboard, project CRUD, mock generation, Prisma-backed persistence, deterministic mock provider payloads, and Vitest coverage. The most relevant missing items from the attached brief are primarily presentation and navigation details rather than a full stack rewrite.

| Attached item | Current status | Action selected |
|---|---:|---|
| Hero prompt textarea and non-rendering generate button | Missing on landing page | Add as a landing-page preview CTA that routes signed-in users to the generator and sends guests to sign-in. |
| Sample video gallery with three placeholders | Missing on landing page | Add three stylized placeholder sample cards without storing local media assets. |
| Stats section with 100M+ videos, 12M+ users, 80+ languages | Missing on landing page | Add as vision-oriented marketing statistics with copy clarifying that the current build remains mock-only. |
| Trusted-by logos with marquee animation | Missing on landing page | Add a text-logo marquee using CSS utilities and Framer Motion-style presentation already present in the app. |
| Sidebar labels Projects, Create New, Voice Studio, Account, Billing | Partially present | Rename generator entry to Create New and add Voice Studio/Billing placeholder entries with toast feedback. |
| Generator left script editor and right preview with scene examples | Partially present | Add voice selector, script-generation mock button, render-video mock button, and three example scene cards to the existing generator UI. |
| Email/password, Google/GitHub auth, NextAuth routes | Not present and conflicts with Manus OAuth | Do not implement; preserve Manus OAuth. |
| Stripe subscription schema and webhook | Not present and Stripe integration is inactive | Do not implement now; Billing should remain a placeholder until Stripe setup is explicitly requested. |
| Exact Next.js app-router file structure | Conflicts with current template | Do not implement. |
