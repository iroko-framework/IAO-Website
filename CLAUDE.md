# CLAUDE.md: IAO-Website

Public site for **Ilé Aña Olofí, Inc.**, a 501(c)(3). Static HTML on GitHub Pages, served at **ileanaolofi.org** (CNAME in repo root). No build step, no framework. What is committed is what is served.

The smallest repo in the set: twelve tracked files. Last substantive commit was 2026-07-11.

---

## Layout

| File | Purpose |
|---|---|
| `index.html` | Landing |
| `about.html` | Organization |
| `governance.html` | Board and governance structure |
| `projects.html` | Programs, including IHS |
| `community.html` | Community |
| `contact.html` | Contact |
| `style.css` | Single stylesheet for the whole site |
| `assets/` | `iao-favicon.svg`, `og-iao.png` |
| `robots.txt`, `CNAME`, `README.md` | Site plumbing |

Nav and footer are duplicated across all six pages. A nav change means editing six files.

Unlike IHS-Website, this repo has a single shared `style.css`. Keep it that way rather than adding per-page styles.

---

## Get the entity relationship right

This is the layer that most often gets written incorrectly. The structure is three entities:

- **StrongWall / Odiduro Family Trust**, ownership layer, Wyoming dynasty trust, in progress
- **Ilé Aña Olofí, Inc. (IAO)**, institutional layer, the 501(c)(3), **this site**
- **Iroko Historical Society (IHS)**, operational layer, the research program and IAO's anchor project

IHS is a program *of* IAO, not a partner, affiliate, or sister organization. Per Medjat and the Iroko Framework are project-level work inside IHS, not separate organizations.

On every grant application the applicant is Ilé Aña Olofí, Inc. This site is the public face of the applicant, so anything on `governance.html` or `about.html` may be read by a funder doing diligence. Accuracy there is not cosmetic.

---

## Grantseeking context

The current blocking gap for institutional funding is a board-ready IAO budget and operating model. Realistic near-term funder band is NEH Office of Digital Humanities, CLIR, IMLS, and state or regional humanities councils. Mellon is a destination funder reached through those, not a first application.

Funders at that level check whether the board actually meets and whether financials exist. If `governance.html` overstates the board's activity, that is a diligence risk. Keep it truthful and current.

Individual giving is tracked separately from this site in the vault: `iao-give-nola-2026` (GiveNOLA) and `IHS_Donation_Copy_Drafts`. The donate payment link is **not yet live**. Do not publish a donate call to action that points nowhere.

---

## Working conventions

- Never use em dashes in any prose on this site.
- Do not use "diaspora" or "diasporic". Use Afro-Atlantic, Atlantic world, or the specific geographic framing.
- Register here is institutional and plain, closer to a nonprofit annual report than to the IHS essays. IHS-Website carries the scholarly voice; this site carries the organizational one.
- Do not describe IAO as innovative, groundbreaking, or a leader in anything. State what it does.
- Executive Director: Délé Fágbèmí Ọ̀.

---

## Related

- **IHS-Website** (irokosociety.org), the program site
- **Per-Medjat** (medjat.irokosociety.org), digital archive
- **iroko-framework** (ontology.irokosociety.org), ontology, CC0

Cross-site links are hand-maintained. There is no link checker.
