# ME25C10 | Standards in Mechanical Engineering

A course hub for **B.E. Mechanical Engineering, II Year / IV Semester**, at JJ College of Engineering and Technology (Autonomous), academic year 2026–2027.

**Faculty:** Dr. Sreearravind M  
**Course:** ME25C10 — Standards in Mechanical Engineering  
**L–T–P–C:** 1–0–0–1  
**Course type/category:** Theory; Engineering Science — Programme Core (ES (PC))  
**Contact periods:** 1 per week  
**Website:** [ME25C10 Course Hub](https://sreearravind.github.io/ME25C10_Standards-in-Mechanical-Engineering/index.html)

> **Engineered for quality. Built on standards.**

The hub introduces students to standardization, conformity assessment and the engineering applications of BIS, ISO, ASTM and ASME. It follows the phased course-hub approach used for [ME25C08](https://github.com/sreearravind/ME25C08-Materials-Selection-Submission).

## Course structure

| Topic | Syllabus scope |
|---|---|
| 01 | Introduction to standardization |
| 02 | Conformity assessment |
| 03 | Bureau of Indian Standards (BIS) |
| 04 | International Organization for Standardization (ISO) |
| 05 | Standards for engineering drawing — SP 46:2003 |
| 06 | ASTM standards |
| 07 | ASME standards |

These are the seven syllabus topic groups, not separately designated official units.

## Course outcomes and prescribed mapping

| CO | Course outcome | PO mapping | PSO mapping |
|---|---|---|---|
| CO1 | Explain fundamental concepts of standardization, conformity assessment, BIS, ISO, engineering drawing standards, testing standards, management systems, and machinery safety standards. | — | — |
| CO2 | Explain the roles, functions, and applications of national and international standards in engineering practice. | PO1 (2) | PSO2 (2) |
| CO3 | Apply principles of standardization and conformity assessment to identify and use appropriate standards, codes, and certifications in engineering applications. | PO1 (2), PO2 (2) | PSO1 (2), PSO2 (2) |

Mapping scale: 1 = Low; 2 = Medium; 3 = High.

## Department outcomes

The [course information page](https://sreearravind.github.io/ME25C10_Standards-in-Mechanical-Engineering/course-info.html#department-outcomes) lists all 11 POs and three PSOs, summarized from the [JJCET Mechanical Engineering department website](https://jjcet.ac.in/mechanical-engineering/). Department definitions are presented separately from the prescribed course mapping; no new departmental correlation is asserted.

## Assessment

Continuous assessment: **100%** (quiz: 10%; assignments: 20%; internal examinations: 70%).

## Course hub modules

| Module | Phase 1 status |
|---|---|
| Course Information | Available — objective, syllabus, COs, mapping, department POs and PSOs, assessment, references |
| Course Materials | Structure ready — notes and handout pending |
| Learning Activities | Syllabus activities listed — detailed briefs and submissions pending |
| Question Bank | Structure ready — questions pending |
| Quizzes | Structure ready — practice and formal quizzes pending |
| Standards Directory | Available — organization introductions and official portals |

## Repository layout

```text
dist/
  index.html
  course-info.html
  materials.html
  activities.html
  question-bank.html
  quizzes.html
  resources.html
  assets/
    hub.css
  Files/
    README.md
    notes/README.md
    handouts/README.md
    question-bank/README.md
    activities/README.md
.github/workflows/
  deploy-pages.yml
```

## Development phases

1. **Foundation (current):** public course hub, academic information, standards directory and navigation.
2. **Learning resources:** approved handout, topic notes, examples and downloadable resources.
3. **Practice:** question bank, revision aids and self-study quizzes.
4. **Activities and assessment:** assignment briefs, submission and formal quiz workflows; private student access only if required.

## Local preview

Open `dist/index.html` in a browser, or run `python -m http.server 8000 --directory dist` from the repository root and visit `http://localhost:8000`. All pages are static and mobile responsive; no install, build step, external framework or backend is required.

## GitHub Pages

The included deployment workflow publishes only `dist/`. To publish, enable GitHub Pages in repository **Settings → Pages → Source: GitHub Actions**, then run **Deploy Course Hub** from Actions. The workflow is manual; run it again after updating the site files to publish the latest version.

## Content conventions

- Preserve the official ME25C10 syllabus and assessment weights; label enrichment explicitly.
- Add reviewed PDFs under `dist/Files/`, and activate links on the relevant page only once files are present.
- Cite standard designations and editions exactly; use official organization portals to verify current editions and applicability. Do not redistribute restricted standards text.
- Do not put student rosters, marks, attendance records, passwords, API keys or submission data into this public repository.
- Organization names and quoted purpose statements are used for teaching and reference. The course hub is independent and does not imply endorsement.

## Prescribed and supplementary references

The [course information page](https://sreearravind.github.io/ME25C10_Standards-in-Mechanical-Engineering/course-info.html#references) includes the five prescribed references. The [standards directory](https://sreearravind.github.io/ME25C10_Standards-in-Mechanical-Engineering/resources.html) includes the five syllabus e-resources and supplementary links to BIS, ISO, ASTM and ASME. The legacy BIS and Saunders links are retained but access was not confirmed.

## Organization references

- [BIS](https://www.bis.gov.in/the-bureau/?lang=en) — [“Quality · Safety · Reliability” (BIS outreach publication)](https://www.bis.gov.in/wp-content/uploads/2021/06/BIS_April_May_2018.pdf#page=51)
- [ISO](https://www.iso.org/home.html) — “Making lives easier, safer and better.”
- [ASTM International](https://store.astm.org/about/overview/fact-sheet.html) — “Helping our world work better.”
- [ASME](https://www.asme.org/codes-standards) — codes and standards resources.

**Phase 1:** Initial academic foundation. The course handout, student notes, question bank and quizzes will be added in subsequent updates.
