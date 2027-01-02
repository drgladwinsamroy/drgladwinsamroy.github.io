# Project State — Persistent Agent Handoff

> **Bootstrap pointer:** Every agent must read `AGENTS.md` first, then read this file before inspecting or changing the portfolio. Update this file after each meaningful task so a new session can resume without asking the owner to repeat project history.

## Project identity

- Owner / GitHub username: `drgladwinsamroy`
- Repository: https://github.com/drgladwinsamroy/drgladwinsamroy.github.io
- Repository slug: `drgladwinsamroy/drgladwinsamroy.github.io`
- Default branch: `main`
- Website: https://drgladwinsamroy.github.io/
- Site type: static GitHub Pages professional portfolio
- Preferred implementation: semantic HTML, CSS, vanilla JavaScript; keep the stack lightweight.
- Professional display name: Dr Gladwin Samroy.

## Why this file exists

This file is the durable, repository-backed memory pointer for future coding agents. Chat sessions may be separate and model memory is not a reliable project log. The agent must read this file at initialisation, reconcile it with the live repository, and continue the recorded work. Agents must update it before ending a task.

## Current repository state (verified 2027-01-02)

- Repository exists under the new owner `drgladwinsamroy`.
- GitHub API reports default branch `main`, public repository, and write/admin permissions for the connected GitHub integration.
- Root files observed: `README.md`, `index.html`, `profile.jpg`, `robots.txt`, and `sitemap.xml`.
- `index.html` contains the portfolio sections: About, Professional Journey, Projects & Initiatives, Achievements & Awards, and Connect. Medical learning notes and healthcare career information cards have been removed (2027-01-03).
- The page currently references `profile.jpg`; README notes that the image is 220 × 220 pixels. Do not upscale it; request/use a higher-resolution original if image sharpness needs improvement.
- Existing social links include Instagram profiles for Ask Your Doctor, @themed_by_te, and @medpath_career. An Instagram icon is embedded in the page.
- Existing achievement content includes the University Bronze Medal (VMRF), WHO Academy BEC course, approved Tamil Nadu Homoeopathy Medical Council registration, and Rotary Club of Happy Salem Doctor's Day Recognition Award.
- Existing project content includes Ask Your Doctor and the concept-stage FCRI–India family cancer-risk project.
- The current HTML already uses the canonical URL `https://drgladwinsamroy.github.io/` in canonical/Open Graph metadata.
- GitHub Pages publishing configuration and the currently deployed live page were **not independently verified in this task**. Do not claim deployment success based only on repository commits.

## Owner-approved project requirements and history

- The intended public username and user-site URL are `drgladwinsamroy` and `drgladwinsamroy.github.io`, replacing the former username `gladwincool636`.
- The owner previously requested a professional portfolio with Home/About, Professional Journey, Projects, Medical Education, Achievements, and Connect content.
- The owner asked to use their supplied professional photograph, display the name **Dr Gladwin Samroy**, show Instagram branding/icons beside Instagram links, and add the Rotary Club of Happy Salem Doctor's Day Recognition Award.
- Keep existing confirmed content and links. Never invent a LinkedIn URL, professional email address, CV, publication details, or other contact information.

## Completed in this task (2027-01-02)

- Fixed profile portrait cropping: `.profile-photo` now uses natural image height (`height:auto`, `aspect-ratio:auto`) and `object-fit:contain` rather than a forced square with `object-fit:cover`. This preserves the full portrait, including face and clothing. Commit: `59e3bbf1bed6970b2490c2c899a9af0693917cb1`.

- Optimised `index.html`: added high-priority profile-image preload, Open Graph/Twitter image metadata, Person JSON-LD structured data, explicit image dimensions matching the rendered square profile image, improved mobile navigation overflow handling, anchor scroll offsets, and subtle card/button hover states while preserving reduced-motion support.
- Verified the updated HTML was committed to `main`; JSON-LD parses as valid JSON and the final stylesheet contains real line breaks (not escaped literal sequences).
- Verified the live homepage responds and continues to expose the expected portfolio content; `robots.txt` and `sitemap.xml` are reachable. The live content fetcher could not extract the binary `profile.jpg` (empty content), so image rendering/visual sharpness is **not independently verified** by that fetch.
- Optimization commits: `906bb63d12f69e32956120353c8e804df9c531e3` (site enhancements) and `179b27860e210e1e634e83552dc3f1aa2dd07bd7` (stylesheet formatting correction).

- Created `AGENTS.md` with mandatory session bootstrap instructions, engineering standards, safety constraints, and a persistent memory update protocol.
- Created this `PROJECT_STATE.md` handoff pointer.
- Updated `README.md` to explicitly identify the new owner/repository username and document the agent continuity process.
- Commit IDs are recorded below; follow-up read-back verification was performed.

## Open items / next actions

1. **Visual QA of the latest deployment.** Confirm the new profile photo actually renders sharply on desktop and mobile; the text-based live fetch could not inspect the binary image. Also check real-device layout and social preview rendering.
2. **Verify GitHub Pages settings.** Publishing appears live, but the Pages settings themselves were not independently inspected; confirm the source branch and root directory if needed.
3. **Check LinkedIn integration.** The owner previously wanted a LinkedIn profile link/icon, but a confirmed LinkedIn URL is not present in the current page/context. Do not guess it; ask the owner when ready.
3. **CV and contact details.** Add a downloadable CV and professional email/contact method only when the owner supplies or approves the exact file/details.
4. **Profile image quality.** Current `profile.jpg` is reported as 220 × 220. Preserve it until a higher-resolution original is supplied.
5. **Run a comprehensive QA pass** after any design/code changes: mobile and desktop layouts, keyboard/accessibility, all links and images, HTML validity, metadata, sitemap/robots, console errors, and page performance.

## Decisions / constraints to preserve

- Keep the current static GitHub Pages architecture unless a concrete requirement justifies changing it.
- Keep the visual direction professional, clean, and medical-portfolio appropriate; the existing palette is white/teal/dark navy.
- Do not change repository ownership, repository name, canonical URL, DNS, or Pages settings casually.
- Do not claim a task is deployed until the live website has been checked.
- Never put secrets, access tokens, passwords, or sensitive personal information in this repository.
- Preserve factual accuracy in all medical/professional claims and do not fabricate credentials, specialist status, experience, testimonials, or awards.

## Agent activity log

- **2027-01-02:** Inspected repository `drgladwinsamroy/drgladwinsamroy.github.io`. Confirmed repository owner, public visibility, default branch `main`, root files, and current portfolio content through GitHub API. Created the agent bootstrap and persistent handoff files, then updated README and recorded the commit IDs.
- **2027-01-02:** Optimised portfolio metadata, image priority, structured data, mobile navigation, and interaction polish. Validated JSON-LD and stylesheet formatting; checked live homepage, robots.txt and sitemap availability.
- **2027-01-02:** Corrected portrait cropping by preserving its natural aspect ratio and displaying the complete image.
- **Earlier project history (from prior conversation context):** The repository was initially referenced under `gladwincool636`; the owner changed to `drgladwinsamroy` to obtain the matching user-site URL. A prior deployment setup step was discussed, but live/Pages status was not confirmed in the available history.


## Completed in this task (2027-01-03)

- Removed the “Medical learning & notes” and “Healthcare career information” cards and their Instagram links from the Projects & Initiatives section.
- Updated the page description and hero summary to remove the health-education emphasis while retaining the professional portfolio, qualification, clinical practice and digital-health content.
- Updated `index.html` directly on `main`. Commit: `ab8df1b27adb3db74f7af91a7222aef8df3a34fc`.
- Repository write succeeded. Live GitHub Pages deployment and visual rendering have not yet been independently verified.



## Completed in this task (2027-01-03) — premium portfolio redesign

- Redesigned `index.html` directly on `main` (no branch created), retaining the existing profile photo, verified qualification/institution/registration facts, WHO Academy BEC course, VMRF Bronze Medal, Rotary Club of Happy Salem Doctor’s Day award, Ask Your Doctor and FCRI–India projects, and existing Instagram link.
- Added a two-column hero with portrait, premium teal/navy visual system, responsive layout rules, sticky navigation, a four-entry professional journey timeline, differentiated project cards, balanced four-card achievements grid, clearer Connect panel, visible keyboard focus styling, and subtle motion with reduced-motion support.
- Commit: `e9f700a562288c907df941621cb558fc7d1e217a`.
- TinyFish website QA run `d9734b70-7ca8-4187-81ab-9c37ad545087` initially observed an older cached/deployed version with a single achievement card; do not treat that first snapshot as the final deployment state.
- Follow-up fresh-URL TinyFish QA run `bc0a3fe2-9b7f-413b-b323-031416489767` confirmed the live GitHub Pages page now shows all four achievement cards (University Bronze Medal, WHO Academy BEC, Tamil Nadu Homoeopathy Medical Council registration approved, Doctor’s Day Recognition Award) and the portrait in the right-hand hero column. Live deployment is accessible and the redesigned styling is present.
- Main QA observations: hero/portrait, sticky nav, all five in-page anchors, About facts, journey, two projects and Instagram link, Connect/footer, no visible clipping/overlap/horizontal overflow/broken image, legible typography all passed in desktop browser inspection. No data changed and no test records created.
- **UNVERIFIED:** mobile viewport could not be resized in the TinyFish test environment; keyboard focus indicators were not fully exercised by keyboard. No visible deployment SHA/build ID was exposed by the page.
- Next: perform a real narrow-screen check on a phone (including horizontal nav scrolling and portrait scaling), then a keyboard-only tab pass. No additional plugin is required; existing TinyFish Website QA was sufficient.


## Completed in this task (2027-01-03) — portrait and heading refinement

- Removed the short decorative line before all eyebrow/section labels by disabling `.eyebrow::before`; the actual h1/h2/h3 headings had no stray leading characters.
- Simplified the portrait presentation: removed the offset decorative frame and layered white card, retained the full image without cropping, and applied a single rounded image treatment with a restrained shadow.
- Increased eyebrow label and card/project heading sizes for stronger legibility and clearer visual hierarchy.
- Updated `index.html` directly on `main`. Commit: `d675539712c03aa2821a6057605ec4b579d066a0`.
- TinyFish read-only baseline audit (run `f60040e1-80dd-4571-889a-f46b80a13585`) inspected the live site at desktop width (~1440px): portrait asset reported as 1000×1000 with white background; six eyebrow labels had intentional leading line decorations; main h1/h2/h3 had no leading marks and heading hierarchy was judged consistent. Responsive testing was not possible because viewport resizing was unavailable.
- **UNVERIFIED:** live deployment of commit `d675539712c03aa2821a6057605ec4b579d066a0` and visual result after the change; mobile/tablet appearance remains untested.
- Next: run a fresh read-only TinyFish check against the deployed page, then request owner review on their Android phone for narrow-screen portrait and typography appearance.
