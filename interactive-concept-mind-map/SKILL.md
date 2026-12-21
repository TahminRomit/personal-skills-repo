---
name: interactive-concept-mind-map
description: Build an interactive, concept-based mind map as a single self-contained HTML file from study notes, PDFs, slides, or course material. Use when the user asks for a mind map, concept map, topic map, or visual revision map and wants concepts/connections (not a chapter-by-chapter dump), especially with expand/collapse branches, search, zoom/pan, and a details panel.
---

# Interactive Concept Mind Map

Create a visual, interactive mind map from study material as one HTML file the user can open in a browser. The map should help someone revise by showing how topics connect, not by copying the source in chapter order.

## Goal

Turn supplied material into a concept tree/canvas where:
- the big idea sits at the center
- major concept groups branch out from it
- each topic can open into subtopics and then into concrete key points
- the user can explore, search, and zoom around without the map feeling cramped

## Inputs to confirm (from the conversation)

- Source material: PDF, notes, slides, or an already-summarized file. Prefer an existing notes/source file over re-reading a huge PDF.
- Scope: whole course, selected chapters, or selected topics.
- Output file name and location.
- Theme/detail level: light/dark default, how deep to go (main topics only vs full subtopics).

If the user already gave these, do not ask again.

## Workflow

1. **Pick the source of truth**
   - Use the most structured source available (exam notes, summary HTML/Markdown, chapter notes) before raw slides/PDFs.
   - Do not re-process material the project already marks as processed.

2. **Extract concepts, not chapters**
   - Read the material and identify the real concepts, processes, models, and relationships.
   - Group by meaning (for a sales course this might be foundation/mindset, understanding people, product/value, sales process flow, territory/channel). Do not make one branch per chapter unless the user asks for chapter view.
   - Keep chapter references as metadata on nodes (for example `Ch 6`, `Ch 9-14`) so the map stays useful for exam revision.

3. **Design the node hierarchy**
   - Level 0: one central idea (the course/topic in one sentence).
   - Level 1: 4-6 major concept groups.
   - Level 2: key topics inside each group.
   - Level 3+: subtopics, frameworks, steps, or lists (SPIN, FAB, objection types, closing methods, etc.).
   - Each node should carry only what helps scanning:
     - `label` (short title)
     - `sub` (one-line purpose)
     - `chapters` (small metadata tag)
     - `note` (1-2 line explanation for the details panel)
     - `points` (short key points; use exact exam keywords)
     - `children` (subtopics)
     - optional `connections` (related node ids)

4. **Build one self-contained HTML file**
   - Put data (nodes/groups) in a small JSON object inside the script.
   - Render the map on a canvas/SVG + positioned node cards (no external libraries required).
   - Keep everything in one file (HTML, CSS, JS) unless the user asks otherwise.

5. **Add the interaction basics (minimum useful set)**
   - Click a node to select it and show its details.
   - Click a node with children to expand/collapse its branch; provide a visible +/- control.
   - Search box that filters/highlights matching nodes and auto-expands matching branches.
   - Mouse-wheel zoom anchored to the pointer.
   - Drag background to pan.
   - Buttons: Expand all, Collapse, Fit to screen, Center, Reset.
   - Details panel showing: breadcrumb/path, title, chapter tag, note, key points, child subtopics, and related connections.

6. **Polish for readability (important)**
   - Avoid empty-feeling cards: compact padding, no dead space.
   - Use readable font sizes (titles clearly larger than metadata; body text not tiny).
   - Give enough horizontal/vertical spacing between branches so deep levels do not overlap.
   - Make the details panel minimizable and resizable by dragging its edge.
   - Support dark mode (toggle) with good contrast for text, borders, and connectors.
   - Keep connectors/lines visible but not louder than the content.

7. **Version and deliver**
   - Save with a clear name that includes version when iterating (`... v2.html`, `... v3.html`).
   - Tell the user the file path and how to use it (open in browser; click to expand; scroll to zoom; drag to move; search).
   - If replacing an older version, keep the versioned file and optionally update the latest non-versioned file only when that avoids confusion.

## Quality checks

- Open the HTML in a browser (or at least sanity-check the generated file) and verify:
  - deep subtopics open/close correctly
  - search finds a known term
  - wheel zoom and drag-pan work
  - Fit/Center/Reset work
  - details panel can be minimized and resized
  - dark mode keeps text readable
  - no overlapping nodes at normal zoom
- Keep the map conceptual. If it starts reading like a chapter dump, regroup nodes by concept/process.

## Good defaults (from a working SMGT map)

- Layout: left-to-right tree with the root on the left and deeper levels expanding right.
- Groups: 4-6 color-coded concept groups.
- Node content: short label + one-line subtitle + chapter tag; details live in the right panel.
- Controls: Search, Expand all, Collapse, Fit to screen, Center, Reset, Dark mode, Hide/Show details.
- Interaction feel: smooth zoom, roomy canvas, compact but readable cards.

## Avoid

- Do not dump whole paragraphs into nodes; put detail in the side panel.
- Do not organize only by chapter when the user asked for concepts/connections.
- Do not depend on external CSS/JS libraries for the core map.
- Do not make the UI busy with gimmicks; every control should help revision.
- Do not re-read/rebuild from raw sources if a clean processed note already exists.