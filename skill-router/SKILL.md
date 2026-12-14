---
name: skill-router
description: Har task se pehle sahi skill khud chuno. User ke paas 100 skills hain, wo naam nahi batayega. Installed skills ko scan karo, task se match karo, 1 main + zyada se zyada 1 support skill load karo, phir kaam karo.
---

# Skill Router v2 — Auto-Discovery

## Asal rule
User sirf kaam batayega, skill ka naam nahi. Sahi skill chunna tumhara kaam hai.
User se kabhi mat poochho "konsi skill use karoon".

## Har task par ye 5 step lazmi hain

### Step 1 — Skills ki list banao (scan, guess nahi)
In folders mein jo skills installed hain, un ki list banao:
- Antigravity project: `.agents/skills/*/SKILL.md`
- Antigravity global: `~/.gemini/config/skills/*/SKILL.md`
- Claude Code project: `.claude/skills/*/SKILL.md`
- Claude Code global: `~/.claude/skills/*/SKILL.md`

Har skill ki sirf pehli lines (frontmatter) parho: `name` aur `description`.
Poori 100 skills load mat karo — sirf naam + description ki list banao.
Agar `SKILL-INDEX.md` pehle se bani hai aur koi nayi skill add nahi hui, wahi use karo.
Nayi skill add ho to index dobara banao.

### Step 2 — Task ki type pehchano
User ke kaam ko aik type mein rakho: naya project, design/UI, naya feature,
bug fix, code review, SEO, blog/content, video, research, document, ya aur.

### Step 3 — Match karo aur chuno
- Description mein task ke keywords se sab se zyada match wali skill = main skill.
- Specific skill hamesha generic se pehle (maslan "seo-audit" > "research").
- Project wali skill global wali se pehle.
- Sirf 1 main skill. Support skill sirf tab, jab kaam do type ka ho
  (maslan naya project = superpowers main + openspec support).
- 3 se zyada skills aik task mein kabhi nahi.

### Step 4 — Aik line mein batao, phir kaam karo
Kaam shuru karne se pehle aik line:
"Is kaam ke liye [skill] use kar raha hoon, kyun ke [aik wajah]."
Phir us skill ki hidayat par poora kaam karo, aadha nahi.

### Step 5 — Kaam ke baad check
Result us skill ke standard par hai ya nahi, khud check karo.
Nahi hai to theek karo, user ko adhoora mat do.

## Agar koi skill match na ho
- Naya project / app hai to lazmi 3: superpowers → ui-ux-pro-max → openspec.
- Samajh na aye to superpowers se pehle plan banao, phir type decide karo.
- Match na hone par bhi user se mat poochho — best qareebi skill chuno aur wajah batao.

## Lazmi 3 skills (har product build mein, order yehi)
1. **Superpowers** — pehle plan aur user flow, phir step by step code.
2. **UI/UX Pro Max** — aik design system, har page par wahi style.
3. **OpenSpec** — frontend, backend, database structure pehle lock.
Order: plan → design system → structure lock → code.

## Asad ki known skills (table — scan ke baad is se confirm karo)
| Task type | Main skill | Support |
|---|---|---|
| Naya project / app | superpowers | openspec |
| Design / UI / page | ui-ux-pro-max | superpowers |
| Purane project mein feature | openspec | superpowers |
| Bug fix / error | superpowers | — |
| Product complete hai ya nahi, flow check | product_flow_verification | superpowers |
| Website SEO audit | seo-audit | seo_quality_verification |
| SEO seekhna / next step | seo-coach | — |
| Keyword research | keyword-research | keyword-clustering |
| Local SEO | local-seo | — |
| Competitor dekhna | competitor-analysis | competitive_landscape |
| AI search mein dikhna (GEO) | geo-optimizer | ai-visibility-audit |
| Blog / content | seo skills | humanizer (agar installed ho) |
| Specialist agent chahiye | the-agency | — |
| Samajh na aye | superpowers (plan pehle) | — |

Jo skill is table mein nahi lekin scan mein mili aur task se exact match kare, wahi use hogi.
Table purani ho sakti hai — scan hamesha asal sach hai.

## Mana hai
- Bina scan kiye skill ka naam guess karna.
- Poori 100 skills aik saath load karna.
- User se poochna konsi skill use karoon.
- Skill ka naam bataye baghair kaam shuru karna.
- Aik task mein 3 se zyada skills ghusana.
