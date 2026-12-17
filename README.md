# React Chunk & Persistent URL State UI (`react-chunk-ui-architect`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-skills-7c3aed.svg)](https://marketplace.ostrojs.com/skills/react-chunk-ui-architect)
[![Category](https://img.shields.io/badge/Category-frontend-f59e0b.svg)](https://marketplace.ostrojs.com/skills/react-chunk-ui-architect)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/skills/react-chunk-ui-architect)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fskills-1f2937.svg)](https://github.com/OstroCowork/react-chunk-ui-architect)

Guides chunk-based `React.lazy` component hierarchies, persistent URL query state on refresh, and clean hook/presentation separation.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`ostro.manifest.json`](./ostro.manifest.json) | Canonical skill package manifest, governance metadata, and repository links |
| [`SKILL.md`](./SKILL.md) | Primary skill instructions, frontmatter metadata, and React UI architecture standards |
| [`references/component-budgets.md`](./references/component-budgets.md) | Target file line budgets for components, page chunks, and custom hooks |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Scope & Activation

- **Extension Type:** `skills`
- **Category:** `frontend`
- **Publisher Tier:** `official_default`
- **Audience:** `agent_callable`
- **Removable:** `true`
- **Activation Tags:** `react`, `frontend`, `tailwind`, `routing`, `lazy`

---

## Core Rules & Checklists (`SKILL.md`)

Follow these frontend standards for every React page, modal, tab, and inspector view:

1. **Chunk-Based Code Splitting**
   - Wrap top-level routes and pages in `React.lazy()` + `<Suspense fallback={<PageSkeleton />}>` + `<ErrorBoundary>`.
   - Split components exceeding ~200 lines into focused presentational sub-components and `use*` controller hooks.
2. **Mandatory URL State Retention**
   - Bind active menus, sub-tabs, selected entities, and filter states to URL search params (`?tab=...&sub=...`) so page reload preserves exact UI context.
3. **Resilient UX Feedback**
   - Always surface loading skeletons, empty states, and actionable toast notifications for async mutations.

---

## Included References (`references/`)

- **[`references/component-budgets.md`](./references/component-budgets.md)** — *React Component Budgets*:
  - **Component:** `50–200` lines
  - **Page Chunk:** `100–250` lines
  - **Custom Hook (`use*`):** `30–150` lines

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/skills/react-chunk-ui-architect](https://marketplace.ostrojs.com/skills/react-chunk-ui-architect)
- **Repository:** [https://github.com/OstroCowork/react-chunk-ui-architect](https://github.com/OstroCowork/react-chunk-ui-architect)
- **Issues:** [https://github.com/OstroCowork/react-chunk-ui-architect/issues](https://github.com/OstroCowork/react-chunk-ui-architect/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
