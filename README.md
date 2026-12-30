# MCP, Skills aur Plugins — Top 50 Collection

Asad Farooq ke kaam (video editing, design, web, SEO, agency) ke liye top 50 MCP servers, agent skills aur plugins. Verified 12 December 2026. Stars approximate. ⭐ = must-install top 10.

Antigravity aur Claude Code dono open Agent Skills standard (`SKILL.md`) use karte hain: workspace skills `.agents/skills/`, global Antigravity skills `~/.gemini/config/skills/`. `npx skills add …` ke saath `-a antigravity` / `-a claude-code` aur `-g` (global) lagao jahan chahiye.

⚠️ Safety: skills scripts chala sakti hain — install se pehle `SKILL.md` parho, aur bari collections se sirf aik aik skill chuno, sab install na karo.

> **Designer Skills Collection:** [designer-skills/README.md](designer-skills/README.md) — Slack par Saad/Gul ko bheje gaye 6 links + 74 additional design repos/skills, total 80 (social, poster, branding, editorial, UI sirf 13) reasons ke saath.

## A) MCP Servers (28)

### Official reference servers (sab aik repo mein)

1. ⭐ [Filesystem](https://github.com/modelcontextprotocol/servers) — ~92.6k stars (shared repo) — Agent sirf allowed folders mein files parhta/likhta hai; project files, scripts, captions, exports ke liye lazmi.
2. [Memory](https://github.com/modelcontextprotocol/servers) — ~92.6k — Local knowledge graph; agent clients, projects, preferences yaad rakhta hai.
3. [Sequential Thinking](https://github.com/modelcontextprotocol/servers) — ~92.6k — Mushkil kaam ko clear steps mein torta hai; edits, websites, SEO planning ke liye.
4. [Fetch](https://github.com/modelcontextprotocol/servers) — ~92.6k — Web page ko saaf text mein parhta hai; competitor pages, articles, docs.
5. [Git](https://github.com/modelcontextprotocol/servers) — ~92.6k — Local repo status, diffs, branches, history.
6. [Time](https://github.com/modelcontextprotocol/servers) — ~92.6k — Sahi time aur timezone conversion; USA/EU/Gulf client deadlines ke liye.

### Development & browser

7. ⭐ [GitHub MCP Server](https://github.com/github/github-mcp-server) — ~35.1k — Official: repos, issues, PRs, code search, Actions. Pixel2Tech aur Flow-sync ka core tool.
8. [Playwright MCP](https://github.com/microsoft/playwright-mcp) — ~40.6k — Microsoft browser automation; agent asal user ki tarah click/type/test karta hai.
9. ⭐ [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) — ~55.2k — Google ka Chrome server: console errors, network, screenshots, performance; SEO/speed fixing ke liye best.
10. ⭐ [Context7](https://github.com/upstash/context7) — ~66.3k — Current library docs on demand; purana/ghalat React, TanStack, Tailwind, Firebase code rokta hai.

### Design, backend & productivity

11. ⭐ [Figma MCP Server](https://github.com/figma/mcp-server-guide) — ~2.0k — Official Figma connection; Figma frames se accurate web pages.
12. [Firebase MCP Server](https://github.com/firebase/firebase-tools) — ~4.5k — Official: projects, Auth, Firestore, rules, deploys.
13. [Supabase MCP Server](https://github.com/supabase/mcp) — ~3.0k — Official Supabase: tables, SQL, config.
14. ⭐ [Google Workspace MCP](https://github.com/taylorwilsdon/google_workspace_mcp) — ~3.7k — Gmail, Drive, Calendar, Docs, Sheets; agency email, files, proposals, scheduling.
15. [Notion MCP Server](https://github.com/makenotion/notion-mcp-server) — ~4.7k — Official Notion (ab hosted remote server recommended); SOPs, content plans, client notes.
16. [Slack MCP](https://github.com/slackapi/slack-skills-plugin) — Official Slack plugin/hosted MCP; team channels, client updates.

### Search, scraping & SEO research (API keys chahiye; free limits check karo)

17. [Brave Search MCP](https://github.com/brave/brave-search-mcp-server) — ~1.6k — Official Brave web/news/image/video search.
18. [Tavily MCP](https://github.com/tavily-ai/tavily-mcp) — ~2.5k — Search/extract/map/crawl research ke liye.
19. [Exa MCP](https://github.com/exa-labs/exa-mcp-server) — ~5.2k — Semantic search; milti-julti brands, articles, companies.
20. [Firecrawl MCP](https://github.com/firecrawl/firecrawl-mcp-server) — ~7.4k+ — Scraping/crawling saaf text mein; SEO audits, competitor analysis.

### Video, media & creative (editing-app bridges community projects hain — pehle duplicate project par test karo)

21. [YouTube MCP Server](https://github.com/ZubeidHendricks/youtube-mcp-server) — ~548 — Videos/channels search, transcripts; YouTube research, hooks, titles.
22. [DaVinci Resolve MCP](https://github.com/samuelgursky/davinci-resolve-mcp) — ~4.7k — Resolve projects, timelines, media, colour, renders control (full scripting ke liye Studio chahiye ho sakta hai).
23. [After Effects MCP](https://github.com/Dakkshin/after-effects-mcp) — ~774 — After Effects mein compositions aur scripts; repeatable motion graphics.
24. [Adobe Premiere Pro MCP](https://github.com/hetpatel-11/adobe_premiere_pro_mcp) — ~947 — Premiere sequences, timeline editing, captions, effects, exports agent se.
25. [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) — ~14.1k — Local FFmpeg tools via MCP: cuts, captions, reframing, loudness, platform exports; Reels/Shorts automation ke liye strong.
26. [Replicate MCP Server](https://github.com/replicate/replicate-mcp) — Official Replicate: image/video/audio/upscale models (runs par paisay lag sakte hain).
27. [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) — ~38.2k — Agent se 3D scenes; product visuals, intros, 3D experiments.
28. [ElevenLabs MCP Server](https://github.com/elevenlabs/elevenlabs-mcp) — ~1.6k — Official voice/audio (hosted MCP ab preferred); voiceovers.

## B) Skills & Collections (14)

29. ⭐ [anthropics/skills](https://github.com/anthropics/skills) — ~200k — `npx skills add anthropics/skills --skill frontend-design` — Anthropic official pack: `frontend-design` generic "AI slop" UI khatam karta hai, plus document skills (docx/pdf/pptx/xlsx), `skill-creator`, webapp testing.
30. ⭐ [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) — ~35.6k — `npx skills add vercel-labs/agent-skills --skill web-design-guidelines` (aur `vercel-react-best-practices`) — React performance rules + 100+ design/a11y/UX audit rules.
31. [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — ~163k — `npx skills add nextlevelbuilder/ui-ux-pro-max-skill --skill ui-ux-pro-max` — Design intelligence: styles, palettes, font pairings; UI banane se pehle poora design system.
32. ⭐ [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) — ~35k — `npx skills add AgriciDaniel/claude-seo --skill seo-audit` — 25 SEO sub-skills: technical audit, schema, E-E-A-T, local SEO, GEO/AEO.
33. ⭐ [remotion-dev/skills](https://github.com/remotion-dev/skills) — `npx skills add remotion-dev/skills` — Remotion official skills: React code se videos banana, caption, preview, render; programmatic reels/ads.
34. [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) — ~66k — `npx skills add coreyhaines31/marketingskills` — 50+ marketing skills: copywriting, cold email, CRO, social, video, ads, ai-seo.
35. [firebase/agent-skills](https://github.com/firebase/agent-skills) — ~0.5k — `npx skills add firebase/agent-skills --agent=antigravity` — Google official Firebase skills: Auth, Firestore, Hosting, security-rules auditor.
36. [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) — ~27k — `npx skills add GoogleChrome/modern-web-guidance` — 280 modern web features ki guidance; agent purana CSS/JS nahi likhta.
37. [social-media-skills/video-editing-skill](https://github.com/social-media-skills/video-editing-skill) — `npx skills add social-media-skills/video-editing-skill -g` — Free local pipeline (Python + ffmpeg): transcript, silence/retake cuts, punch-ins, captions, chapters; pehle edit plan dikhata hai.
38. [affaan-m/ECC — video-editing skill](https://github.com/affaan-m/ecc) — ~320k (poora repo) — `npx skills add affaan-m/ecc --skill video-editing` — Transcript → edit list → ffmpeg cuts → Remotion overlays → CapCut polish. Sirf ye skill lagao, poora pack 300+ skills hai.
39. [roysahar11/agentic-video-editing-collab](https://github.com/roysahar11/agentic-video-editing-collab) — clone + symlink skills (SETUP.md dekho) — Agent ffmpeg cuts tayyar karta hai, FCP 7 XML timeline Premiere Pro (tested) ya DaVinci mein refine karo.
40. [figma/mcp-server-guide — Figma skills](https://github.com/figma/mcp-server-guide) — ~2.1k — `npx skills add figma/mcp-server-guide --skill figma-use` — Figma official MCP skills; Figma MCP server (#11) chahiye.
41. [shadcn-ui/ui — shadcn skill](https://github.com/shadcn-ui/ui) — ~126k (poora repo) — `npx skills add shadcn-ui/ui --skill shadcn` — Project ki asal config parh kar components sahi tareeqay se add/fix karta hai.
42. [blader/humanizer](https://github.com/blader/humanizer) — ~79k — `npx skills add blader/humanizer --global` — AI-sounding text ko natural human writing banata hai; outreach DMs, proposals, captions, blogs.
43. [AgriciDaniel/claude-ads](https://github.com/AgriciDaniel/claude-ads) (~11.7k) + [AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog) (~3.1k) — Paid-media audits (Google/Meta/TikTok/YouTube) client-ready reports ke saath, plus research-first blog writer.

## C) Plugins, Marketplaces & Directories (7)

44. [skills.sh](https://skills.sh) + [vercel-labs/skills](https://github.com/vercel-labs/skills) — `npx skills find [query]`, `npx skills add owner/repo` — Main open directory aur installer CLI (75+ agents incl. Antigravity, Claude Code); har skill search yahin se shuru karo.
45. [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) — ~49k — `/plugin install <name>@claude-plugins-official` — Anthropic official plugin marketplace; Claude Code plugins ke liye sab se safe pehli jagah.
46. [obra/superpowers](https://github.com/obra/superpowers) — ~335k — Antigravity: `agy plugin install https://github.com/obra/superpowers` — Disciplined build method (brainstorm → plan → TDD → review → verify); har task ka behaviour badal deta hai, pehle aik project par try karo.
47. [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) — ~121k — Antigravity: `agy plugin install https://github.com/addyosmani/agent-skills.git` — 26 production-grade engineering skills, native Antigravity plugin support.
48. **Antigravity Marketplace — "Build with Google"** (in-app: Customizations → Marketplace) — Google first-party bundles: Firebase, Chrome DevTools, Google Cloud, Gemini, plus partner plugins (Firecrawl waghera).
49. [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) — ~51k — `npx skills add sickn33/agentic-awesome-skills --skill <name>` — 3,000+ skills ka community catalog: SEO, marketing, video, design; library hai, sab install kabhi na karo.
50. [rmyndharis/antigravity-skills](https://github.com/rmyndharis/antigravity-skills) — ~2.3k — `npx @rmyndharis/antigravity-skills search <query>` — "Antigravity Skill Vault": 300+ skills Antigravity format mein, bundle installs (`--bundle core-dev`).

## Pehle ye 10 install karo (is order mein)

1. **Filesystem MCP** (#1) — har project ke liye safe file access.
2. **GitHub MCP** (#7) — Pixel2Tech/Flow-sync ke repos, issues, PRs.
3. **Chrome DevTools MCP** (#9) — debugging, screenshots, performance/SEO checks.
4. **Context7** (#10) — current React/TanStack/Tailwind/Firebase docs.
5. **Figma MCP** (#11) + **figma-use skill** (#40) — design-to-code baghair guess ke.
6. **Google Workspace MCP** (#14) — Gmail/Drive/Calendar/Docs agency ke roz ke kaam ke liye.
7. **frontend-design** (#29) — generic AI-slop UI khatam.
8. **vercel-labs/agent-skills** (#30) — React best practices + design audits.
9. **claude-seo** (#32) — repeatable agency SEO audits, GEO/AEO samait.
10. **remotion-dev/skills** (#33) — React code se programmatic reels/ads.

**Notes:** video-editing app bridges (#22–24) community projects hain, editor wale PC par chalte hain, duplicate project par test karo. Search/media MCPs (#17–20, #26, #28) ko API keys/credits chahiye — free limits check karo.

---

# Jo pehle se Muse mein install hai (Paperclip ke ilawa)

Ye sab Asad ke Muse setup mein pehle se install/use ho raha hai (12 Dec 2026 tak).

## Custom skills (15)

- **claude-seo** — SEO audit system (technical, schema, GEO/AEO checks)
- **geo-optimizer** — GEO/AI-visibility scoring (Pixel2Tech 94/100)
- **OpenSEO ki 12 skills:** ai-prompt-research, ai-visibility-audit, competitive-landscape, competitor-analysis, keyword-clustering, keyword-research, link-prospecting, local-seo, seo-audit, seo-coach, seo-project-setup, seo-report
- **seo_quality_verification** — SEO kaam ki quality verification (sirf presence nahi, quality check)

## Custom connectors / MCP (4)

- **Chrome DevTools MCP** (v1.15.0) — live performance measurement ke liye
- **Google Search Console MCP** — install hai, connect nahi (2-Step Verification chahiye)
- **GEO Optimizer connector**
- **OpenSEO connector** — hosted data paid hai, is liye local skills use hoti hain

## Connected accounts (Muse connectors)

Gmail, GitHub, Instagram, Instagram Messages, Facebook, Google Calendar/Docs/Drive, Spotify, Shopify, Stripe, Meta Business Manager, Threads, Messenger, Places Search, Ticketmaster, FlightAware, 1Password, Shop Pay, UCP, Tailscale, Apple Health, Health Connect.

## Tool repos jo Muse mein clone kiye hue hain (32, reference ke liye)

ComfyUI, FFmpeg-Builds, GSAP, ImageMagick, TypeScript, ai (Vercel AI SDK), ant-design, lossless-cut, lottie-web, lucide, manim, mantine, material-ui, motion, prettier, prisma, query (TanStack Query), radix-primitives, radix-themes, react, react-spring, remotion, router (TanStack Router), storybook, style-dictionary, tailwindcss, three.js, ui (shadcn), vite, whisper, yt-dlp.

## Antigravity Commands (Asad ki bheji hui Instagram post se, 12 Dec 2026)

Source: [@rakeshmahantiai1 ki post](https://www.instagram.com/p/Dgu0xarE2xx/) — "Antigravity 10 Commands" carousel. Note: ye commands post mein dikhaye gaye hain; apne Antigravity version mein check kar lena ke sab available hain ya nahi.

- `/plan` — idea ko step-by-step plan mein badlo
- `/btw` — main kaam roke baghair side sawal poochho
- `/browser` — asal browser mein tasks automate karo (testing, uploads)
- `/goal` — bara goal do, agent plan + execute + verify khud kare
- `/compact` — lambi context ko chhota karo (post ke mutabiq 128k tokens → 8.7k)
- `/learn` — corrections aur feedback yaad rakho, dobara apply karo
- `/swarm` — kai agents parallel chalao
- `/grill-me` — requirements ke sawal aik aik karke poochho
- `/automation` — repeat hone wale workflows schedule karo

## Design resources (Asad ki bheji hui Instagram post se, 12 Dec 2026)

- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) — 134 DESIGN.md files ki curated collection (developer-focused websites ka design analysis). Source post: [@felipe.sf.insider](https://www.instagram.com/p/DgjJc3YNUMP/). Tareeqa: DESIGN.md apne project mein copy karo, agent ko bolo "build me a page that looks like this" — UI usi design language mein consistent banta hai. Har file mein: visual theme, color palette + roles, typography rules, component stylings, layout principles, depth/elevation, do's and don'ts, responsive behavior, agent prompt guide.

## Antigravity Skills — CodeHype post (2026-12-12)
Source: https://www.instagram.com/p/DgxErDzEwzA/ (@codehype_, "30 Antigravity Skills for 2027")
Categories: Vibe Coding, Security, UI Design, Marketing, Video Editing.
Named skills: Superpowers, GetShitDone, Webapp Testing, Playwright, MCP Builder, Expo Skills, Skill Creator, iOS Simulator, Static Analysis, Sharp Edges, Differential Review, ffuf Web Fuzzing, Variant Analysis, FP Check, Supply Chain Risk Auditor, Insecure Defaults. (UI Design, Marketing aur Video Editing slides ki tafseel post mein hai.)
Note: ye skills Antigravity/Claude Agent Skills format mein hain; install karne se pehle har skill ka asal repo verify karna hai.

## Claude GitHub Repos — @aiagently post (2026-12-12)
Source: https://www.instagram.com/p/Dfzja_lI_3L/ ("Don't use Claude without these 10 GitHub Repos")
1. Ponytail
2. Hallmark
3. Last 30 Days
4. Humanizer
5. Impeccable
6. REA
7. Graphy
8. Taste Skills
9. Scrapling
10. Diagram Design
Note: install se pehle har repo ka asal GitHub link verify karna hai (post mein sirf naam hain).

## 48 Claude Skills — @ai.byarsh post (2026-12-12)
Source: https://www.instagram.com/p/DgrA5h5oQr-/ ("48 Claude Skills that turn Claude into a full team")
Categories: marketing, design, coding, research, AI video, frontend design, social media workflows, video development, writing, SEO, product management, browser automation, generative media.
Mashwara post ka: saari install mat karo, roz ke kaam se milti 3-5 se shuru karo, prompt mein skill ka naam lo.
Full list install steps ke saath comment "SKILLS" par DM mein milti hai.

## TokenEconomizer — Microsoft plugin (2026-12-12, installed)
Source reel: https://www.instagram.com/reel/Dgw7LmUAH5t/ (@nick_saraev)
Repo: https://github.com/microsoft/TokenEconomizer (Microsoft Research + UC Berkeley, free, Apache-2.0)
Kaam: coding agent ke tokens 18-31% kam karta hai. Past sessions se micro-skills seekhta hai, unused tools/MCPs hata deta hai.
Install (Claude Code): git clone, phir `claude plugin marketplace add "$PWD/TokenEconomizer"`, phir `claude plugin install tokeneconomizer@tokeneconomizer`, phir `/tokeneconomizer:status`.
Muse mein clone kar liya hai: ~/workspace/muse-tools/TokenEconomizer. Antigravity CLI ke liye experimental support bhi hai.

## 7 Claude Skills Replace a Team — @sahni.ai post (2026-12-12)
Source: https://www.instagram.com/p/DgxNgjYE0lJ/
1. Stitch Skills — prompt se UI design / app screens
2. Shotcraft — apni site se promo videos
3. Google Workspace CLI — Gmail, Calendar, Drive chalana
4. AI Knowledge Work plugins (Anthropic) — sales, legal, finance
5. Obsidian Skills — note-taking
6. Marketing Skills — copy, SEO, ads, emails
7. Karpathy Skills — Andrej Karpathy ki advice par, Claude Code guidelines (239,777 stars claim)
Note: install se pehle har skill ka asal GitHub repo verify karna hai.
Counts update (2026-12-12):
- Video editing collection: 105 numbered repos + posts
- MCP/skills/plugins: 15 sections (top 50 + installed + Antigravity + posts)
- Muse tools cloned: 34 repos (incl. agency-agents, TokenEconomizer)
- Custom skills installed: 16 (incl. the_agency, 271 agents)
- OmniSocial tool repo alag hai

## 100 Things to Install in Claude — @aiagently post (2026-12-12)
Source: https://www.instagram.com/p/DgvJia0CJHx/ (@aiagently, "100 Things to Install in Claude")
Post ka dawa: Claude ke liye 100 cheezain (skills, MCP servers, plugins, tools) aik jagah.
Sach: asal 100 wali list post mein nahi hai, comment "100" karne par resources/guide DM mein milta hai. Is liye yahan sirf post ka record hai, list ka dawa nahi.
Categories jo is tarah ki lists mein aam hoti hain aur humaray kaam ki hain: design/frontend, SEO/marketing, security, testing/browser automation, docs/writing, automation/workflows, video/media.
Humara usool wahi hai: saari 100 install nahi karni, roz ke kaam se milti 3-5 chuno, har skill ka asal GitHub repo verify karo, SKILL.md parho, phir install karo. OmniSocial par in categories ki relevant skills apply ki gayi hain, tafseel OmniSocial repo ke SKILLS-APPLIED.md mein hai.

## Treg — pay-per-call tool catalog (2026-12-12)
Source reel: https://www.instagram.com/reel/De-6ZgSI0tw/ (@madetoscale2026, "1 billion contacts, seedha Claude ke andar")
Verified repo: https://github.com/superdesigndev/treg — product https://treg.to
Kaam: AI agent ko aik token se bohat se data providers (Apollo, Hunter, Tomba, People Data Labs waghera) se jodta hai: log/company search, verified work emails, is ke ilawa SEO, social, ads aur generation tools bhi catalog mein hain. Subscription nahi, pay-per-call hai, miss free honay ka dawa hai, chhota free starting balance advertise hota hai.
Sach / hifazat: ye muft tool nahi hai, prepaid balance se paisay kat-tay hain, is liye Asad ki free-tools-only rule ke tehat har paid call se pehle price dikha kar approval lazmi hai. Muse mein wrapper skill install hai (custom-skills/treg), lekin account/token connect nahi hai. Upstream clone execution-risk check mein ruka tha, is liye us ka code yahan run/copy nahi kiya gaya. Client privacy aur no-spam rule har haal mein lagu hai.

## Lazmi 3 Skills — har AI product build ke liye (Asad, 2026-12-14)

Asad ka standing rule: AI se product banate waqt flow, UI design aur backend consistency kharab hone se bachane ke liye ye 3 skills/tools har project mein lazmi install aur use karne hain. Pehle plan aur design system, phir aik aik step karke code. Direct code se shuru nahi karna.

1. **Superpowers** (obra/superpowers) — direct code likhne se pehle proper planning, user flow aur step-by-step execution.
   Install: `npx skills add obra/superpowers`
   Repo: https://github.com/obra/superpowers
2. **UI/UX Pro Max** (nextlevelbuilder/ui-ux-pro-max-skill) — har page par aik jaisa design system aur UI consistency.
   Install: `npx skills add nextlevelbuilder/ui-ux-pro-max-skill`
   Repo: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
   Muse status: repo pehle se clone hai (~/workspace/muse-tools/ui-ux-pro-max-skill), wrapper skill bhi install hai (custom-skills/ui-ux-pro-max).
3. **OpenSpec** (Fission-AI/OpenSpec) — frontend, backend aur database ke structure ko lock aur consistent rakhna.
   Install: `npm install -g @fission-ai/openspec`, phir project mein `openspec init`
   Repo: https://github.com/Fission-AI/OpenSpec

Usool: inhe install karne ke baad AI ko bolo ke pehle plan aur design system banaye, aur phir ek-ek step karke code likhe. Ye rule OmniSocial/Flow-sync samait har naye product par lagu hai.

## Skill Router — sahi kaam ke liye sahi skill khud chuno (2026-12-15)

Asad ke paas Antigravity/Claude mein 100 skills hain aur har kaam ke liye sahi wali chunna mushkil tha. Skill Router (`skill-router/SKILL.md` is repo mein) ye kaam khud karta hai: AI har task se pehle installed skills scan karta hai (sirf naam + description), task se sab se zyada match wali 1 main skill aur zyada se zyada 1 support skill chunta hai, aur kaam se pehle aik line mein batata hai konsi skill aur kyun. Koi match na ho to Lazmi 3 Skills wala rule chalta hai.

Lagana: Antigravity mein `.agents/skills/skill-router/SKILL.md`, Claude Code mein `.claude/skills/skill-router/SKILL.md`, aur `AGENTS.md` mein aik line: "Har task se pehle skill-router use karo".

## Website Animations (reel se) — 18 Text Animations (Asad, 2026-12-15)

Source reel: https://www.instagram.com/reel/DgoQJnxt4pA/ (@bendoescareer — "18 Text Animations in under 18 seconds")

**Asad ka order (2026-12-15): jab bhi website banani hai, is tarah ki animations websites mein use karni hain.** Ye list website build ke waqt animation chunne ke liye hai — har jagah sab nahi, page aur brand ke hisab se jo suit kare wo lagao, performance aur readability kharab na ho.

| # | Animation | Matlab | Website mein kahan use hogi |
|---|---|---|---|
| 1 | Split-flap | Har letter airport board wali flipping tiles ki tarah palat kar aata hai | Hero headline, live/status wale sections, announcement bars |
| 2 | Typewriter | Text terminal ki tarah aik aik letter type hota hai | Hero subheading, AI/chat product ke demo text, code wale sections |
| 3 | Scramble decode | Letters pehle uljhe hue ghoomte hain phir asal lafz ban jata hai | Tech/AI brand ke headings, hover effects, section titles |
| 4 | Mask rise | Letters neeche se mask ke peeche se upar uth kar aate hain | Hero headings, section headings ki entry animation |
| 5 | Gradient flow | Rang text ke andar behte hue guzarta hai | Hero ke khaas lafz, CTA text, brand highlight words |
| 6 | Word stagger | Har lafz aik aik karke neeche se girta/uth kar aata hai | Bade headings, taglines, feature intro lines |
| 7 | Variable weight | Font patle se mota hota jata hai | Headings par hover/scroll effect, emphasis wale lafz |
| 8 | Marker highlight | Highlighter pen ki tarah rang lafz ke peeche phirta hai | Khaas jumlon, pricing/feature ke important points ko ubharne ke liye |
| 9 | Number count-up | Number odometer ki tarah ghoom kar asal value par rukta hai | Stats sections (users, projects, saal, rating) |
| 10 | Rotating word | Aik lafz palat kar doosre lafz mein badal jata hai | Hero headline jahan services/benefits bari bari dikhane hon |
| 11 | Scroll reveal | Scroll karne par lafz halke se gehre hote jate hain | Lambi story/manifesto type sections, about pages |
| 12 | Outline to fill | Khali outline wale letters andar se rang se bhar jate hain | Bade display headings, section numbers, hover states |
| 13 | RGB glitch | Letters mein rang alag alag hokar glitch hota hai | Gaming/tech/edgy brands ke headings, hover effects (har jagah nahi) |
| 14 | Text on a path | Text gol dairay mein ghoomta hai | Badge/stamp type element, "available for work" wala circular text, footer |
| 15 | Squiggle underline | Neeche leher wali line draw hoti hai | Links, khaas lafzon ke neeche, CTA ke saath |
| 16 | 3D extrude | Lafz 3D gehraai ke saath bahar nikalta hai | Bade hero headings, poster type sections |
| 17 | Text mask | Letters ke andar photo/video dikhta hai | Hero headings jahan brand imagery dikhani ho, portfolio sections |
| 18 | Strike and replace | Purana lafz kaat kar naya lafz aa jata hai | Before/after, purana tareeqa vs naya tareeqa, pricing/value sections |

## Explainer Video skill — doorlessai/explainer-video (2026-12-16)

Source post: https://www.instagram.com/p/Dg9ZZeAI5gA/ (@rammcodes_)
Repo: https://github.com/doorlessai/explainer-video (MIT, 2,033 stars jab check kiya)

Aik skill `explainer-video` hai jo ideas, scripts aur articles ko animated explainer videos mein badalti hai. 132 style templates, 8 categories, 100+ YouTube channel styles (Vox, Kurzgesagt, Fern, 3Blue1Brown, Johnny Harris, LEMMiNO, Branch Education, OverSimplified, TED-Ed, Hoog, MetaBallStudios) aur 32 developer launch/CLI/Shorts templates. Video Three.js + Canvas code se banti hai, AI generation kharcha zero. 16:9 aur 9:16 dono, neural TTS, word-aligned captions, 14 Foley SFX, 6 BGM beds, -14 LUFS mastering, dual-aspect readcheck QA gate.

Skill ke hisay jo nikaal kar edit-crew-ae ki knowledge base mein add kiye: style catalog, director playbook (physical world, type budget), retention hooks (5 formulas), beat pacing, motivated camera, abstract-to-visual 8 structures, dual-aspect safe zones, readcheck QA numbers, voiceover-first timing, sound design map, deterministic render, multi-act structure.

Lagana: `npx skills add doorlessai/explainer-video` ya repo clone karke `skills/explainer-video/SKILL.md`. Claude Code, Codex, Antigravity, Cursor sab par chalta hai. Kisi creator ke style mein video publish karo to asal creator ko credit do.

## Antigravity video editor workflow — HyperFrames, Remotion, video-use (2026-12-16)

Source post: https://www.instagram.com/p/DhAu2uZk7zF/ (@rakeshmahantiai1, 10-slide carousel, Google Antigravity ko video editor banana, master prompt se raw clip se reel export tak)

- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) — Apache-2.0 — `npx skills add heygen-com/hyperframes` — HTML se video: captions, titles, motion graphics, GSAP timeline, frame-by-frame render MP4/WebM. 10 skills, ~450 catalog blocks. Node 22+ aur FFmpeg chahiye.
- [remotion-dev/remotion](https://github.com/remotion-dev/remotion) — React components se programmatic video, intros, explainer scenes, TikTok captions, personalized videos scale par. Individual/3 employees tak free, bari company ko paid license.
- [browser-use/video-use](https://github.com/browser-use/video-use) — MIT — Conversational video editing skill: LLM video parhta hai dekhta nahi, word-level transcript ~12KB, filler cut, color grade, subtitle burn, self-eval render loop. ElevenLabs Scribe key chahiye.

Teeno ke rules nikaal kar edit-crew-ae ki knowledge base mein add kar diye hain.

## Reel DhNkPnOzPqg — Antigravity 4 Plugins (Asad, 2026-12-21, reminder: Antigravity mein install karne hain)

1. [obra/superpowers](https://github.com/obra/Superpowers) — pehle se #46 par hai. `agy plugin install https://github.com/obra/superpowers`
2. [open-gsd/gsd-core](https://github.com/open-gsd/gsd-core) — context rot / lambe kaam ki quality ke liye. `npx @opengsd/gsd-core@latest` (Antigravity CLI chuno)
3. [coderabbitai/skills](https://github.com/coderabbitai/skills) — CodeRabbit code review, docs https://docs.coderabbit.ai/cli/antigravity — Marketplace se ya `agy plugin install coderabbit`, pehle CLI + sign-in
4. [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) — pehle se #49 par hai, 3,800+ skills, sirf kaam wale chuno

## Reel DhN98w9xa5Z — Open Ultron PC Voice Assistant (Asad, 2026-12-21)

Source reel: https://www.instagram.com/reel/DhN98w9xa5Z/ (@scalebysarthak, "Comment ULTRON")
Repo: [codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron) — Apache-2.0, Windows 10/11
Base: OpenJarvis (Stanford Hazy Research + Scaling Intelligence Lab, local-first personal AI framework)

- Free voice assistant apne PC par: "Ultron" wake word, apps kholta hai, email/calendar parhta hai, screen dekh kar click guide karta hai (Pilot)
- Voice ID: sirf owner ki awaaz, voiceprint local ~/.openjarvis, PC se bahar nahi
- Floating orb + HUD (/ultron), offline wake word, free NVIDIA Nemotron/OpenRouter brain, Ollama local fallback, subscription nahi
- Setup coding ke baghair: setup Claude Code mein paste + ek free NVIDIA key. `git clone https://github.com/codeWithNitish01/OpenUltron.git` phir README Quick start
- Limits: naya project (Nov 2026), Windows only, Pilot quality free model par depend karti hai
- Muse custom skill: open-ultron-voice-assistant. Install Asad ke PC par hoga, reminder hai

## Harness — Agent Harness concept + Harness Open Source (Asad, 2026-12-22)

Repo: [harness/harness](https://github.com/harness/harness) — Apache-2.0, Go, ~39k stars jab check kiya (2026-12-22)

Do alag cheezein hain, confuse na hona:

1. **Agent Harness (concept)** — AI model ke gird wala system jo us se asal kaam karwata hai: files parhna/likhna, tools chalana, sub-agents ko kaam dena, skills aur memory use karna. Claude Code, Antigravity aur Muse khud aik tarah ke harness hain. Ye koi alag install karne wali cheez nahi hai.
2. **Harness Open Source (repo upar wala)** — self-hosted developer platform: Git code hosting, CI/CD pipelines, hosted dev environments (Gitspaces), artifact registries, sab aik system mein. Drone ka successor hai.
3. **Harness.io (commercial)** — bari companies ke liye paid software delivery / DevOps platform. Coding language nahi hai.

Install note (2026-12-22 check): Muse ki machine par Harness install nahi hai, aur wahan chalana bhi theek nahi — ye Docker server platform hai (`docker run -p 3000:3000 -p 3022:3022 -v /var/run/docker.sock:/var/run/docker.sock harness/harness`), machine par Docker hai hi nahi aur RAM bhi taqreeban full hai. Asad ke kaam ki asal cheez Agent Harness wala concept hai, jo pehle se Muse/Antigravity/Claude Code mein mil raha hai. Agar kabhi apna Git + CI/CD server chahiye ho to ye repo us ke liye hai, kisi alag server/VPS par chalega.

## Reel DhVbL5gB7e1 — Obscura, AI agents ke liye headless browser (Asad, 2026-12-24, reminder: PC par install karna hai)

Source reel: https://www.instagram.com/reel/DhVbL5gB7e1/ (@techwithjulie, "Comment Obscura for the GitHub link")
Repo: [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura) — Apache-2.0, Rust, ~43k stars (reel ka dawa, repo README se verify)
Website: https://obscura.sh

- AI agents aur web scraping ke liye free open-source headless browser, Chrome ka replacement nahi, agent ke liye halka browser hai
- Rust mein bana, V8 JavaScript, Chrome DevTools Protocol endpoint Puppeteer/Playwright ke liye
- Apne tests mein static page ~51ms vs Chrome ~500ms, takreeban 10x tez (repo benchmark)
- Built-in MCP server: `obscura mcp` — Claude Desktop/Cursor se connect, agent websites khol, parh, click aur compare kar sakta hai
- Cloudflare ke Kitesurf prototype ki inspiration bhi yehi tha (repo README)
- Windows install: GitHub Releases se `obscura-x86_64-windows.zip` download, extract, folder PATH mein. Ya Scoop: `scoop install https://raw.githubusercontent.com/h4ckf0r0day/obscura/main/scoop/obscura.json`
- Claude Code: `claude mcp add obscura -- /path/to/obscura mcp`

## Reel DhQWBl3BWax — Self-improving agents, 20 repos ka dawa (Asad, 2026-12-25)

Source reel: https://www.instagram.com/reel/DhQWBl3BWax/ (@moolchandani_nanak, "Comment LOOP")
Reel mein sirf 5 repos dikhaye gaye, baaki 15 comment LOOP par DM mein band hain, woh list hasil nahi hui. Neeche wohi 5 hain jo reel mein naam aur repo ke saath verify hue. Sab Karpathy ke loop par hain: try karo, jo kaam kare rakho, jo na kare phenk do, bar bar.

1. [karpathy/autoresearch](https://github.com/karpathy/autoresearch) — Karpathy ka apna loop, raat bhar experiments, jeet rakho haar phenko. README MIT kehta hai lekin LICENSE file nahi hai, code copy karne se pehle ye note karo. NVIDIA GPU chahiye, LLM training ke liye hai.
2. [trevin-creator/autoresearch-mlx](https://github.com/trevin-creator/autoresearch-mlx) — MIT, Apple Silicon Mac port, cloud bill nahi. Asad ke Windows PC par nahi chalega.
3. [algorithmicsuperintelligence/openevolve](https://github.com/algorithmicsuperintelligence/openevolve) — Apache-2.0, DeepMind AlphaEvolve ka open-source version, code ki kai versions bana kar best rakhta hai. Model API ka kharcha alag.
4. [ReflexioAI/reflexio](https://github.com/ReflexioAI/reflexio) — Apache-2.0, self-improvement harness, user ki correction ko rule bana kar yaad rakhta hai taake doosri dafa na kehna pare. Kuch advanced features paid tier mein hain.
5. [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) — Apache-2.0, local-first Markdown memory jo Codex, Claude Code, Cursor sab mein saath chalti hai. Setup mein API key lag sakti hai.

Muse mein install (2026-12-25): in 5 repos ko blind install nahi kiya. In ka pattern Muse ki auto-research custom skill mein adapt kiya gaya hai (goal, number, baseline, ek change, verify, keep/revert, correction se rule, ledger). Asad ke PC par in mein se kuch install karna ho to pehle ek project par test karo, khaas taur par OpenEvolve aur Reflexio.

## Reel DemPznRtW1j — Vibe-coded design tells, anti AI-slop checklist (Asad, 2026-12-25)

Source reel: https://www.instagram.com/reel/DemPznRtW1j/ (@nataindata, Natalie Data Engineer)
Caption ka matlab: Claude skills behtar use karo. Reel mein vibe-coded design ki pehchan ke 30 tells hain, combination pehchan hai, ek tell akela jurm nahi.

- Rang: harsh/rainbow gradient, radial orbs, neon, basic pastel, purple-black
- Icons/font: default icon set bina wajah, sparkle/emoji icons, default font bina wajah, em dash, "it's not x, it's y"
- Satah/layout: pure white, dot grid, drop shadow har jagah, liquid glass, soft radius har cheez par, 3 feature cards row, bento grid, colored left stripe, checkmark bullets, 3 pricing tiers, terminal sajawat
- Saboot/state: fake testimonials, asal demo nahi, skeleton loader nahi, hover sajawat, animated arrows, TOS/privacy policy nahi
- Hamari research mein add ho gaya: OMNISOCIAL-ANTI-SLOP-RESEARCH aur omnisocial-ux-design skill, har design/QA mein check hoga
