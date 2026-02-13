# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

CHaiMPION onboarding sprint: Build 2-3 small, complete products in domains where I have taste. Learn the full pipeline by shipping.

## Hard Requirements

### Mandatory Pipeline (Every Project)

```
INTAKE → DATA → PROMPTS → DEPLOY
```

1. **Intake**: Capture what the user knows, structure it for the system
2. **Data**: Real database (JSON/SQLite), not placeholders
3. **Prompts**: Adaptive logic that reasons differently per user
4. **Deploy**: Live public URL (not localhost, not a notebook)

### Deliverables

- **Live URL**: Publicly accessible, working end-to-end
- **Repo**: Code in version control
- **10+ real users**: Ship to real people, collect feedback, iterate
- **Polish**: If it doesn't feel finished, it's not finished
- **Walkthrough**: Explain every decision (task → process → meta)

### Explain How We Built It

For each feature/decision, document:
- **Task**: What we were trying to solve
- **Process**: How we approached it, what we tried
- **Meta**: What we learned, what patterns emerged

## Project Structure

```
champ_project/
├── inbox/           # Incoming tasks/briefs
├── outbox/          # Completed deliverables
├── activity_log.md  # Activity tracking
└── README.md
```

## Current Status

Day 0 - Project selection and planning phase.

## 7-Day Plan (v1 ships by Day 2)

### Day 1: Foundation
- [ ] Pick project domain (familiar territory)
- [ ] Sketch data model (what fields, why)
- [ ] Populate real data (JSON/SQLite)
- [ ] Set up repo

### Day 2: Ship v1
- [ ] Build intake flow (user input → structured data)
- [ ] Write prompt chain (adaptive logic)
- [ ] Deploy to public URL
- [ ] **v1 LIVE** - ugly but working end-to-end

### Day 3-4: Feedback Round 1
- [ ] Send to 5+ users
- [ ] Collect feedback (what broke, what confused)
- [ ] Fix critical issues
- [ ] Start Project 2 (parallel build)

### Day 5-6: Polish + Project 2
- [ ] Polish Project 1 (UX, copy, edge cases)
- [ ] Ship Project 2 v1
- [ ] Send both to 10+ total users

### Day 7: Wrap
- [ ] Final feedback integration
- [ ] Document decisions (task → process → meta)
- [ ] Prepare walkthrough
- [ ] Both projects polished and live
