# AIPI — Site copy (single source)

> **Status: DRAFT v5, 30 November 2026. Not approved.** Gloria Sutton (PI) must approve this text before the site is shared beyond her.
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

No shared practice yet records how an image dataset is assembled, transformed, versioned and reused, with evidence a reader can check and cite.

AIPI focuses on images and visual culture: art, art history, museum collections and image archives. It concerns the inputs of generative image systems, not their outputs, and attributes individual images only where evidence allows.

### Two examples

**LAION-5B.** 5.85 billion image–text pairs extracted from Common Crawl, a public archive of web pages, and kept when their CLIP similarity passed a threshold (Schuhmann et al. 2022). CLIP is a model that matches images to text. The dataset distributes links and alt text, not images, so what each link returns can change or vanish. LAION withdrew it on 19 December 2023, after a Stanford Internet Observatory report (Thiel 2023), and released Re-LAION-5B on 30 August 2024 with 2,236 links removed. LAION estimates that about 1,228 of them were already dead (LAION e.V. 2024). The release announcement does not say which links were removed; the dossier records the release as documented and the withheld list as a gap.

**ImageNet.** Its creators flagged 1,593 of its 2,832 person categories as potentially offensive and proposed removing them, under the same name (Yang et al. 2020).

### The LAION-5B case

For art, a dossier keeps two kinds of evidence apart. A sample analysis found art-sale platforms among the sources of a 12-million-image LAION subset (Baio 2022), while artists allege in court that their works were used (Andersen v. Stability AI). Whether museum open-access collections are included is not yet documented: it is recorded as a gap. A planned museum test will search the Re-LAION-5B research release for the web domains of open-access collections; no match would be recorded as a dated, scoped null result, not as proof of absence.

### Figures

**Fig. 1 — LAION-5B as a genealogy of typed relationships.**
Caption line: Line style marks the kind of evidence. An exploratory model, not a verified dossier.
Labels: Common Crawl · public archive of web pages · CLIP filtering · Art-sale platforms · in a 12-million-image subset · Artists' works · alleged in court · Museum open-access collections · not yet documented · LAION-5B · 5.85 billion image–text pairs · links and alt text, not images · Stanford Internet Observatory report · 2023 · Withdrawn · 19 Dec 2023 · Re-LAION-5B · 30 Aug 2024 · 2,236 links removed · Museum test · planned
Legend: Documented · Contested · Not yet documented or planned

Key

1. Common Crawl to LAION-5B: image–text pairs extracted and kept when their CLIP similarity passed a threshold. Documented (Schuhmann et al. 2022).
2. Art-sale platforms to LAION-5B: found among the sources of a 12-million-image subset by a sample analysis. Documented (Baio 2022).
3. Artists' works to LAION-5B: inclusion alleged in court. Contested (Andersen v. Stability AI).
4. Museum open-access collections to LAION-5B: inclusion not yet documented.
5. Stanford Internet Observatory report to the withdrawal of LAION-5B, 19 December 2023. Documented (Thiel 2023).
6. LAION-5B to Re-LAION-5B, 30 August 2024, in two variants, with 2,236 links removed. Documented (LAION e.V. 2024).
7. Re-LAION-5B research release to a museum test. Planned.

---

## 3. Approach {#approach}

AIPI asks what a catalogue raisonné entry would look like for a training dataset, and calls it a dataset dossier.

A catalogue raisonné entry gives an object a stable number, lists its owners, sales and literature, and states plainly when its whereabouts are unknown.

Datasheets already ask about maintenance; a dossier adds a record that independent researchers build across releases, with checkable evidence for each claim. It records the dataset as a sequence of states: sources, processes, releases, withdrawals and derived subsets.

Each relationship in a dossier carries an evidence status, assigned only from cited primary sources such as dataset papers, release notes, audits and court filings.

The guiding principle is that *an expired link is a finding*. A dead URL or an undocumented version enters the record, as a gap in custody enters a catalogue raisonné, instead of being filled with a plausible guess. Undocumented is not the same as absent.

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
| Established | Annotated bibliography (maintained and updated) |
| Established | Phase 1 study of how image datasets change, fragment and disappear (Creative Catalyst seed grant) |
| Established | Research framework and collaborative work plan |
| Being tested | Draft dossier fields |
| Being tested | Visual vocabulary for evidence status |
| Being tested | LAION-5B genealogy drafted from primary sources; further cases under team review |
| Working hypothesis | A dataset is cited by its release and its dossier, not by its name alone |
| Working hypothesis | Gaps and discontinuities are findings to record, not errors to fix |
| Planned | Working LAION-5B dossier (2027) |
| Planned | Museum test against the Re-LAION-5B research release |
| Planned | Public prototype website (aiprovenanceindex.github.io) and Study Day, Mills College Art Museum (spring 2027) |

---

## 7. Team {#team}

| Name | Role | Position |
|---|---|---|
| Gloria Sutton | Principal Investigator | Associate Professor, Art + Design |
| Sylke René Meyer | Co-PI | Professor of Creative Practice Research |
| Juliana Rowen Barton | Co-Investigator | Director, Center for the Arts |
| Jennifer Gradecki | Co-Investigator | Associate Professor, Interactive Media & Game Design |
| Derek Curry | Co-Investigator | Associate Professor, Art + Design |
| Julia Flanders | Metadata Schema Co-Lead | Professor of the Practice, English; Director, Digital Scholarship Group |
| Albert-László Barabási | Collaborator | BarabásiLab, Network Science Institute |
| Jacopo Mattia Conti | Project Lead, Research and Design | PhD Student, Network Science Institute (NetSI) |
| Mathilda Wilson | Research Assistant | Research and Information Design, from February 2027 |
| William Coleman | Undergraduate Research Assistant | Dataset Genealogies and Citation Networks, Spring 2027 |
| Ziana Merchant | Undergraduate Research Assistant | Dataset Research and Documentation, Spring 2027 |

All at Northeastern University. Select a name to read the profile.

> Each name opens a profile card (bio, role in AIPI, profile link). Sources: the team page in Notion ("Team & Responsibilities", official profile pages checked 28 Oct. 2026) and the letters of intent of 24 Nov. 2026. Pay, hours, budget and eligibility notes are not published.

### Team profiles

**Gloria Sutton** — Principal Investigator
Bio: Associate Professor of Contemporary Art History in Art + Design (CAMD), with a joint appointment in Women's, Gender, and Sexuality Studies. She studies how art, technology and feminism shape contemporary visual culture. She was a founding board member of Rhizome, the inaugural editor of CAA's Art Journal Open, and a Getty Research Institute Residential Scholar (2024–25). She is the author of The Experience Machine: Stan VanDerBeek's Movie-Drome and Expanded Cinema (MIT Press, 2015). Pattern Recognition: Contemporary Art in the Age of Artificial Intelligence is forthcoming.
Role in AIPI: Leads the project's framework, its methodology for AI data provenance and its scholarly direction, with final editorial approval. Primary liaison across CAMD, external partners and computational collaborators.
Profile: camd.northeastern.edu/people/gloria-sutton/

**Sylke René Meyer** — Co-PI
Bio: Professor of Creative Practice Research, Theatre and Art + Design. A writer, director, media artist and educator working across public art, media art, performance and film. She founded the Institute for Interactive Arts, Research, and Technology at Cal State LA, edited Interactive Storytelling (Routledge, 2021) and wrote Soviet Narratology and Spatial Story Design (Routledge, 2025).
Role in AIPI: Co-leads project development, bringing expertise in media, interactivity, computation and research through creative practice. Supports teaching integration and contributes to the metadata schema and to alignment with responsible-AI practice.
Profile: camd.northeastern.edu/people/sylke-rene-meyer/

**Juliana Rowen Barton** — Co-Investigator
Bio: Director of the Center for the Arts and Curator of Gallery 360. A historian and curator working at the intersection of race, gender and design, with prior exhibition work at the Philadelphia Museum of Art, MoMA and the Barnes Foundation. She co-authored Designing Motherhood (MIT Press, 2021).
Role in AIPI: Curatorial leadership. Connects AIPI to exhibitions and public programs, leads the Fall 2026 PhD colloquium and the bridge to the Spring 2027 study day at Mills College Art Museum, and provides scholarly and ethical review of the platform.
Profile: camd.northeastern.edu/people/juliana-barton/

**Jennifer Gradecki** — Co-Investigator
Bio: Associate Professor, Art + Design. An artist-theorist who investigates secretive and specialized socio-technical systems: dataveillance, intelligence analysis, financial instruments, AI and social-media misinformation. She has published in Big Data & Society and Visual Resources.
Role in AIPI: Leads provenance research and dataset genealogy, and co-leads the case studies and the metadata schema. Advises on training-data practices and responsible-AI frameworks.
Profile: camd.northeastern.edu/people/jennifer-gradecki

**Derek Curry** — Co-Investigator
Bio: Associate Professor, Art + Design. His practice-based research combines art making with humanities methods, science and technology studies, natural language processing and machine learning, often investigating opaque systems such as algorithmic trading. He has exhibited at Ars Electronica and Science Gallery Dublin.
Role in AIPI: Co-leads the case studies and the metadata schema. Advises on the differences between language and vision models, dataset construction and model behaviour.
Profile: camd.northeastern.edu/people/derek-curry/

**Julia Flanders** — Metadata Schema Co-Lead
Bio: Professor of the Practice in English and Director of the Digital Scholarship Group. She directs the Women Writers Project and is Editor-in-Chief of Digital Humanities Quarterly. A former chair of the TEI Consortium and former President of the Association for Computers and the Humanities, she co-edited The Shape of Data in Digital Humanities (Routledge, 2019).
Role in AIPI: Leads the development of the metadata schema and protocols. Advises on archival description, metadata standards, interoperability (CIDOC-CRM, Linked Art, PROV) and long-term stewardship.
Profile: cssh.northeastern.edu/faculty/julia-flanders/

**Albert-László Barabási** — Collaborator
Bio: Robert Gray Dodge Professor of Network Science and Distinguished University Professor at Northeastern, and director of the Center for Complex Network Research (BarabásiLab). Known for scale-free networks and the Barabási–Albert model. His lab's work on art includes "Quantifying reputation and success in art" (Science, 2018).
Role in AIPI: Provides BarabásiLab training datasets and their documentation for the case studies, and advises on network modelling and relational data.
Profile: barabasilab.com

**Jacopo Mattia Conti** — Project Lead, Research and Design
Bio: Information designer and researcher at BarabásiLab, working where complex systems, the humanities and urban science meet, and a PhD student in Network Science at the Network Science Institute (NetSI). MFA in Information Design and Data Visualization (Northeastern, CAMD); studied philosophy and art history at the University of Lausanne. Former Information Design Specialist at MIT Senseable City Lab.
Role in AIPI: Leads the design of the platform as a scholarly reference infrastructure: prototyping, interface design and technical architecture. Implements the metadata schema and the dataset visualizations, and coordinates the student research team.
Email: conti.j@northeastern.edu
Profile: networkscienceinstitute.org/people/jacopo-mattia-conti

**Mathilda Wilson** — Research Assistant
Bio: Background in public history, journalism and information design.
Role in AIPI: Research and Information Design. Defines, with the team, how dossiers document sources and represent gaps, uncertainty and contested claims; traces the institutional histories behind a dataset's sources; designs, with Jacopo Mattia Conti, how evidence and versions are presented; contributes to the AIPI Reader and to the website's public texts.

**William Coleman** — Undergraduate Research Assistant
Bio: Physics and Philosophy student and Research Assistant at the Network Science Institute, with a strong interest in complex networks.
Role in AIPI: Dataset Genealogies and Citation Networks. Models how a dataset relates to its sources, versions and derived datasets as a derivation network, with every link cited and marked; structures the project's annotated bibliography as a network of citations; contributes to questions of method, such as what makes a dataset original or derived.
Profile: networkscienceinstitute.org/people/william-coleman

**Ziana Merchant** — Undergraduate Research Assistant
Bio: Background in computer science and AI. Already active on the project, she raised two of its research questions: at what point provenance becomes unrecoverable, and how far it reaches into synthetic data.
Role in AIPI: Dataset Research and Documentation. Finds and verifies the sources of the pilot dossiers, documents where context and attribution are lost along the pipeline, and researches how provenance carries through synthetic and derived datasets.

---

## 8. Talks & events {#events}

| When | What | Where | Status |
|---|---|---|---|
| Fall 2026 | PhD Colloquium | Center for the Arts | |
| Spring 2027 | Study Day | Mills College Art Museum, Oakland | Planned |
| 2027 | Talk: Visualizing the Genealogies of AI Training Datasets | Information+ 2027, Milan | Submitted |
| 2027 | Short paper: The AI Provenance Index: Art-Historical Provenance for AI Training Datasets. Jacopo Mattia Conti, Gloria Sutton, Julia Flanders | DH2027, Galway | Submitted |

> Information+ and DH2027 are submitted, not accepted. Change to "Accepted" only on notification.

---

## 9. How to cite this project {#cite}

Intro: To cite this website, please use:

> MLA 9. Proposal: author order and form to be approved by Gloria Sutton.

Sutton, Gloria, et al. *AI Provenance Index*. Northeastern University, 2026, aiprovenanceindex.github.io. Accessed [day Mon. year].

Note under the citation: Replace the access date with the date you consulted the site.

---

## 10. References {#references}

Intro: Works cited on this page.

- Andersen v. Stability AI Ltd. No. 3:23-cv-00201-WHO, United States District Court for the Northern District of California, filed 13 Jan. 2023.
- Baio, Andy. "Exploring 12 Million of the 2.3 Billion Images Used to Train Stable Diffusion's Image Generator." Waxy.org, 30 Aug. 2022, waxy.org/2022/08/exploring-12-million-of-the-images-used-to-train-stable-diffusions-image-generator/.
- Gebru, Timnit, et al. "Datasheets for Datasets." *Communications of the ACM*, vol. 64, no. 12, 2021, pp. 86–92, https://doi.org/10.1145/3458723.
- Getty Research Institute. "Getty Provenance Index." J. Paul Getty Trust, www.getty.edu/research-conservation/tools-databases/provenance/. Accessed 25 Nov. 2026.
- LAION e.V. "Releasing Re-LAION 5B: Transparent Iteration on LAION-5B with Additional Safety Fixes." LAION, 30 Aug. 2024, laion.ai/blog/relaion-5b/.
- Linked Art. *Linked Art*. Version 1.0, 19 Feb. 2025, linked.art/.
- Longpre, Shayne, et al. "A Large-Scale Audit of Dataset Licensing and Attribution in AI." *Nature Machine Intelligence*, vol. 6, no. 8, 2024, pp. 975–87, https://doi.org/10.1038/s42256-024-00878-8.
- Schuhmann, Christoph, et al. "LAION-5B: An Open Large-Scale Dataset for Training Next Generation Image-Text Models." *Advances in Neural Information Processing Systems*, vol. 35, Datasets and Benchmarks Track, 2022, pp. 25278–94.
- Srinivasan, Ramya, et al. "Artsheets for Art Datasets." *Proceedings of the Neural Information Processing Systems Track on Datasets and Benchmarks*, vol. 1, 2021.
- TEI Consortium, editors. *TEI P5: Guidelines for Electronic Text Encoding and Interchange*. Version 4.11.0, Text Encoding Initiative Consortium, 18 Feb. 2026, https://doi.org/10.5281/zenodo.3413524.
- Thiel, David. *Identifying and Eliminating CSAM in Generative ML Training Data and Models*. Stanford Internet Observatory, 2023, https://doi.org/10.25740/kh752sm9123.
- Yang, Kaiyu, et al. "Towards Fairer Datasets: Filtering and Balancing the Distribution of the People Subtree in the ImageNet Hierarchy." *Proceedings of the 2020 Conference on Fairness, Accountability, and Transparency*, ACM, 2020, pp. 547–58, https://doi.org/10.1145/3351095.3375709.

> Entries copied from the paper's Works Cited. Only works mentioned on this page are listed.

---

## 11. Footer {#footer}

A humanities-led research initiative at Northeastern University, partially funded through a College of Arts, Media and Design (CAMD) Creative Catalyst Grant. Developed by the CAMD Center for the Arts in collaboration with BarabásiLab (Network Science Institute).

Contact

> "Contact" opens Jacopo Mattia Conti's profile card (bio, email, role); in the side menu it reads "Contact Jacopo Mattia Conti".

> Footer set small. Links: Northeastern University, CAMD, BarabásiLab, Network Science Institute. Logos: Northeastern University, CAMD and BarabásiLab, official files taken from northeastern.edu, camd.northeastern.edu and barabasilab.com on 30 Nov. 2026 (logos/); CAMD and BarabásiLab reversed to white for the dark footer.
> "Last updated" is shown only as a small line at the bottom of the footer.

Last updated: 30 Nov. 2026

---

## Interface strings

> Short functional labels.

- Skip to content
- Copy citation / Copied / Citation copied to clipboard.
- Back to top
- Column heads — Team: Name · Role · Position. Talks & events: When · What · Where.
- Status prefix: Status:
- Contents (side menu heading)
- Key (figure key)
- Contact · Profile · Close · Email
- Bio · Role in AIPI
- Scroll sideways to see the whole figure. (narrow screens only)

## 404 page

Not found

This address does not exist, or no longer does. An expired link is a finding.

Go to the AI Provenance Index home page

---

## Changes in v5 (30 Nov. 2026, final DH2027 short paper)

> Not published.

1. Team: Jacopo Mattia Conti, "Project Lead, Research and Design"; Julia Flanders, "Metadata Schema Co-Lead", "Professor of the Practice, English; Director, Digital Scholarship Group".
2. Talks & events: DH2027 short paper retitled "The AI Provenance Index: Art-Historical Provenance for AI Training Datasets", with authors Jacopo Mattia Conti, Gloria Sutton, Julia Flanders.
3. Problem: new sentence on the missing shared practice; ImageNet link-decay figure (49.7%) and Fig. 1 removed, because they cannot be verified from the open record; the LAION-5B figure is now Fig. 1; new sentence on the links withheld from the Re-LAION-5B announcement; museum test described as a search for collection web domains, with a null result recorded as dated and scoped.
4. Approach: the datasheet sentence now follows the final paper.
5. Where the research stands: bibliography and website lines as in the final paper's Table 2.
6. References: Andersen (filing date), Baio (full URL) and TEI (version 4.11.0) updated; Lakic et al. 2023 removed, no longer cited.

## Changes in v4 (30 Nov. 2026)

> Not published.

1. "Last updated" smaller, only at the bottom of the footer; removed from the side menu.
2. "Contact" opens Jacopo Mattia Conti's profile card (bio, email, role).
3. Footer statement smaller, with links; logo slots ready for official files.
4. Team: three incoming research assistants (from the letters of intent); every member has a profile card.
5. Fig. 2: numbered key always visible, replacing "Read the figure as text".
6. "An expired link is a finding" integrated into the Approach text, as in the paper.
7. Talks & events: Information+ 2027 (Milan) talk and DH2027 (Galway) short paper, both submitted.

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
