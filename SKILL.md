---
name: React Chunk & Persistent URL State UI
slug: react-chunk-ui-architect
version: 1.0.0
category: frontend
tags: [react, frontend, tailwind, routing, lazy]
description: Guides chunk-based React.lazy component hierarchies, persistent URL query state on refresh, and clean hook/presentation separation.
---

# React Chunk & Persistent URL State UI

Follow these frontend standards for every React page, modal, tab, and inspector view:

1. **Chunk-Based Code Splitting**:
   - Wrap top-level routes/pages in `React.lazy()` + `<Suspense fallback={<PageSkeleton />}>` + `<ErrorBoundary>`.
   - Split components exceeding ~200 lines into focused presentational sub-components and `use*` controller hooks.
2. **Mandatory URL State Retention**:
   - Bind active menus, sub-tabs, selected entities, and filter states to URL search params (`?tab=...&sub=...`) so page reload preserves exact UI context.
3. **Resilient UX Feedback**:
   - Always surface loading skeletons, empty states, and actionable toast notifications for async mutations.
