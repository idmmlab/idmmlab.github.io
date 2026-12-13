# LAB_CONTENT.md

Master content document for the **IDMM Lab** (Intelligent Design for Materials & Manufacturing Lab) website. This file is the single source of truth for lab identity, messaging, menu structure, research thrusts, and the English copy that appears on each page. All pages under `_pages/` should pull their wording from here. Update this file first, then propagate to the site.

---

Use English for page text, titles, navigation, member names, image descriptions, and news. Keep the Korean lab name, affiliation, PI name, and research terms in the search metadata in `_config.yml`.

## 1. Lab Identity

- **Full name (EN):** Intelligent Design for Materials & Manufacturing Lab
- **Korean name for search:** 지능형 소재 및 제조 설계 연구실
- **Short name / acronym:** IDMM Lab
- **Affiliation:** School of Mechanical Engineering, Soongsil University
- **Principal Investigator:** Kang-Hyun Lee, Assistant Professor
- **Tagline (EN):** AI-driven design and digital engineering for materials, parts, and advanced manufacturing systems.

## 2. Mission

**EN.** We develop computational methods that connect _generative AI_, _multiphysics modeling_, and _digital engineering_ to design materials, parts, and manufacturing processes that are difficult — or impossible — to design by hand. Our goal is to shorten the loop between scientific understanding and engineered hardware, especially for advanced manufacturing systems where geometry, process, and material behavior are tightly coupled.

## 3. Vision

We aim to make **design itself** a computational object — something that can be parameterized, sampled, simulated, and optimized like any other engineering quantity. By building this foundation for advanced manufacturing, we aspire to contribute tools and methods that the next generation of mechanical, aerospace, and materials engineers will use as everyday infrastructure.

## 4. About the Lab

The Intelligent Design for Materials & Manufacturing (IDMM) Lab at Soongsil University focuses on **AI-driven design and digital engineering** for materials, parts, and advanced manufacturing systems. We combine three complementary capabilities — generative modeling, physics-based simulation, and digital-twin/automation infrastructure — to accelerate how engineers design, simulate, and manufacture complex hardware.

Our work spans the full design loop: representing geometry and material in machine-learnable form, predicting performance via multiphysics simulation, and closing the loop with generative models that propose new designs satisfying multiple constraints. Application domains include metal additive manufacturing (AM), structural lattices and metamaterials, lightweight aerospace components, and digital twins of manufacturing processes.

We work closely with researchers in mechanical engineering, aerospace engineering, materials science, and applied machine learning, and we welcome students who enjoy living at the boundary between physics, computation, and hardware.

## 5. Research Thrusts (3 cards — English, used on Home & Research)

### Thrust 1 — Generative AI for Design

Generative models that propose feasible, manufacturable, performance-driven designs for parts and material microstructures. We focus on representations (implicit / mesh / graph), conditional generation under physical constraints, and inverse design where the target is a performance specification rather than a shape.

### Thrust 2 — Multiphysics & Multiscale Modeling

Physics-based simulation that bridges scales — from microstructure evolution and process physics, up to component-level mechanical and thermal performance. Our emphasis is on simulations that are _fast enough to learn from_ and _accurate enough to trust_, so they can be coupled with data-driven design.

### Thrust 3 — Digital Engineering for Advanced Manufacturing

Digital twins, design automation, and end-to-end pipelines that connect CAD/representation, simulation, and manufacturing data. The goal is to turn ad-hoc engineering workflows into reusable, queryable, and improvable digital infrastructure — particularly for metal AM and other advanced manufacturing processes.

## 6. Research Page Structure

Use this structure for `_pages/research.md`. Section 8 below provides the bottom Featured Topics block.

### Intro

We pursue three tightly coupled research thrusts. Each one is useful on its own, but the lab's distinctive contribution lies at their intersection: design methods that are simultaneously _generative_, _physically grounded_, and _manufacturable_.

### Thrust 1 — Generative AI for Design

**Overview.** We build generative models — diffusion, autoregressive, and graph-based — that learn from physics simulations and existing designs to propose new geometries, lattice topologies, and material distributions. Unlike pure shape generation, our outputs are conditioned on engineering targets (stiffness, weight, manufacturability) and on process constraints.

**Key topics.**

- Conditional generative models for parts and lattices
- Inverse design under multi-objective performance targets
- Manufacturability-aware generation (build orientation, overhangs, support, residual stress)
- Learned design representations (implicit fields, graphs, voxels)

**Representative projects.** _(Coming soon — placeholder for ongoing work.)_

### Thrust 2 — Multiphysics & Multiscale Modeling

**Overview.** We develop and use multiphysics simulations — thermal, mechanical, microstructural — for materials and manufacturing processes, with an emphasis on metal additive manufacturing. We are especially interested in surrogate-model-friendly simulations: ones structured so that machine learning can absorb their behavior and reuse it during design.

**Key topics.**

- Process–structure–property modeling for metal AM
- Multiscale simulation linking microstructure to component performance
- Surrogate and reduced-order models for design-time use
- Uncertainty quantification across scales

**Representative projects.** _(Coming soon — placeholder for ongoing work.)_

### Thrust 3 — Digital Engineering for Advanced Manufacturing

**Overview.** We build digital infrastructure — digital twins, automation pipelines, and data layers — that lets generative models and simulations talk to real manufacturing processes. The aim is reusable engineering software, not one-off scripts: shared representations of geometry, process, and material that survive across projects.

**Key topics.**

- Digital twins of additive and hybrid manufacturing processes
- Design automation pipelines (CAD ↔ simulation ↔ ML)
- Process-aware data infrastructure for AM
- Closed-loop design–simulate–manufacture workflows

**Representative projects.** _(Coming soon — placeholder for ongoing work.)_

## 7. Keywords / Tags

Used for hero badges, meta tags, and categorization.

- Generative AI
- Multiphysics Modeling
- Digital Twins
- Design Automation
- Advanced Manufacturing

Secondary: metal additive manufacturing, inverse design, surrogate modeling, lattices and metamaterials, design representation, scientific machine learning.

## 8. Featured Research Topics (bottom block on Research page)

A short list of concrete topics the lab is actively interested in. These are intentionally narrower than the thrusts and meant to give prospective students a tangible sense of what they could work on.

- **Generative design of lightweight aerospace components** — diffusion / flow-based models conditioned on stiffness, weight, and AM process constraints.
- **Process–structure–property surrogates for metal AM** — fast, differentiable surrogates trained from multiphysics simulations, usable inside design loops.
- **Inverse design of mechanical metamaterials** — learning lattice/microstructure families with target macroscopic responses.
- **Digital twins for additive manufacturing** — process-aware representations linking sensor data, simulation, and as-built geometry.
- **Manufacturability-aware generative models** — generative pipelines that produce designs with built-orientation, support, and residual-stress considerations baked in.
- **Scientific ML for multiphysics** — operator learning and physics-informed approaches for thermal/mechanical fields in manufacturing.

## 9. Menu Structure

### Current version (6 items)

`HOME · TEAM · RESEARCH · PUBLICATIONS · NEWS · JOIN US`

| order | Label        | Page file                | permalink        |
| ----- | ------------ | ------------------------ | ---------------- |
| 1     | Home         | `_pages/about.md`        | `/`              |
| 2     | Team         | `_pages/people.md`       | `/team/`         |
| 3     | Research     | `_pages/research.md`     | `/research/`     |
| 4     | Publications | `_pages/publications.md` | `/publications/` |
| 5     | News         | `_pages/news.md`         | `/news/`         |
| 6     | Join Us      | `_pages/joinus.md`       | `/join/`         |

The lab's mailing address and contact email live at the **bottom of the Join Us page**, so prospective students see application instructions and where to send materials in one place. There is no separate `Contact` tab.

Pages hidden from the navbar (`nav: false`): `blog.md`, `cv.md`, `teaching.md`, `dropdown.md`, `projects.md`, `repositories.md`, `books.md`. The al-folio template files `profiles.md` and `about_einstein.md` are deleted (replaced by this fork's `people.md` / Team page).

### Expanded version (later, when needed)

`HOME · TEAM · RESEARCH · PUBLICATIONS · NEWS · TEACHING · GALLERY · JOIN US`

Add `TEACHING` once the PI is teaching regular courses. Add `GALLERY` once there is enough visual content (lab photos, simulation snapshots, hardware). If the contact/recruiting messaging grows long enough that Join Us no longer fits one page, split off a dedicated `CONTACT` tab.

## 10. Join Us

**EN.** We are actively recruiting motivated graduate students (M.S. and Ph.D.) and undergraduate researchers interested in AI-driven design, multiphysics simulation, and advanced manufacturing. You do **not** need to have done all three; we expect students to grow into the intersection. A strong background in _one_ of (a) machine learning / scientific computing, (b) mechanics or materials, or (c) manufacturing / CAD / simulation is a good starting point.

**What we look for.** Curiosity about the physics behind manufacturing, willingness to write real code, and the patience to debug simulations and models that do not work the first time. Prior research experience is helpful but not required.

**What to send.**

1. A short CV (one or two pages is fine).
2. A short paragraph (a few sentences is enough) describing what you would like to work on and why.
3. _(Optional)_ Links or PDFs of any prior project, paper, or code you would like us to look at.

Send the above to the lab email listed at the bottom of the Join Us page.

Inquiries in both English and Korean are welcome.

## 11. PI Bio (used on People page)

**Kang-Hyun Lee**, Ph.D.
Assistant Professor, School of Mechanical Engineering, Soongsil University

Prior to joining Soongsil University, Dr. Lee was a Postdoctoral Associate in the Department of Mechanical Engineering at MIT, where he worked on a DARPA project applying generative AI to the design and manufacturing of reusable rocket components. He received his Ph.D. and M.S. in Aerospace Engineering from Seoul National University, with a dissertation on multiphysics and multiscale simulation of metal additive manufacturing. His current research interests are generative design, multiphysics simulation, and digital engineering for advanced manufacturing.

## 12. Home page copy

> **Intelligent Design for Materials & Manufacturing Lab**
> _AI-driven design and digital engineering for materials, parts, and advanced manufacturing systems._
>
> The IDMM Lab at Soongsil University builds computational methods that connect generative AI, multiphysics modeling, and digital engineering. We design materials, parts, and manufacturing processes that are difficult to design by hand — and we build the digital infrastructure that makes those methods reusable across problems.
>
> Our work cuts across three thrusts — _Generative AI for Design_, _Multiphysics & Multiscale Modeling_, and _Digital Engineering for Advanced Manufacturing_ — with an application focus on metal additive manufacturing, lightweight structural components, and mechanical metamaterials.
>
> We are a new lab and we are recruiting. If you are a student interested in working at the intersection of AI, physics, and manufacturing, please see the **Join Us** page.

---

_Last updated: 2026-12-14._
