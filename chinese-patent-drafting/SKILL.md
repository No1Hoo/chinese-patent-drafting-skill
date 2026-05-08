---
name: chinese-patent-drafting
description: Use when drafting, rewriting, reviewing, or preparing Chinese invention patent applications, especially when the work involves source drafts, prior-art/search reports, claim strategy, engineering feasibility checks, Chinese patent figures, and DOCX final delivery.
---

# Chinese Patent Drafting

Use this skill for Chinese invention patent work: turn rough disclosure materials, weak drafts, search reports, and poor figures into a technically coherent Chinese patent application package.

This skill supports technical drafting and quality control. It is not legal advice. For filing, tell the user to have a patent attorney or patent agent perform final legal review.

## Core Workflow

1. **Collect and preserve materials**
   - Gather the existing draft, invention disclosure, search report, comparison patents, agency comments, product photos, CAD/sketches, experimental notes, and user constraints.
   - Treat old figures as reference-only unless the user explicitly wants reuse. If the user rejects old figures, do not reuse them in final outputs.
   - Keep confidential project outputs out of reusable skills, public repos, and examples.

2. **Build a source inventory**
   - Extract title, technical field, background problem, actual product structure, operation sequence, control logic, maintenance steps, and figure labels.
   - List all candidate technical features and mark them as core, optional embodiment, unsupported, or risky.
   - Keep the original title exactly when the user instructs that it must be retained.

3. **Analyze prior art before rewriting**
   - If search reports or comparison patents are supplied, read them before drafting claims.
   - Build a feature matrix comparing problem, structure, operation path, sensor/control logic, and technical effect.
   - Decide the protectable combination, embodiment-only features, and avoid terms/features.
   - For details, read `references/prior_art_strategy.md`.

4. **Run engineering feasibility checks**
   - Before drafting, challenge whether the proposed structure works in the real operating environment.
   - Check at minimum:
     - full-water or wet-operation maintenance feasibility;
     - side gaps, bypass paths, leakage paths, and unfiltered return paths;
     - whether the drawing implies a physically impossible opening, sliding path, seal, or support;
     - whether sensors measure the intended parameter or need baseline calibration;
     - whether waste liquid, residue, or dirty backflow is safely handled;
     - whether moving parts can be removed, cleaned, and reset by real operators.
   - For a reusable checklist, read `references/engineering_sanity_checks.md`.

5. **Choose the invention line**
   - Express the invention as a system-level technical combination, not a list of parts.
   - Prefer a defensible chain: structure -> measurement/control condition -> operation/maintenance sequence -> technical effect.
   - Put the broadest necessary combination in claim 1; put materials, shapes, counts, thresholds, and variants in dependent claims.

6. **Draft the Chinese application**
   - Write in Chinese patent style with:
     - 摘要
     - 权利要求书
     - 说明书：技术领域、背景技术、发明内容、附图说明、具体实施方式
   - Keep terminology, component numbers, figure references, and method steps consistent.
   - Avoid copied CN-patent sentence patterns and avoid unsupported mechanisms.
   - Add method claims only when the steps cooperate with the apparatus and add protection value.

7. **Generate or replace Chinese patent figures**
   - Use newly generated black-and-white patent line art when figures are poor or rejected.
   - Use the image generation tool requested by the user, such as image2/image generation, and require Chinese labels for Chinese filing.
   - Generate figures that explain the actual structure: 3D/exploded views for assembly, sectional views for flow/sealing, control block diagrams for sensing logic, and flowcharts for methods.
   - After each figure, inspect whether it accidentally shows a forbidden mechanism or physical error.
   - For figure rules and prompt patterns, read `references/figure_guidelines.md`.

8. **Build and render the DOCX**
   - Use a formal Chinese patent document layout.
   - Embed all final figures at readable size with captions.
   - Render the DOCX to page images with the Documents skill before delivery.
   - Inspect rendered pages for Chinese glyphs, clipped figures, blank pages, wrong captions, duplicated figures, and layout overflow.

9. **Final QA and filing-readiness judgment**
   - Re-read the whole draft as if reviewing for real-world implementation errors.
   - Verify claim count, figure count, media count, rendered page count, and risky-term scans.
   - State clearly whether the draft is ready as a filing basis, and separate “can apply” from “likely to be granted.”
   - Flag remaining novelty/inventiveness risks and recommend attorney review before submission.

## Deliverables

For a full rewrite, normally provide:

- `patent_draft.docx` final Chinese application draft
- `patent_draft.md` editable Chinese source
- generated figure PNGs
- a figure contact sheet
- QA notes or readthrough assessment when the project is substantial

Return the final DOCX path first. Include previews or QA artifacts when the user asks or when they are useful for review.

## Drafting Heuristics

- Claim 1 should protect the integrated technical relationship, not the prettiest embodiment.
- Dependent claims should cover practical variants, sensor positions, thresholds, maintenance steps, sealing/drainage details, and positioning details when supported.
- Background should be concise and problem-oriented; avoid unnecessary admissions.
- Technical effects must tie directly to claimed features.
- Avoid absolute promises such as complete sealing, no maintenance, no error, or fully automatic operation unless technically proven and intended.
- Prefer stable Chinese patent phrasing: “包括”、“设置于”、“用于”、“被配置为”、“使得”、“从而”.

## Red Flags

- The text depends on a feature that appears identically in the closest prior art.
- A figure shows side gaps, bypass channels, unsupported openings, impossible extraction paths, or dirty return paths that the text does not handle.
- The draft drifts toward automatic cleaning/backwashing when the invention is positioned as alarm-assisted manual maintenance.
- The method says operation continues normally while the structure being removed is required for filtration.
- Generated figures contain English labels, unreadable Chinese, wrong characters, empty boxes, decorative shading, color, or unclaimed mechanisms.
- Figure references and component numbers disagree between drawings and the specification.
- DOCX text extraction looks fine but rendered pages show blank pages, clipped figures, or broken Chinese glyphs.
