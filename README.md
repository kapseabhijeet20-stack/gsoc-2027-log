   # My GSoC 2027 Journey
This repository documents my journey towards Google Summer of Code (GSoC) 2027 as a third-year B.Tech Computer Science student. Becoming a GSoC contributor has been my goal since 11th grade. This log tracks my learning, contributions, and progress towards achieving that goal.

Day 1 (18 Oct 2026): Created this log. First PR merged — First Contributions #126915.

Day 2 (19 Oct 2026): Learned to use the terminal to clone a repository, commit changes, and push them to GitHub for the first time.

Day 3 (20 Oct 2026): Learned about Git branches and created my first pull request using the terminal.

Day 4 (14 Dec 2026): Resumed my GSoC preparation after college practicals and end-semester examinations. Updated the repository README with a project description and resumed tracking my progress.

# Locking in: Godot + GSoC 2027

**Committed:** 2026-12-17
**Target:** GSoC 2027 selection via Godot Engine
**Sprint window:** Dec 17, 2026 → Mar 15, 2027 (13 weeks)

---

## Thesis

Max-chance GSoC selection comes from merged PRs and mentor recognition before proposals open — not from certifications, not from a polished proposal written in isolation. Narrow hard, show up every week in one community, let mentors see your name before the application.

## Target org: Godot Engine

- GDScript is Python-like → productive in 3–4 weeks of serious work
- Active XR module (OpenXR) → aligns with Meta Quest 2 access and spatial-computing direction
- Large welcoming community, clear contribution docs, regular GSoC participant
- Visual/design sense matters for engine tooling — plays to actual strength
- Project ideas span a range — not every idea needs engine-core C++ wizardry

**Backup org (only if Godot 2027 ideas don't match):** CCExtractor Development or FOSSASIA. Pick one by Feb 18 when orgs are announced. Do not apply to both.

---

## Skill stack

1. GDScript fluency
2. Godot engine navigation (build from source, find things in the codebase)
3. Git/GitHub — advanced (forks, rebase, PR hygiene, conflict resolution)
4. 3D math — vectors, transforms, quaternions (operational, not academic)
5. OpenXR basics — poses, spaces, actions
6. C++ basics — enough to read Godot's core, write small patches
7. Shader basics — GLSL, Godot's shading language
8. Linux command line + VS Code + debugger workflow

No cert chase. These eight only.

## Resources (all free)

- **GDScript + Godot:** official Godot docs "Step by step" + GDQuest "Learn GDScript From Zero" (YouTube)
- **3D math:** Freya Holmér "Math for Game Devs" (YouTube)
- **Git deep:** Learn Git Branching (interactive) + Pro Git book ch. 1–3
- **C++:** learncpp.com ch. 1–12
- **OpenXR:** Khronos OpenXR spec intro + Collabora Monado docs
- **Shaders:** The Book of Shaders + Godot shader docs
- **Contribution workflow:** Godot's CONTRIBUTING.md + "Getting Started with contributions" wiki

---

## Phase plan

### Phase 1 — Dec 17 to Jan 18 (skill floor + org embed)
- Install Godot, build from source on M1
- Join Godot Rocket.Chat contributors channel — lurk, then substantive questions
- C++/DSA sprint continues
- Shortlist primary + backup org

### Phase 2 — Jan 18 to Feb 18 (community embed)
- Filter issues: `good first issue`, `help wanted`, `beginner`
- Fix one. Open PR. Get it reviewed and merged.
- Then a second, slightly harder one.
- Two merged PRs before orgs are announced = strongest signal

### Phase 3 — Feb 18 to Mar 15 (lock the project)
- When org confirmed, read every idea on their list
- Pick 1–2 matching where you've already contributed
- Email the listed mentor — short message: who you are, PRs merged, which idea, one specific question showing you read the code
- Build a tiny prototype of the hardest unknown part. Share unprompted.

### Phase 4 — Mar 15 to Mar 30 (proposal)
- Draft early. Share with mentor by day 3–5 of the window. Iterate twice.
- Structure: problem, deliverables week-by-week, test plan, prior PRs as evidence, why you specifically.
- Submit 48 hours before deadline.

---

## Week-by-week

### Vacation sprint — Dec 17 to Jan 6 (6 hrs/day)
- **Week 1:** Install Godot, build from source on M1, finish "Your first 3D game" tutorial, Learn Git Branching
- **Week 2:** GDScript fluency via GDQuest + build 2 small scenes from scratch (not tutorials)
- **Week 3:** First dive into Godot source — read 1 module (start with `scene/` or `editor/`), take notes

### Semester starts — Jan 7 to Feb 17 (4 hrs/day)
- **Weeks 4–5:** C++ learncpp ch. 1–6, Godot CONTRIBUTING.md, start reading open issues
- **Weeks 6–7:** First `good first issue` PR — merged before Feb 1
- **Weeks 8–9:** Freya math series, OpenXR spec read-through, XR module exploration in Godot

### Orgs announced Feb 18 → application
- **Weeks 10–11:** Second PR (harder, ideally XR or editor), build small Quest 2 demo in Godot, first mentor contact
- **Weeks 12–13:** Proposal draft, mentor iteration, submit by Mar 28

---

## Daily templates

### Vacation day — 6 hrs
- 2 hr: Godot/GDScript practice
- 2 hr: C++ or Godot source reading
- 1 hr: Git/community
- 1 hr: Side skill of the week (math, shaders, or OpenXR)

### Semester day — 4 hrs
- 45 min: C++/DSA or math (rotating — doubles for GATE)
- 90 min: Godot deep work (reading source, fixing issue, building demo)
- 45 min: Community (mailing list, issues, docs)
- 30 min: Log entry + plan tomorrow

Sleep by 11 PM. No exceptions during exams.

---

## What gets dropped (immediately)

- Alison GenAI course
- 1Stop.ai Data Science
- Any Udemy/Coursera cert chase
- Data-science Python work
- New side projects outside Godot + GATE + flagship maintenance
- Rotaract commitments beyond what's already scheduled

Portfolio projects (PRI, Pralay, Rotaract site, salon app) → **maintenance-only** until Mar 31. No new features.

## Infrastructure (set up Dec 17–20)

1. Godot 4.x installed + built from source
2. VS Code with C++ + GDScript extensions configured
3. GitHub: fork godotengine/godot, set upstream remote
4. Rocket.Chat account → Godot contributors channel
5. Calendar: block 4 daily hours as recurring events
6. This repo: `/godot-journey/` folder, first entry today

---

## What decides selection

1. Merged PRs in that org before applying (biggest factor)
2. A mentor who already recognizes your name
3. A proposal shaped by mentor feedback, not written in isolation
4. Realistic week-by-week plan, not a feature wishlist

## What to avoid

- Applying to 4+ orgs — dilutes everything
- "I'm interested, please guide me" messages — instant filter
- Polishing a proposal for an org you haven't contributed to
- Treating OpenCV as the only option — if their 2027 ideas don't fit, backup is the real shot
