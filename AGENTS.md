# Repository Instructions for Automated Agents

These instructions apply to every automated agent that adds, edits, moves, or removes entries in **Awesome Spatial Video & World Generation**. Read `README.md` and `CONTRIBUTING.md` before making changes.

## Objective

Maintain a concise, verifiable collection of research across **three technical routes**:
1. **Spatial Video Generation** *(Video-Centric Route)*
2. **Generative 3D / 4D Reconstruction** *(Reconstruction-Centric Route)*
3. **Agentic World Generation** *(Agent & Code-Driven Route)*

Accuracy and scope discipline take priority over list size. Do not add a work merely because it mentions a world model, video generation, 3D, or an agent.

## Scope Test

An included core paper or system must satisfy at least one of the three route definitions:

- **Route 1 (Spatial Video Generation):** Video/world diffusion or autoregressive generation is materially coupled with 3D/4D geometry, camera control, or persistent spatial memory to synthesize spatially consistent videos, novel-view trajectories, 360° videos, or 4D rerenderings.
- **Route 2 (Generative 3D / 4D Reconstruction):** Image/video generative priors or post-reconstruction refiners are materially coupled with 3D/4D reconstruction to output reusable explicit scenes (3DGS, NeRF, meshes, PBR worlds, 4DGS) or repaired 3D renderings.
- **Route 3 (Agentic World Generation):** LLM/VLM planners, coding agents, tool loops, or executable scene programs materially drive 3D scene synthesis/editing, code-to-video rendering, or agentic long-horizon spatial video generation.

Exclude pure text-to-image/video generation without spatial/geometric/world coupling, conventional dense-view reconstruction without a generative component, pure robotics low-level manipulation/control policies without visual world generation, standalone depth/pose estimation, and generic image restoration detached from 3D scenes.

Supporting sections:
- **Foundation Models:** Important enabling world/video or 3D/4D geometry backbones.
- **Benchmarks & Datasets:** Public benchmarks and large-scale scene/world datasets evaluating spatial consistency, memory, 3D/4D generation, or agentic 3D reconstruction.
- **Surveys & Related Collections:** Dedicated survey papers.

## Primary Categories & Sub-Directions

List each core paper **once** under its single primary technical route and mechanism sub-direction:

1. **🎥 1. Spatial Video Generation**
   - `Spatial Memory & Persistent World Models`
   - `Geometry & Camera-Controlled Video Generation`
   - `Sparse-View, 360° & 4D Video Rerendering`
2. **🏗️ 2. Generative 3D / 4D Reconstruction**
   - `Multi-View & Video-Prior 3D / 4D Reconstruction`
   - `Native & Feed-Forward World Reconstruction`
   - `Generative Refinement of 3D Renderings`
3. **🤖 3. Agentic World Generation**
   - `Agentic Video & Tool-Augmented World Models`
   - `Agentic 3D Scene Synthesis & Editing`
   - `Code-to-Video & Programmatic World Models`

Use this placement test in order:
1. Is an LLM/VLM planner, coding agent, tool loop, or executable code world the central driver of scene/video creation or editing? Place under **3. Agentic World Generation**.
2. Is the headline deliverable a reusable explicit 3D/4D scene (3DGS, mesh, NeRF, 4DGS) or a refiner repairing 3D renderings? Place under **2. Generative 3D / 4D Reconstruction**.
3. Is the headline deliverable a camera-controlled, memory-consistent, 360°, or rerendered spatial video? Place under **1. Spatial Video Generation**.
4. Is it a general-purpose enabling backbone, benchmark/dataset, or survey? Place under **Foundation Models**, **Benchmarks & Datasets**, or **Surveys & Related Collections**.
5. Otherwise, exclude it.

## Required Source Verification

Verify every factual field from primary sources (official proceedings, arXiv abstract page and v1 date, official project page, or author GitHub repository). Never fabricate titles, acronyms, venues, dates, or URLs. Only add a Venue badge when acceptance is explicitly verified on a primary source.

## Pre-Commit Venue Audit

Before every commit or pull request to this repository, check untagged papers (both newly added papers and existing entries without a Venue badge) for newly published conference or journal acceptances:
1. Run `python3 ~/AgentHub/scripts/check_paper_venues.py README.md` to scan official arXiv metadata (`comment` and `journal_ref`), OpenAlex and Crossref proceedings DOIs, and official project page banners.
2. Manually inspect the primary-source evidence for each candidate (ignoring citations to other papers on project pages) and add the verified Venue badge (`#6d28d9`, `flat-square`) linked to the official proceedings, DOI, OpenReview, arXiv, or project page URL.

## Ordering & Format Rules

- Within every subsection table, order rows **newest-first by arXiv v1 submission date** (or first official public release date if no arXiv). Never use a later revision date to move a paper upward.
- Use one compact 3-column Markdown table row per paper (`| Date | Paper | Links |`) with compact `flat-square` badges in order `arXiv`, `Web`, `Code` (omit unavailable badges), deduplicating the method prefix in the `Paper` column:

```markdown
| `2026-12` [![ICLR 2027](https://img.shields.io/badge/ICLR%202027-6d28d9?style=flat-square)](official venue URL) | **Method:** Exact Remaining Paper Title | [![arXiv](https://img.shields.io/badge/2612.NNNNN-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.NNNNN) [![Web](https://img.shields.io/badge/Web-2563eb?style=flat-square)](official project URL) [![Code](https://img.shields.io/badge/Code-16a34a?style=flat-square&logo=github&logoColor=white)](official code URL) |
```

- **Scalable Folding Rule:** Keep the top 6 newest papers visible in every subsection table. When a subsection has more than 8 papers, fold the older rows inside a native `<details><summary>Show N earlier papers (YYYY to YYYY)</summary>...</details>` block (do not rely on inline CSS scrollboxes, as GitHub strips inline `style` attributes) and keep the total count in the subsection heading `(N)`.

- Do not add ⭐️ without explicit maintainer direction.
- **Punctuation & Style Rule:** Avoid decorative or special punctuation in repository Markdown prose, including middle-dot separators, semicolons, em/en dashes, curly quotes, and Unicode arrows. Use standard ASCII punctuation (commas, colons, periods, parentheses, and `|` for navigation bars) instead.
- Run `git diff --check`, verify no duplicate arXiv IDs across the 3 core routes, and verify balanced Markdown brackets before committing.
