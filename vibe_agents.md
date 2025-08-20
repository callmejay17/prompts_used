# 🤖 VIBE_AGENTS.md  
### CodeCrafts Adventure — Multi-AI Vibecoding Prompts  

This file contains prompts tailored for different AI agents to help build, test, and launch **CodeCrafts Adventure**. Copy & paste them into the appropriate AI tool (GPT-5, Claude, Cursor, Copilot, MidJourney, Suno, etc.).  

---

## 🔹 1. Frontend (Next.js + Tailwind + Monaco Editor)
**Prompt:**
```
You are my frontend dev.
We’re building CodeCrafts Adventure — a pixel-art coding RPG (see PRD).

Framework: Next.js + TailwindCSS + Monaco Editor.
Tasks:
- Scaffold a Next.js project with clean folder structure (/components, /pages, /game).
- Integrate Monaco Editor in a split screen layout (editor left, game/pixel UI right).
- Apply retro pixel-art vibes (colors: earthy greens, browns, blues, golds).
- Use Tailwind for styling, keep it responsive (desktop + tablet).
- Create reusable components for XP bar, dialogue box, retro buttons.

Deliver: Code snippets + file placement instructions.
```

---

## 🔹 2. Backend (Node.js + Express + PostgreSQL)
**Prompt:**
```
You are my backend engineer.
We’re building CodeCrafts Adventure — a coding RPG with quests, XP, and bug enemies.

Stack: Node.js + Express + PostgreSQL.
Tasks:
- Design REST API endpoints for users, quests, XP system.
- Implement JWT authentication (support Google/GitHub OAuth).
- Store quests in JSON/YAML but serve them via database-backed API.
- Create endpoints for saving progress, fetching quests, leaderboards.
- Ensure security with input validation & anti-cheat checks.

Deliver: Express routes, DB schema (Postgres), and file structure.
```

---

## 🔹 3. Code Execution Sandbox (Dockerized Python + JS)
**Prompt:**
```
You are my sandbox architect.
We need a secure code execution environment for CodeCrafts Adventure.

Requirements:
- Docker containerized services for Python + JavaScript.
- Enforce execution timeouts (2s) & memory limits.
- No network/file system access inside container.
- API: send code → container executes → return output + error logs.
- Map errors to Bug Enemies (syntax bug, logic bug, recursion bug).

Deliver: Dockerfile, Node.js sandbox runner, and security notes.
```

---

## 🔹 4. Game Logic & Pixel Vibes (Sprites & Assets)
**Prompt:**
```
Create pixel-art sprites for CodeCrafts Adventure.

Style: 8-bit/16-bit retro fantasy.
Resolution: 64x64 or 128x128.
Background: Transparent.
Palette: Earthy greens, browns, blues, gold accents.

Assets Needed:
- Player avatars (customizable: hair, outfits, colors).
- Rival sprite (glitchy Bug Curse themed).
- Mentor NPC (wizard with staff).
- Bug enemies: Syntax Bug, Logic Bug, Recursion Bug.
- UI: XP bar, dialogue box, retro buttons.

Deliver: Separate transparent PNG sprites optimized for sprite sheets.
```

---

## 🔹 5. Music / SFX
**Prompt:**
```
Compose looping 8-bit chiptune tracks for CodeCrafts Adventure.

Tracks:
1. Title Screen — energetic adventure vibe.
2. Quest Exploration — calm lo-fi pixel beats.
3. Rival Battle — glitchy, tense chiptune.
4. Victory — short retro fanfare.

Requirements:
- 30–60s seamless loops.
- 8-bit/SNES-inspired.
- Export: .ogg or .wav.
```

---

## 🔹 6. Worldbuilding / Lore
**Prompt:**
```
You are my lore master.
We are writing flavor text & NPC dialogues for CodeCrafts Adventure.

Act 1 quests:
- Variable Village (use variables).
- Looping Forest (use loops).
- Conditional Castle (use if-else).

Tasks:
- Write 5 mentor hints (encouraging).
- Write 5 rival taunts (bug-themed insults).
- Keep lines short (fits RPG text box).
- Tone: mix fantasy & hacker humor.

Deliver: Dialogue lines in JSON array.
```

---

## 🔹 7. QA / Testing
**Prompt:**
```
You are my QA tester.
We are testing CodeCrafts Adventure (MVP features).

Focus: Quest system + XP system.

Checklist:
- Quests load correctly from JSON.
- Wrong answers spawn correct Bug enemies.
- XP & leveling system works.
- Save/load progress functions.
- Responsive layout across devices.

Deliver: Jest test cases (frontend) + Playwright scripts (end-to-end).
```

---

## 🔹 8. Docs / README
**Prompt:**
```
You are my documentation writer.
We are building CodeCrafts Adventure (see PRD).

Task: Write a GitHub-ready README.md with:
1. Overview (from PRD executive summary).
2. Tech stack (Next.js, Tailwind, Monaco, Node, Postgres, Docker).
3. How to run locally (install, docker-compose up).
4. Folder structure explanation.
5. How to add new quests (JSON format).
6. Roadmap (from PRD).
7. Screenshots placeholders.

Tone: Fun hacker/pixel vibe but professional.
Format: Markdown.
```

---

## 🔹 9. Growth / Community
**Prompt:**
```
You are my growth strategist.
We are launching CodeCrafts Adventure (gamified coding RPG).

Task: Create a 2-week community growth plan.

Requirements:
- Platforms: Twitter, Discord, Reddit, GitHub.
- Content: pixel GIFs, devlogs, memes, lore teasers.
- Engagement: coding clubs, gamedev subreddits.
- KPIs: 30% daily return, 70% quest completion.

Deliver: Daily campaign schedule with post examples.
```

---

# ✅ Usage Guide
- Choose the right AI for each prompt (GPT-5, Claude, Cursor, Copilot, MidJourney, Suno, etc.).
- Paste the corresponding prompt when working on that phase.
- Keep results stored in `/docs/agents/` for organization.

---

*"CodeCrafts Adventure is more than a game — it’s a quest to learn, build, and vibe."*

