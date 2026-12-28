# AGENTS.md — AI Note-Making Instructions

This repository is a personal **production engineering & revision knowledge base** covering **Playwright Automation, DSA, Web Development, CS Fundamentals**, and related topics.

When creating or updating notes in this repo, follow these rules strictly:

---

## 1. Writing Style & Tone
- **Simple, clear, and easy to understand:** Explain concepts in plain everyday English first. Avoid unnecessary academic jargon; if a technical term is needed, explain it in one simple sentence.
- **Built for fast revision:** Use bullet points, comparison tables, bold keywords, and short code snippets instead of long walls of text.
- **Production-focused:** Always connect theory to *why it matters in real-world production code* (e.g., edge cases, performance, security, maintainability, debugging).

---

## 2. Folder & File Naming
- **Topic folders:** Use `Pascal_Snake_Case` at the repo root (e.g., `Playwright_Automation/`, `DSA/`, `Web_Development/`, `CS_Fundamentals/`).
- **Note files:**
  - Single-file topic: `<Topic_Name>/<Topic_Name>_Notes.md`
  - Multi-file topic (e.g., DSA or Web Dev): `<Topic_Name>/<Subtopic>_Notes.md` (plus a `<Topic_Name>/README.md` index if there are 3+ files).
- **Always update root `README.md`** whenever a new topic folder or major note file is added. Keep the `README.md` index **sorted alphabetically**, and **only list topics that actually exist** in the repo (never add "Coming soon" or planned topics, and never mention `AGENTS.md` or `TEMPLATES/` in `README.md`).

---

## 3. Standard Note Structure
Use `TEMPLATES/Note_Template.md` as the starting point for every new note:
1. **Quick Overview** — What this topic is and where it's used in production (2–4 lines).
2. **Core Concepts (In Simple Words)** — Clear explanations with analogies or mental models.
3. **Syntax / Code Examples** — Clean, runnable, well-commented examples.
4. **Production Patterns & Best Practices** — What senior engineers actually do in real projects.
5. **Common Mistakes & Gotchas** — What breaks in production and how to avoid it.
6. **Quick Revision Cheat Sheet** — A 1-minute summary table for interview/last-minute revision.

---

## 4. Topic-Specific Expectations
- **DSA:** Time & space complexity (`Big-O`), intuitive pattern recognition ("when to use this"), dry-run trace, and clean code.
- **Web Development:** Request/response flow, practical architecture, security/performance defaults, and real-world config/code.
- **CS Fundamentals (OS, DBMS, Networks, System Design):** Clear diagrams (Mermaid or ASCII), real-world trade-offs, and how it shows up in production debugging or scaling.
- **Automation / Testing:** Flake-free patterns, CI/CD readiness, secrets handling, and maintainable architecture.

---

## 5. Quality Checklist Before Finishing
- [ ] Language is simple, direct, and beginner-friendly without losing production depth.
- [ ] Tables or bullet lists are used for comparisons and commands.
- [ ] No hardcoded secrets or placeholder junk left unexplained.
- [ ] Root `README.md` is updated with a working relative link to the new note.
