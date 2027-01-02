# AGENTS.md — Repository operating instructions

## Mandatory session bootstrap (read before doing any work)

1. Read `PROJECT_STATE.md` in full. It is the persistent handoff/memory pointer for this repository.
2. Read `README.md` for the current project overview and `index.html` before changing site content or structure.
3. Check the current GitHub repository, default branch, latest commit, working deployment configuration, and live site before assuming prior work is complete.
4. Compare the actual repository with the "Current state", "Completed", and "Next actions" sections in `PROJECT_STATE.md`. Repository contents and fresh verification take precedence over stale notes.
5. Continue from the recorded next action. Do not ask the owner to repeat information already recorded in these files.

## Persistent agent memory protocol

- `PROJECT_STATE.md` is the single source of truth for cross-session project continuity. This is a repository-backed handoff pointer, not hidden model memory.
- At the end of every meaningful task, update `PROJECT_STATE.md` in the same branch with:
  - date (ISO 8601), task performed, files changed, and commit SHA(s);
  - verification performed and exact outcomes;
  - current blockers / information still required from the owner;
  - the next concrete action, in priority order;
  - any decisions or constraints that future agents must preserve.
- Keep the state concise, factual, and current. Mark unverified items as **UNVERIFIED**; never turn assumptions into facts.
- Preserve useful prior history in a short dated activity log. Do not erase unresolved tasks until they are verified complete.
- If a task is interrupted, update the state before stopping whenever possible. On the next session, resume from the last recorded checkpoint.
- Never store passwords, access tokens, private keys, recovery codes, session cookies, or other secrets in repository files, commits, issues, or logs. Do not store sensitive personal information.

## Project identity and non-negotiable facts

- GitHub owner / username: `drgladwinsamroy`.
- Repository: `drgladwinsamroy/drgladwinsamroy.github.io`.
- Public website: https://drgladwinsamroy.github.io/
- Default deployment branch: `main`; expected publishing directory: repository root (`/`). Verify GitHub Pages settings before changing them.
- Professional display name: **Dr Gladwin Samroy**.
- This is a professional medical portfolio. Keep claims accurate, evidence-conscious, and limited to qualifications, registrations, awards, projects, and experience confirmed by the owner or existing approved content.

## Engineering standards

- Prefer the existing lightweight static-site stack (semantic HTML, CSS, vanilla JavaScript) unless there is a clear, documented reason to change it. Do not introduce a framework or backend unnecessarily.
- Keep the site responsive, mobile-first, accessible, keyboard navigable, and compatible with reduced-motion preferences.
- Use semantic landmarks, meaningful link text, descriptive image alt text, visible focus states, and appropriate colour contrast.
- Optimise images; do not upscale the existing low-resolution profile image. Preserve the owner's approved photograph unless explicitly asked to replace it.
- Keep SEO metadata, canonical URL, Open Graph metadata, `robots.txt`, and `sitemap.xml` consistent with the canonical site URL.
- Use external links safely (appropriate `rel` attributes). Do not add tracking, third-party scripts, analytics, forms, or data collection without an explicit need and owner approval.
- Never invent email addresses, social profile URLs, publications, credentials, dates, patient stories, testimonials, or achievements. Ask only for information that is genuinely missing.
- Do not add medical claims, guarantees, or misleading professional/specialist designations.

## Required workflow for every change

1. **Inspect:** read relevant files and repository history; establish the current state.
2. **Plan:** identify scope, affected files, risks, and acceptance criteria.
3. **Implement:** make the smallest maintainable change; preserve existing working content.
4. **Validate:** check HTML structure, links/assets, responsive layouts, accessibility, SEO, console/runtime errors, and relevant user journeys. Use actual test evidence.
5. **Deploy:** use the configured GitHub Pages workflow/branch. Do not change domain or publishing settings without a reason and explicit authorization.
6. **Verify live:** inspect the deployed URL after publishing; distinguish a successful commit from a successful deployment.
7. **Handoff:** update `PROJECT_STATE.md` with commit IDs, test results, blockers, and the next action.

## Safety and change control

- Do not delete or overwrite user content or assets without inspecting them first.
- Do not publish credentials or private data.
- Avoid force pushes, history rewrites, repository transfers, domain changes, and destructive operations unless explicitly requested.
- If a required external account sign-in, CAPTCHA, or owner-only approval is encountered, stop and explain the exact action needed; never ask the owner to paste credentials into chat.
- A green commit/API response alone is not proof that the website is live or correct.
