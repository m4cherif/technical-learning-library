# Content & Documentation Policy

[Library home](README.md) · [Catalog](CATALOG.md) · [Contributing](CONTRIBUTING.md)

This policy defines what belongs in the Technical Learning Library, how resources are sourced and labelled, and how documentation is written. Every addition must comply with it.

## Contents

- [1. Purpose](#1-purpose)
- [2. Scope](#2-scope)
- [3. Exclusions](#3-exclusions)
- [4. Sources and attribution](#4-sources-and-attribution)
- [5. Copyright and redistribution](#5-copyright-and-redistribution)
- [6. Accuracy](#6-accuracy)
- [Difficulty levels](#difficulty-levels)
- [7. Documentation standards](#7-documentation-standards)
- [8. Naming conventions](#8-naming-conventions)
- [9. Trademarks](#9-trademarks)
- [10. Review and maintenance](#10-review-and-maintenance)

## 1. Purpose

The Technical Learning Library is a personal project by Mohamed Cherif. It documents and organizes technical learning resources in a consistent, verifiable form. It is not a storefront. Pricing and promotional content do not belong here.

## 2. Scope

The library contains exactly six categories:

| Category | Covers |
| --- | --- |
| AI & Machine Learning | Machine learning, deep learning, LLM applications, retrieval-augmented generation, model evaluation |
| Software Engineering | Architecture, backend and frontend engineering, databases, version control, testing, DevOps |
| Python & Programming | Python language and ecosystem, frameworks, programming fundamentals, other languages |
| AI Governance | Responsible AI, AI risk management, safety practices, regulation and compliance for AI systems |
| Automation & AI Agents | Workflow automation platforms, AI agents, agentic coding tools, tool integration protocols |
| Technical Guides | Practical how-to guides, environment setup, reference sheets, troubleshooting |

New categories require approval from the maintainer and an update to this policy.

## 3. Exclusions

The following must not be added to this repository:

- Business, entrepreneurship or strategy courses
- Management or administrative courses
- Marketing, sales or other commercial courses
- General spreadsheet or Excel templates
- Generic AI prompt collections

A resource that mentions a technical tool does not qualify for that reason alone. Its primary subject must fall within the scope above.

## 4. Sources and attribution

Every resource page must state one of these source labels:

| Label | Definition | Requirements |
| --- | --- | --- |
| **Original Resource** | Published by Mohamed Cherif through official channels, such as Gumroad | Link to the official distribution page |
| **External Reference** | Created and published by a third party | Link to the official source; credit the author; never copy content |

The **Original Resource** label describes where a resource is published. It is not a statement of legal ownership, authorship or rights. A label asserting ownership may be introduced only after ownership and rights have been formally confirmed, and only with an update to this policy.

External references are listed in a clearly separated **External references** section on category pages. They are never presented as original material.

## 5. Copyright and redistribution

- **No redistribution license has been granted** for this repository or any material it describes. All rights are reserved. See [License and usage](README.md#license-and-usage).
- **Never copy third-party course materials**, including text, slides, videos, code or exercises, into this repository.
- **Do not upload complete course files.** Course pages link to the official distribution page instead. This applies until ownership, rights and distribution terms have been confirmed in writing.
- Short factual descriptions, such as titles, module names and topic lists, may be used to describe a resource.
- Companion materials, such as code samples, errata and supplementary notes, may be added only after a maintainer confirms the rights to publish them.
- Archives and bundled course downloads are blocked by `.gitignore` to prevent accidental uploads.

## 6. Accuracy

- Do not invent courses, projects, certifications, credentials, outcomes or endorsements.
- Describe only what a resource actually contains, based on its published listing or the material itself.
- If information is unknown, write **To be confirmed** rather than guessing.
- Use placeholders for content that has not yet been added, and label them clearly.
- Mark time-sensitive statements, such as product features or prices, with the date they were verified, or avoid them.

## Difficulty levels

| Level | Definition |
| --- | --- |
| **Beginner** | No prior experience with the subject required. General computer literacy is assumed. |
| **Intermediate** | Assumes working familiarity with the subject's fundamentals or related tools. |
| **Advanced** | Assumes professional experience. Focuses on production, scale, or specialized depth. |

Levels are assigned by maintainers. A level may be marked **(provisional)** while it awaits editorial review, for example `Intermediate (provisional)`. A resource with no level assigned shows **To be confirmed**. To change or confirm a level, follow [Updating difficulty levels](CONTRIBUTING.md#updating-difficulty-levels).

## 7. Documentation standards

- Write in clear, professional English. Prefer short sentences and active voice.
- Start every page with one H1 title followed by a navigation line linking to the library home and the parent page.
- Use sentence case for headings below H1.
- Use tables for structured metadata and numbered lists for ordered content.
- Use relative links for all internal references. Every page must link back to its parent.
- Avoid emoji, promotional language and unverifiable superlatives.
- Create new resource pages from the [course entry template](templates/course-entry.md).

## 8. Naming conventions

- Category folders: two-digit prefix plus kebab-case name, for example `05-automation-ai-agents`.
- Resource folders: kebab-case name derived from the resource title, for example `fastapi-masterclass`.
- Series: a folder named `<series>-series`, with resource folders numbered in learning order, for example `01-claude-code-fundamentals`.
- Every folder contains a `README.md`.

## 9. Trademarks

Third-party product and company names are trademarks of their respective owners. They are used descriptively to identify the subject of a resource. No affiliation or endorsement is implied unless explicitly stated.

## 10. Review and maintenance

- All changes are made through pull requests and reviewed by the maintainer.
- [CATALOG.md](CATALOG.md) is the single inventory of resources. Category pages and resource pages must stay consistent with it.
- When a course is renamed, retired or moved on its distribution platform, update the catalog, category page and resource page in the same pull request.
- Broken links are treated as defects.

---

[Library home](README.md)
