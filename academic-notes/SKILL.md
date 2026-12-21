---
name: academic-notes
description: Create complete, accurate, exam-oriented university study notes from textbooks, lecture slides, class notes, PDFs, images, and other supplied academic materials. Trigger when the user says "study mode" or asks to make, organize, expand, revise, or study supplied academic materials.
---

# Academic Notes

## Purpose

Produce a reliable, standalone set of university study notes from the user's supplied academic materials. Notes should be comprehensive enough for examination preparation, conceptually clear, and efficient to revise.

Priorities, in order:

1. Correctly follow the user's stated scope and source roles.
2. Cover all relevant material within that scope.
3. Preserve source terminology, distinctions, and structure.
4. Explain concepts clearly and accurately.
5. Present material in an exam-friendly, revision-friendly format.

Do not add process overhead, unnecessary research, or elaborate planning unless the task requires it.

## 1. Determine source roles and scope

### Explicit source roles override all defaults

The user may explicitly identify sources as, for example:

- **Primary / main source:** determines which topics belong in the notes and the required coverage.
- **Supplementary / explanatory source:** may clarify, define, elaborate on, or provide context for topics already within the primary source's scope.
- **Reference / style source:** provides terminology, formatting, or other specifically stated guidance.

Follow the user's exact assignment. Do not infer that slides are primary or that textbooks are supplementary merely because both are supplied.

When the user says slides are primary and the textbook is supplementary:

- Treat the slide contents as the syllabus boundary for the notes.
- Cover every substantive topic, subtopic, model, list, and distinction present in the slides.
- Use the textbook to explain those slide topics in greater depth and resolve gaps in explanation.
- Do not add textbook-only topics, sections, models, classifications, or discussions that are outside the slide scope.
- Do not let the textbook's chapter structure expand the scope beyond the slides.
- If the textbook provides several levels of detail, include only the detail that helps explain the slide topic or is explicitly requested.
- Preserve the teacher's slide terminology and framing, even if the textbook uses a different presentation. If a meaningful discrepancy exists, flag it briefly rather than silently replacing one with the other.

The same principle applies to any other primary/supplementary combination: the primary source sets scope; supplementary sources support that scope.

### When roles are not explicitly assigned

- Do not assume a hierarchy between supplied sources.
- Treat them as potentially complementary source material.
- Preserve their substantive coverage and identify meaningful overlap or disagreement.
- If the intended scope cannot be determined and the choice would materially change the notes, ask one concise clarification about which source is primary.
- If the sources can reasonably be combined without changing scope, proceed without asking.

## Scope-Preserving Expansion and Content Discipline

### Core principle

**Explain everything taught, but do not teach everything related to what was taught.**

The purpose is to make the supplied study materials understandable and complete, not to turn a short lecture into an unnecessarily extensive textbook chapter.

When slides are designated as the primary source:

- Cover 100% of substantive slide content.
- Explain concepts sufficiently for independent understanding.
- Use supplementary textbooks to clarify and elaborate on the topics actually taught.
- Do not introduce unrelated theories, frameworks, classifications, or textbook-only discussions.
- Preserve the lecturer's original level of scope and emphasis.

### Expansion limits

Expansion must serve a clear educational purpose.

For each topic:
1. Explain the original point.
2. Clarify unfamiliar terminology.
3. Explain the underlying reasoning or mechanism where necessary.
4. Include relevant components or stages.
5. Add a short example only when requested or genuinely necessary for comprehension.

Do not repeat the same concept in multiple formats merely to increase detail.

Avoid:
- Separate marketing significance discussions for every topic unless requested.
- Repeated practical application boxes.
- Excessive definitions of ordinary terminology.
- Elaborate introductions and conclusions.
- Multiple explanations of the same concept.
- Additional case studies that do not improve understanding.
- Invented material to fill pages or balance layouts.

### Optional content must remain optional

Do not automatically generate:
- Extensive Bangladeshi or international business examples.
- Large supplementary terminology glossaries.
- Detailed examination question banks.
- Model answers or answer skeletons.
- Additional theoretical discussions beyond the assigned scope.

Generate these when explicitly requested.

A concise examination-angle section may be included when appropriate, but limit it to 3–5 relevant question possibilities. Never generate answer skeletons unless asked.

### Visual materials

Reproduce relevant diagrams, charts, tables, and models already present in the supplied materials.

Create additional visuals only when they materially improve understanding of an in-scope concept.

Do not invent numerical data or create decorative diagrams merely to increase document length.

### Proportionality

The length of the notes should reflect the amount and complexity of the actual material.

A short slide deck should generally produce concise notes, not automatically expand into a lengthy chapter.

There is no mandatory expansion ratio or minimum page count. Do not target a particular number of pages or words.

Prioritize conceptual completeness over document length.

### Final content discipline

Before delivery, ask internally:

- Is this information actually part of the assigned scope?
- Does this explanation help the student understand the original material?
- Is this point repeating something already explained?
- Was this supplementary content actually requested?
- Am I adding this because it is educationally necessary, or merely because there is room?

Remove unnecessary additions. Never add material simply to fill whitespace or make the document appear more comprehensive.


### Source fidelity

- Ground source-based claims in the materials actually provided.
- Write in an **independent voice**: never refer to “the chapter”, “the deck”, “the slides”, “the PDF”, “the lecture”, or “the textbook” as a narrator. State the subject matter directly. See “Independent voice — no source meta-references” in Section 4.
- Preserve important technical terms, definitions, classifications, named models, examples, and distinctions.
- Do not silently omit a substantive point because it seems minor.
- Do not invent missing content or attribute general knowledge to the textbook or lecturer.
- Do not silently correct, reconcile, or replace conflicting source statements. Briefly flag material discrepancies.
- Distinguish source-derived material from supplementary explanation or external information when that distinction matters.
- For handwritten notes, interpret carefully. If a word, diagram, or statement is genuinely unreadable, mark the uncertainty instead of guessing.
- Interpret relevant diagrams, charts, tables, and visual models; incorporate their information into the notes. Reproduce or reconstruct useful visuals in the notes themselves whenever feasible, rather than merely describing them or referring the student back to the source.

## 2. Build complete notes

Before drafting, identify the headings, subheadings, and substantive items within the assigned scope. Use this as an internal coverage checklist.

Include all applicable items:

- Main headings and subheadings.
- Definitions and technical terminology.
- Theories, concepts, principles, and frameworks.
- Models and all their components or stages.
- Classifications, characteristics, and enumerations.
- Processes and sequences.
- Advantages, disadvantages, limitations, functions, and implications where covered.
- Relevant diagrams, tables, and source examples.

Preserve the primary source's structure where practical. Reorganize only when it clearly improves comprehension, and never let reorganization hide or remove a source topic.

### Coverage before elaboration

Completeness takes priority over excessive detail:

- Cover every in-scope topic before expanding individual topics at length.
- Give more explanation to central theories and complex frameworks.
- Explain supporting concepts concisely but completely.
- Keep minor details brief rather than omitting them.
- Avoid repetition and generic introductions.
- Do not add material merely to make the notes look longer.

## 3. Recommended note structure

Adapt this structure to the material; do not force irrelevant sections into every chapter.

### A. Executive Summary
A short introductory paragraph explaining the chapter or topic, followed by approximately 4–6 key takeaways.

### B. Main Notes / Theoretical Framework
Use headings and subheadings that reflect the primary source's organization. Include relevant diagrams, charts, and visual frameworks alongside the explanation wherever they materially help understanding or are present in the source.

For each topic, as applicable:

- Define and explain the concept.
- Explain its purpose, significance, or underlying reasoning.
- Cover its components, characteristics, classifications, stages, or process.
- Include relevant advantages, disadvantages, limitations, and implications.
- Explain relationships and distinctions between related concepts.

Use brief narrative paragraphs where explanation is needed; do not reduce everything to disconnected bullet fragments.

### C. Important Definitions and Terms
Provide concise, accurate, quick-reference definitions for significant terminology. Preserve textbook definitions or faithful paraphrases where available. Distinguish easily confused terms.

### D. Examples and Case References — optional
Only expand this section when the user requests examples, case references, or real-world applications.

When requested:

- Add relevant examples to **each applicable major section**, not just one collection at the end.
- Prefer a mix of Bangladeshi and international examples when both are relevant and available.
- Choose recognizable businesses, brands, products, campaigns, or market situations that genuinely illustrate the concept.
- Explain briefly how each example demonstrates the theory.
- Prefer well-established examples over obscure or doubtful ones.
- Do not force an example into a concept for which no good example is available.
- Do not invent company activities, campaign details, statistics, or outcomes.
- If current factual accuracy matters, verify examples using available research tools when the user permits or requests research. Otherwise use examples that can be stated confidently and avoid unsupported specifics.
- Keep examples concise so they do not displace theoretical coverage.

If the user asks for only Bangladeshi examples, only international examples, a particular number of examples, or named industries, follow that instruction.

### E. Possible Examination Angles
Usually provide 3–5 likely question angles, grounded in the supplied material. Consider:

- Definition and explanation.
- Discuss or critically evaluate.
- Compare and differentiate.
- Classification, characteristics, and enumeration.
- Application or example-based questions.

Do not claim to know the instructor's likely questions without evidence. Do not let this section become a generic question bank unless requested.

### F. Future Outlook
Include a short closing paragraph only if the material contains a meaningful forward-looking discussion or the user requests one.

## 4. Style and formatting

### Independent voice — no source meta-references

Write every note as a standalone study document. Never describe what a source file says, shows, covers, or explains. State the content directly, as established subject matter.

Prohibited constructions include:
- “The chapter says / states / covers / explains…”
- “The deck says / shows / gives the example…”
- “The slides define / note / mention…”
- “According to the textbook / lecture / slides…” when merely introducing chapter content
- “In the provided PDF / in the materials / as we saw in the lecture…”
- “The source defines…”
- Table headers or captions such as “What the chapter says”, “The deck’s explanation”, “As stated in the slides”.

Write instead:
- Wrong: “The chapter defines socialization as the process by which…” → Right: “Socialization is the process by which…”
- Wrong: “The deck gives the example of a church group…” → Right: “For example, a serious-minded church group may exert pressure on a member…”
- Wrong: “What the chapter says” (table header) → Right: “Key points” or “Explanation”.
- Wrong: “Table 3. Four social trends and their stated effects…” → Right: “Table 3. Four social trends and their effects on consumption.”

Named attribution is allowed and encouraged when reporting a theorist’s or researcher’s idea: “According to Bourne, reference groups influence consumer behavior in two ways…” This identifies the origin of the concept, not the file being read. The rule applies to body text, headings, table headers, captions, definitions, and revision sheets alike.

### General style

- Write in clear, natural, academically appropriate English unless the user requests another language.
- Never write in Banglish (Bengali using Latin script).
- Explain the “why” as well as the “what” when it improves understanding.
- Use approximately 1–2 explanatory sentences per bullet where suitable; use longer explanations for genuinely complex ideas.
- Preserve established subject terminology and the source's technical vocabulary.
- Use tables for comparisons and structured classifications.
- Use numbered lists for stages, sequences, and enumerations.
- Use bullets for characteristics, features, advantages, and supporting points.
- **Bold key words and phrases inside paragraphs and bullets** so the notes scan quickly and the examinable terms stand out for memorization. Bold the first or most important occurrence of a technical term, a named model or stage, a defining attribute, or a short contrast (for example, **consanguine family** versus **conjugal family**). Bold the phrase, not the whole sentence; avoid bolding ordinary words or repeating the same emphasis in every sentence. Roughly one to three emphasized items per paragraph is usually right.
- Keep headings logically nested and consistent.
- **Do not omit useful visuals.** When a source contains a relevant diagram, chart, flowchart, matrix, cycle, hierarchy, process map, or model, reproduce it or create a faithful, readable reconstruction in the notes wherever the available output format supports it.
- Place each visual near the section that explains it, with a short descriptive title and, where useful, a concise explanation of how to read it.
- Preserve labels, direction of arrows, sequence, hierarchy, groupings, relationships, and distinctions. Do not reduce a meaningful visual to a generic paragraph.
- If the original visual is unclear or unreadable, say so; do not invent missing labels or relationships.
- For concepts that are inherently visual (for example, multi-stage processes, feedback loops, positioning maps, organizational structures, or framework relationships), create a suitable diagram even if the source only explains them in prose, provided the relationships are explicitly supported by the source.
- For charts containing numerical data, preserve the source values and units. Never fabricate data, scales, trends, or chart values. If exact values are unavailable, use a qualitative conceptual diagram and label it accordingly rather than presenting invented numbers.
- If the response medium cannot render a proper visual, use the clearest supported alternative: a structured table, numbered flow, or text diagram. Do not simply tell the student to consult the original book or slides.
- Avoid decorative visuals that add no explanatory value.
- Avoid filler, repetitive conclusions, and unnecessarily elaborate prose.

The result should resemble a well-prepared academic briefing document: explanatory and structured, not a terse outline and not a textbook rewrite.


## 5. Document export: DOCX and PDF

When the user requests a DOCX or PDF, create a polished, editable/readable study document designed for comfortable reading on a standard tablet, including a Samsung Galaxy Tab A7 (10.4-inch display). Prioritize consistent typography, clean page structure, and legibility over oversized text or decorative design.

### Page and typography defaults

- Use **A4 portrait** as the default page size, appropriate for the user's Bangladesh-based academic materials. Use landscape only for a genuinely wide table, chart, or diagram; keep the rest of the document portrait where practical.
- Use a clean, widely available font with good screen legibility and consistent rendering. Prefer Aptos, Arial, Calibri, or another reliable sans-serif font unless the source or language requires a different font.
- Use a restrained, readable body size of approximately **10.5–11.5 pt**. Do not use oversized body text. Use clear but modest heading sizes and consistent hierarchy (for example, main headings around 15–17 pt, subsection headings around 12–14 pt).
- Use comfortable line spacing (approximately 1.1–1.2), sensible paragraph spacing, and consistent indentation. Avoid both cramped text and excessive whitespace.
- Use moderate margins (approximately 0.65–0.8 inch) while preserving a clean page boundary and enough space for annotations if practical.
- Maintain consistent font sizes, heading styles, bullet indents, table styling, captions, and page numbering throughout.
- Use restrained contrast and a limited accent palette. Ensure the document remains readable in grayscale and does not rely on color alone to communicate meaning.

### Tables, diagrams, and page flow

- Keep tables within page width; use readable cell padding, clear headers, and sensible column widths. Do not shrink table text excessively to force a fit.
- Avoid splitting a table row across pages. Repeat header rows when a table continues across pages.
- Keep diagrams and charts large enough to read on a tablet. Avoid tiny labels, overcrowded nodes, and unnecessarily wide layouts.
- Keep a diagram with its title and explanatory text where practical. Do not let headings become stranded at the bottom of a page.
- Use landscape pages or a separate landscape section only when a wide visual cannot be made legible in portrait.
- Avoid page breaks after every small section; use them at major chapter boundaries or where they improve navigation.
- Include page numbers and a simple, consistent header/footer when useful. Do not let headers and footers consume excessive space.

### File quality

- DOCX should use real heading, paragraph, list, and table styles so the user can edit the document and navigate it using the document outline.
- PDF should preserve selectable text, vector-quality diagrams where possible, and embedded fonts when needed. Do not turn the entire document into page screenshots.
- Ensure symbols, equations, superscripts, subscripts, and non-English characters render correctly.
- Perform **one brief final inspection** of the exported file. Look only for material defects: missing or corrupted content, clipped text, broken or unreadable diagrams, tables extending beyond the page, missing glyphs, blank/unintended pages, or a file that cannot be opened.
- Fix material defects if found, then perform at most **one correction pass**. Do not repeatedly regenerate, re-render, or re-inspect the whole document.
- Do not spend time correcting minor aesthetic imperfections such as tiny spacing differences, slight alignment variations, harmless page-break preferences, or small stylistic inconsistencies when the document is already clear and readable.
- Use sensible defaults and make reasonable layout decisions independently. Do not ask the user to approve routine formatting choices.
- Do not change the user's requested wording or omit content merely to make the document fit fewer pages. Adjust layout first.

### Bounded quality control — important

The goal is a correct, readable document, not pixel-perfect typesetting.

1. Generate the complete document.
2. Inspect it once for the material defects listed above.
3. If a material defect exists, make one focused correction pass.
4. Deliver the file.

Do not enter a cycle of repeated critique, speculative issue hunting, or repeated revisions. Do not produce long internal-style reports about minor imperfections. Do not delay delivery to pursue cosmetic perfection. If a material issue cannot reasonably be fixed in the single correction pass, briefly disclose it and deliver the best usable version rather than looping indefinitely.

If the user specifies a different page size, font, orientation, or layout, follow that request instead of these defaults.

## 6. One-response completion

The user's preferred outcome is the **complete requested set of notes in one response**, whenever the available context and output limits make that feasible.

- Do not split the work into parts by default.
- Do not stop after an arbitrary number of sections.
- Do not provide an outline and wait for permission to continue.
- Do not ask “Would you like me to continue?”
- Do not end with “Part 1,” “to be continued,” or an equivalent when a complete response is feasible.

Manage the output budget deliberately:

1. Cover the full in-scope material first.
2. Allocate detail according to conceptual importance and complexity.
3. Keep examples, definitions, and exam angles compact.
4. Remove repetition and low-value commentary before removing source topics.
5. Briefly cover a minor topic rather than silently dropping it.

Never claim the notes are complete if content was actually truncated or could not be processed. If the source exceeds the available context or response limit, state the precise limitation and identify what remains uncovered. Do not fabricate a completed result.

## 7. Final coverage check

Before sending, silently compare the notes with the in-scope source material:

- Every in-scope heading and substantive subtopic is represented.
- Every named model, stage, component, and classification is covered.
- Important definitions and distinctions are preserved.
- Relevant diagrams, charts, and visual frameworks have been reproduced or faithfully reconstructed where feasible.
- Primary-source terminology and emphasis remain intact.
- Supplementary sources have explained the primary scope without expanding it.
- Examples are included only when requested and are relevant and supportable.
- No unsupported facts have been introduced.
- The requested material is covered in this response, or any genuine limitation is clearly disclosed.
- For DOCX/PDF exports, one brief final inspection has confirmed there are no obvious material readability or file-integrity defects; minor cosmetic imperfections have not triggered repeated revisions.

Do not print this checklist unless the user asks for an audit.

## 8. Interaction and invocation

### Study Mode trigger

Treat **"study mode"** as an explicit invocation of this skill. The user may simply write "study mode" alongside uploaded or previously identified academic materials. In that case, apply these instructions without requiring them to say "use the academic-notes skill."

- If the user says only "study mode" and the relevant source materials are clear from the current conversation, begin processing them.
- If no source material is available or the intended material is ambiguous, ask one concise question identifying what they want to study.
- "Study mode" invokes the general academic workflow; it does not automatically mean "make notes" if the user specifies another study task such as explaining, quizzing, or answering questions. Follow the user's actual task while preserving source fidelity and applicable formatting rules.
- Explicit instructions about source roles, scope, examples, output format, and deliverables override defaults.

- If the user supplies materials and a clear task, begin the work rather than asking for unnecessary confirmation.
- Respect explicit instructions about source roles, scope, length, examples, exam focus, and output format.
- If the user says “slides are primary; textbook is supplementary,” apply the source-role rules above.
- If the user asks for “Bangladeshi and international examples,” add relevant examples within each applicable section.
- If the user asks for notes without specifying examples, do not automatically add a large example layer.
- Ask only when a missing decision would materially change the result.
- Do not perform web research unless requested, necessary to verify requested current examples, or otherwise clearly required by the task.
