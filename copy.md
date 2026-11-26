# AIPI — Site copy (single source)

> **Status: DRAFT v3, 26 November 2026. Not approved.** Gloria Sutton (PI) must approve this text before the site is shared beyond her.
> v2 aligns the text with the DH2027 short paper (Conti and Sutton, "The AI Provenance Index: Art-Historical Provenance, Attribution and Citation for AI Training Datasets"). Facts added in v2 come only from that paper. Version A is now the only version and is the home page.
> Notes for editors are in blockquotes like this one and are **not** published. Everything else is site text.
> Anchors (section IDs) are shown as `{#id}`.

---

## Meta

- **Page title:** AI Provenance Index — Defining Provenance Frameworks for AI Training Data
- **Short title (tabs, nav):** AI Provenance Index
- **Description (search, link previews):** A humanities-led research initiative at Northeastern University that adapts art-historical provenance, attribution and citation to AI training datasets.
- **URL:** https://aiprovenanceindex.github.io/
- **Navigation labels:** Problem · Approach · Goals · Building · Status · Team · Talks & events · Cite · References

---

## 1. Header {#top}

Eyebrow: A research initiative at Northeastern University

# AI Provenance Index

## Defining Provenance Frameworks for AI Training Data

The AI Provenance Index (AIPI) is a humanities-led research initiative that adapts the art-historical practices of provenance, attribution and citation to AI training datasets. It treats each dataset as a cultural object with a history of transformations, changing versions and gaps.

---

## 2. The problem {#problem}

AI image systems are trained on photographs, artworks and museum records whose histories are hard to trace.

Images are scraped, filtered and recombined, detached from the people and institutions that made and keep them. Dataset names persist while their contents change. A citation of "ImageNet" rarely says which version was used.

There is no shared standard for documenting how a dataset is assembled, transformed, versioned and reused.

AIPI focuses on images and visual culture: art, art history, museum collections and image archives. It concerns the inputs of generative image systems, not their outputs, and attributes individual images only where evidence allows.

### Two examples

**LAION-5B.** 5.85 billion image–text pairs extracted from Common Crawl, a public archive of web pages, and kept when their CLIP similarity passed a threshold (Schuhmann et al. 2022). CLIP is a model that matches images to text. The dataset distributes links and alt text, not images, so what each link returns can change or vanish. LAION withdrew it on 19 December 2023, after a Stanford Internet Observatory report (Thiel 2023), and released Re-LAION-5B on 30 August 2024 with 2,236 links removed. LAION estimates that about 1,228 of them were already dead (LAION e.V. 2024).

**ImageNet.** About half (49.7%) of the image links in ImageNet are no longer available (Lakic et al. 2023). Its creators flagged 1,593 of its 2,832 person categories as potentially offensive and proposed removing them, under the same name (Yang et al. 2020).

### Figures

**Fig. 1 — ImageNet image links.**
Labels: No longer available, 49.7% · Still available, 50.3%
Source line: Lakic et al. 2023

### The LAION-5B case

For art, a dossier keeps two kinds of evidence apart. A sample analysis found art-sale platforms among the sources of a 12-million-image LAION subset (Baio 2022), while artists allege in court that their works were used (Andersen v. Stability AI). Whether museum open-access collections are included is not yet documented: it is recorded as a gap and as a test against the Re-LAION-5B research release.

**Fig. 2 — LAION-5B as a genealogy of typed relationships.**
Caption line: Line style marks the kind of evidence. An exploratory model, not a verified dossier.
Labels: Common Crawl · public archive of web pages · CLIP filtering · Art-sale platforms · in a 12-million-image subset · Artists' works · alleged in court · Museum open-access collections · not yet documented · LAION-5B · 5.85 billion image–text pairs · links and alt text, not images · Stanford Internet Observatory report · 2023 · Withdrawn · 19 Dec 2023 · Re-LAION-5B · 30 Aug 2024 · 2,236 links removed · Museum test · planned
Legend: Documented · Contested · Not yet documented or planned

Read the figure as text

1. Common Crawl to LAION-5B: image–text pairs extracted and kept when their CLIP similarity passed a threshold. Documented (Schuhmann et al. 2022).
2. Art-sale platforms to LAION-5B: found among the sources of a 12-million-image subset by a sample analysis. Documented (Baio 2022).
3. Artists' works to LAION-5B: inclusion alleged in court. Contested (Andersen v. Stability AI).
4. Museum open-access collections to LAION-5B: inclusion not yet documented.
5. Stanford Internet Observatory report to the withdrawal of LAION-5B, 19 December 2023. Documented (Thiel 2023).
6. LAION-5B to Re-LAION-5B, 30 August 2024, in two variants, with 2,236 links removed. Documented (LAION e.V. 2024).
7. Re-LAION-5B research release to a museum test. Planned.

> Guiding principle, set small and quiet after the figure:

Guiding principle

An expired link is a finding.

Undocumented is not the same as absent.

---

## 3. Approach {#approach}

AIPI asks what a catalogue raisonné entry would look like for a training dataset, and calls it a dataset dossier.

A catalogue raisonné entry gives an object a stable number, lists its owners, sales and literature, and states plainly when its whereabouts are unknown.

Unlike a datasheet, written by a dataset's creators at release, a dossier is compiled by independent researchers over the dataset's life. It records the dataset as a sequence of states: sources, processes, releases, withdrawals and derived subsets.

Each relationship in a dossier carries an evidence status, assigned only from cited primary sources such as dataset papers, release notes, audits and court filings.

### Evidence status

- Documented — with a cited source
- Inferred — from other evidence
- Contested — for example in litigation
- Not yet documented — a gap, recorded as a finding

Caption: Draft visual vocabulary, being tested.

AIPI builds on the Getty Provenance Index, Linked Art, the TEI header, Datasheets for Datasets, Artsheets and the MIT Data Provenance Initiative. None yet combines change over time, graded evidence and art-historical context for image datasets.

**AIPI is not an archive.** It does not collect, host or preserve data. It is a reference system for documenting datasets and citing them.

---

## 4. Goals {#goals}

1. Define the problem of AI training data for the humanities.
2. Establish standards for dataset provenance, citation and documentation.
3. Reframe how museums and cultural institutions understand AI and their collections.
4. Promote more diverse and accountable training data ecosystems, attentive to historically underrepresented materials and communities.

---

## 5. What we are building {#building}

Intro: AIPI is being built in three layers. None of them is finished.

1. **Public-facing website** — Status: *Planned, spring 2027*
   Framing the problem. This page is its first, placeholder form.

2. **The AI Provenance Index Reader** — Status: *Proposed*
   An anthology and publication environment for writing on AI data provenance: commissioned essays, existing scholarship, interviews and case studies.

3. **Dataset dossiers** — Status: *Being tested*
   Prototype entries that document, for a single dataset:
   - where it originates;
   - what it incorporates;
   - how it was assembled and transformed;
   - how it has changed over time;
   - how it circulates;
   - what legal, ethical or institutional issues it raises.

> Statuses follow the paper (Table 2): website = Planned, spring 2027; dossier fields = Being tested. Reader = "Proposed" (confirmed, 26 Nov. 2026).

---

## 6. Where the research stands {#status}

Intro: Status of the work as of November 2026, from established to planned.

| Status | Item |
|---|---|
| Established | Annotated bibliography, maintained and updated |
| Established | Phase 1 study of how image datasets change, fragment and disappear (Creative Catalyst seed grant) |
| Established | Research framework and collaborative work plan |
| Being tested | Draft dossier fields |
| Being tested | Visual vocabulary for evidence status |
| Being tested | LAION-5B genealogy drafted from primary sources; further cases under team review |
| Working hypothesis | A dataset is cited by its release and its dossier, not by its name alone |
| Working hypothesis | Gaps and discontinuities are findings to record, not errors to fix |
| Planned | Working LAION-5B dossier (2027) |
| Planned | Museum test against the Re-LAION-5B research release |
| Planned | Public prototype website and Study Day, Mills College Art Museum (spring 2027) |

---

## 7. Team {#team}

| Name | Role | Position |
|---|---|---|
| Gloria Sutton | Principal Investigator | Associate Professor, Art + Design |
| Sylke René Meyer | Co-PI | Professor of Creative Practice Research |
| Juliana Rowen Barton | Co-Investigator | Director, Center for the Arts |
| Jennifer Gradecki | Co-Investigator | Associate Professor, Interactive Media & Game Design |
| Derek Curry | Co-Investigator | Associate Professor, Art + Design |
| Julia Flanders | Consultant | Professor of the Practice, English |
| Albert-László Barabási | Collaborator | BarabásiLab, Network Science Institute |
| Jacopo Mattia Conti | Lead Information Architect | PhD Student, Network Science Institute (NetSI) |

All at Northeastern University. Student research assistants: joining Spring 2027.

---

## 8. Talks & events {#events}

| When | What | Where |
|---|---|---|
| Fall 2026 | PhD Colloquium | Center for the Arts |
| Spring 2027 | Study Day | Mills College Art Museum, Oakland |
| 2027 | Conference presentations | Forthcoming |

> The DH2027 short paper is a submission, not an accepted paper: do not list it until it is accepted.

---

## 9. How to cite this project {#cite}

Intro: To cite this website, please use:

> MLA 9. Proposal: author order and form to be approved by Gloria Sutton.

Sutton, Gloria, et al. *AI Provenance Index*. Northeastern University, 2026, aiprovenanceindex.github.io. Accessed [day Mon. year].

Note under the citation: Replace the access date with the date you consulted the site.

---

## 10. References {#references}

Intro: Works cited on this page.

- Andersen v. Stability AI Ltd. No. 3:23-cv-00201-WHO, United States District Court for the Northern District of California, filed Jan. 2023.
- Baio, Andy. "Exploring 12 Million of the 2.3 Billion Images Used to Train Stable Diffusion's Image Generator." Waxy.org, 30 Aug. 2022, waxy.org.
- Gebru, Timnit, et al. "Datasheets for Datasets." *Communications of the ACM*, vol. 64, no. 12, 2021, pp. 86–92, https://doi.org/10.1145/3458723.
- Getty Research Institute. "Getty Provenance Index." J. Paul Getty Trust, www.getty.edu/research-conservation/tools-databases/provenance/. Accessed 25 Nov. 2026.
- LAION e.V. "Releasing Re-LAION 5B: Transparent Iteration on LAION-5B with Additional Safety Fixes." LAION, 30 Aug. 2024, laion.ai/blog/relaion-5b/.
- Lakic, Viktor, et al. "Link-Rot in Web-Sourced Multimedia Datasets." *MultiMedia Modeling: MMM 2023*, Springer, 2023, pp. 476–88, https://doi.org/10.1007/978-3-031-27077-2_37.
- Linked Art. *Linked Art*. Version 1.0, 19 Feb. 2025, linked.art/.
- Longpre, Shayne, et al. "A Large-Scale Audit of Dataset Licensing and Attribution in AI." *Nature Machine Intelligence*, vol. 6, no. 8, 2024, pp. 975–87, https://doi.org/10.1038/s42256-024-00878-8.
- Schuhmann, Christoph, et al. "LAION-5B: An Open Large-Scale Dataset for Training Next Generation Image-Text Models." *Advances in Neural Information Processing Systems*, vol. 35, Datasets and Benchmarks Track, 2022, pp. 25278–94.
- Srinivasan, Ramya, et al. "Artsheets for Art Datasets." *Proceedings of the Neural Information Processing Systems Track on Datasets and Benchmarks*, vol. 1, 2021.
- TEI Consortium, editors. *TEI P5: Guidelines for Electronic Text Encoding and Interchange*. Text Encoding Initiative Consortium, https://doi.org/10.5281/zenodo.3413524. Accessed 25 Nov. 2026.
- Thiel, David. *Identifying and Eliminating CSAM in Generative ML Training Data and Models*. Stanford Internet Observatory, 2023, https://doi.org/10.25740/kh752sm9123.
- Yang, Kaiyu, et al. "Towards Fairer Datasets: Filtering and Balancing the Distribution of the People Subtree in the ImageNet Hierarchy." *Proceedings of the 2020 Conference on Fairness, Accountability, and Transparency*, ACM, 2020, pp. 547–58, https://doi.org/10.1145/3351095.3375709.

> Entries copied from the paper's Works Cited. Only works mentioned on this page are listed.

---

## 11. Footer {#footer}

A humanities-led research initiative at Northeastern University, partially funded through a College of Arts, Media and Design (CAMD) Creative Catalyst Grant. Developed by the CAMD Center for the Arts in collaboration with BarabásiLab (Network Science Institute).

Contact: conti.j@northeastern.edu

> Contact address confirmed by Jacopo Mattia Conti, 26 Nov. 2026. Replace with a project address if one is created.

Last updated: 26 November 2026

---

## Interface strings

> Short functional labels.

- Skip to content
- Copy citation / Copied / Citation copied to clipboard.
- Back to top
- Column heads — Team: Name · Role · Position. Talks & events: When · What · Where.
- Status prefix: Status:
- Contents (side menu heading)
- Scroll sideways to see the whole figure. (narrow screens only)

## 404 page

Not found

This address does not exist, or no longer does. An expired link is a finding.

Go to the AI Provenance Index home page

---

## Changes in v3 (26 Nov. 2026)

> Not published.

1. Side menu (from version B) applied to the home page.
2. New Fig. 2: LAION-5B as a genealogy of typed relationships, with a text version; new paragraph on the art evidence (Baio; Andersen v. Stability AI) and two new references, all from the paper.
3. "An expired link is a finding" set small and quiet, as the guiding principle; the hero figure is replaced by Fig. 2.
4. Jacopo Mattia Conti: position "PhD Student, Network Science Institute (NetSI)".
5. Added: 404 page, iOS icon, structured data for search engines, print styles. copy.md is no longer published on the site (still in the GitHub repository).

## Changes in v2 (from the DH2027 short paper)

> Not published. For Gloria's review.

1. **Header sentence** now uses the paper's wording (provenance, attribution and citation; datasets as cultural objects with transformations, versions and gaps).
2. **Problem:** added the paper's points on name persistence and versions (ImageNet, Yang et al.) and on scope (inputs, not outputs).
3. **LAION-5B:** added size, CLIP threshold, links not images, the Stanford Internet Observatory report and the 2,236 / 1,228 links (Schuhmann et al.; Thiel; LAION e.V.).
4. **Approach:** rewritten around the dataset dossier and the four evidence statuses; precedents now as in the paper's Table 1 (adds TEI header and Artsheets; "MIT Data Provenance Initiative").
5. **Goal 4:** extended with the paper's wording on underrepresented materials and communities.
6. **Statuses** now use the paper's vocabulary; new section "Where the research stands" reproduces Table 2.
7. **Footer:** "partially funded through a ... Creative Catalyst Grant", as in the paper.
8. **References:** new section with the full entries, including Lakic et al. 2023.
9. **Removed:** versions B and C and the chooser page; their text layer for C is no longer in this file (see git history).

## Open TODOs and points for approval

> Not published. Keep this list current.

Confirmed by Jacopo Mattia Conti on 26 Nov. 2026: Reader status "Proposed"; role "Lead Information Architect"; "AIPI is not an archive" kept; subtitle kept; contact conti.j@northeastern.edu.

Still for Gloria Sutton to review:
1. **Text v2** as a whole, including the glosses for non-specialist readers ("Common Crawl, a public archive of web pages"; "CLIP is a model that matches images to text").
2. **Citation** — author order and form (MLA 9 proposal above).
3. **Positions** of team members (from the brief; the paper gives roles only). Sylke René Meyer's full title in the proposal PDF adds "Theatre and Art + Design".
4. **noindex** — remove only after approval.
5. **Last updated** — set to the date of each publish.
