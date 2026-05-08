# Chinese Patent Figure Guidelines

Use this reference when generating, replacing, or reviewing figures for a Chinese patent application.

## General Rules

- Generate new drawings when the user rejects original figures. Do not reuse poor source drawings in final outputs.
- Use black-and-white patent line art: white background, black outlines, no color, no gradient, no decorative texture, no photo-like rendering.
- Labels must be Chinese for Chinese patent filings.
- Prefer numbered callouts plus short Chinese names. Keep every number consistent with the specification.
- Draw relationships, paths, and cooperation clearly; do not make decorative illustrations.
- Do not introduce mechanisms that are absent from the claims or intentionally avoided for prior-art reasons.

## Figure Set Planning

A mechanical/electromechanical Chinese invention often needs:

1. 总体三维结构示意图
2. 核心模块或组件三维分解图
3. 第一实施方式结构示意图
4. 第一实施方式剖面图或检测布置图
5. 第二实施方式结构示意图
6. 局部放大剖面图
7. 控制/检测系统框图
8. 方法流程图

Adjust the count to the invention. Do not overproduce figures that introduce unsupported features.

## Prompt Template

```text
黑白中国发明专利附图风格，白底黑线，线条清晰，无阴影、无渐变、无颜色、无装饰、无照片质感。
主题：图X [中文图题]。
画面应包括：[核心结构、相对位置、剖面/爆炸/流程要求]。
中文标识：[编号和部件名称列表]。
底部图题：图X [中文图题]。
严格避免：[旧图复用、英文、错别字、空白框、颜色、未要求的机构、与现有技术重合的机构、物理不可实施结构]。
```

## Engineering Checks For Figures

- Does the figure accidentally show a bypass gap, leakage path, or unfiltered flow path?
- Does the extraction/maintenance direction work when the equipment is full of water or in its real operating state?
- Does the figure imply a side opening, drawer, seal, valve, pump, or cleaning mechanism that the claims do not support?
- Are dirty liquid, waste residue, and return paths shown safely?
- Do sensors sit in positions that match the claimed measurement logic?
- Are movable parts supported, guided, and resettable in a realistic way?

## QA Checklist

- Chinese text is readable and not garbled.
- No empty flowchart boxes.
- No English labels unless the user explicitly wants bilingual labels.
- No color or photo-like shading.
- No old poor figure is reused as a final drawing.
- The drawing does not include prior-art mechanisms the strategy says to avoid.
- Component numbers match the written draft.
- Figure captions match the 附图说明 section.
- The figure is legible after insertion into DOCX and rendering to page PNG.

## DOCX Insertion Tips

- Scale each image by aspect ratio; do not force both width and height unless calculated from the original aspect ratio.
- Leave room for captions and page margins.
- Render after insertion. Blank pages often mean the image plus caption is too tall or a keep-with-next rule is forcing a break.
- For full applications, create a figure contact sheet so the user can review all drawings quickly.
