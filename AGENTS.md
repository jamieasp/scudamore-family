# Agent Guidelines — Scudamore & Whittern Family Archive

This repository (`jamieasp/scudamore-family`) is a standalone static family tree Progressive Web App sharing its UI/PWA shell with the sibling family archives.

## 1. Strict Privacy Boundary
- **Never copy family data between repositories.** All people (`PEOPLE`), places (`PLACES`), migrations, stories, document scans (`DOC_SCANS`), images (`images/`), KML files, and family-specific titles/links belong exclusively to this repository.

## 2. Keep Shared UI, Style, and Functionality in Sync
- Whenever changing **shared UI, styling, layout, icons, favicon, PWA config (`manifest.webmanifest`, `sw.js`, `icons/`), accessibility, or interactive behavior** (People list, Tree/Fan chart, Places map, Modal, Lightbox):
  1. Load the **`family-archive-sync`** skill (or read `.agents/skills/family-archive-sync/SKILL.md`).
  2. Note that `index.html` uses precompiled inline Tailwind CSS, so verify any newly added utility classes exist in its `<style>` block.

## 3. Keep the Stories Tab Narrative Arc Up to Date
- Whenever notable new discoveries, ancestors, places, stories, archival photos, or primary documents are added to this archive, check the **narrative arc** at the top of the **Stories** tab and update it if the new material adds an important chapter, date span, location, or highlight.

## 4. Keep the Places List & Map Up to Date
- Whenever new ancestral places, residences, parishes, churches, or migration paths are discovered, add them to `PLACES` (with coordinates and linked `people`) and `MIGRATIONS` (where relevant) so the **Places** list, interactive map, and KML export stay complete.

## 5. Keep `README.md` Up to Date
- Whenever notable new ancestors, branches, generation depth, date spans, places, archival imagery, or app features are added, update `README.md` so its live summary, counts, and highlights stay accurate (without referencing other family repositories).

## 6. Turn Person Photos into Profile Avatars
- Whenever photos or portraits of people are provided, in addition to adding the full image to their profile (`DOC_SCANS` / `docScans`), also create a cleanly cropped square portrait (e.g., `images/avatar_<id>.jpg`) and set `p.avatar` on their `PEOPLE` entry whenever appropriate.
