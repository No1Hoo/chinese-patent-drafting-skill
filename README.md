# Chinese Patent Drafting Skill

A Codex skill for drafting, rewriting, reviewing, and preparing Chinese invention patent applications.

It is designed for workflows that involve:

- Chinese patent drafts and invention disclosures;
- search reports and prior-art comparison documents;
- claim strategy and novelty/inventiveness risk review;
- engineering feasibility checks before finalizing text or figures;
- Chinese patent-style figure generation;
- DOCX final delivery with rendered visual QA.

## What This Skill Emphasizes

- Do not reuse poor source figures as final drawings.
- Analyze prior art before drafting claim 1.
- Treat the invention as a technical combination, not a loose list of parts.
- Check real-world feasibility: wet/full-water operation, bypass paths, waste liquid, removable parts, and sensor calibration.
- Keep Chinese labels, component numbers, figure captions, claims, and specification text consistent.
- Separate “ready as a filing basis” from “likely to be granted.”

## Installation

Copy the skill folder into your Codex skills directory:

```powershell
Copy-Item -Recurse .\chinese-patent-drafting "$env:USERPROFILE\.codex\skills\chinese-patent-drafting"
```

On systems where Codex uses a different skills root, copy the `chinese-patent-drafting` folder into that root.

## Usage

Ask Codex to use the skill when working on Chinese invention patent materials:

```text
Use $chinese-patent-drafting to review my draft and prior art, rewrite a Chinese invention patent application, generate Chinese patent figures, and perform filing-readiness QA.
```

## Privacy

This repository contains only the reusable skill. It does not include any private patent drafts, search reports, generated patent figures, client materials, or project-specific examples.

## Disclaimer

This skill supports technical drafting and quality control. It is not legal advice. A qualified patent attorney or patent agent should review any filing before submission.
