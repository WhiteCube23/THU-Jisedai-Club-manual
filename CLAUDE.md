# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

LaTeX source (XeLaTeX + ctex, Chinese) for the 清华大学学生次世代动漫社 (THU Student New Era ACG Club) club manual — a print-oriented A4 book with custom chat-bubble layouts, tcolorbox/TikZ decorations, and per-page header/footer/background images.

## Build

```bash
latexmk          # builds main.pdf (latexmkrc forces xelatex, pdf_mode=1)
latexmk -c       # clean aux files
```

Build is font-dependent (SimSun/SimHei/KaiTi, Segoe UI Emoji) and Windows-targeted; needs XeLaTeX.

## Post-processing pipeline (main.pdf → final PDF)

1. `python finalout.py` — merges `cover.jpg` (front cover), `op.jpg` (blank/opener page), and `backcover.jpg` around `main.pdf`, producing `output.pdf`. Requires PyPDF2 + reportlab.
2. Image utilities (PyMuPDF / Pillow):
   - `pdf2png.py` — renders a single-page PDF (e.g. `chapbub.pdf`) to a 2480×3508 PNG at 300 DPI.
   - `png2jpg.py` — **destructively** walks the whole repo converting every PNG to JPG (replaces originals); edit its settings before running.
   - `figures/convertAll.py`, `figures/webp2png.py` — similar one-off figure conversion scripts.

## Structure

- `main.tex` — preamble only: colors, `\chatbubble`/`\chatbubblet` (chat bubbles with avatar, nickname, message, color arg), `\picbox` (caption box), fancyhdr headers/footers using `figures/页眉页脚/head*.pdf` / `foot*.pdf`, odd/even page backgrounds, and `\input`s of the five chapters.
- **Fast preview builds**: two toggles in `main.tex`:
  - `\imgdrafttrue` (preamble, before `\usepackage{graphicx}`): renders every `\includegraphics` as a same-size placeholder box — pagination and layout stay identical to the full build (verified); only image decoding is skipped. Comment the line out for the real-image final build.
  - Chapter toggles (`\chIntrotrue/false` etc.) near `\begin{document}`: chapters 2-5 each start with an explicit `\setlength{\parindent}{0pt}` (their hand-tuned layouts require no-indent; this used to be leaked accidentally by ch1's chatbubbles), so any chapter subset compiles with correct layout. Page numbers/headers may switch sides vs the full build when pagination shifts — that's twoside parity, not a bug.
  - **Never wrap multi-page content in `\begingroup...\endgroup`** (the department table once did): a group boundary spanning shipped pages perturbs the output-routine state and shifts/breaks layout of ALL following pages. For scoped settings spanning pages, use save/restore pairs (`\let` before, restore after) instead.
  - For final output: comment out `\imgdrafttrue` and set all chapter toggles `true`.
- `chapters/1_introduction.tex` … `5_messages.tex` — content, one file per chapter (介绍 / 活动 / Q&A / 分部介绍 / 社员寄语). Content is heavily hand-laid-out with `minipage`, `textpos`, and absolute positioning — small edits can shift pagination; check the rendered PDF.
- `chapbub.tex` — standalone test document for the chat-bubble style (built separately: `latexmk chapbub.tex`).
- `figures/` — images organized in Chinese-named subfolders (头像 avatars, 部门1/部门2 department pages, 页眉页脚 header/footer, 章节首页 chapter openers, etc.), all reachable via `\graphicspath` in main.tex — new images go in a listed subfolder or `figures/`.
- `README.md` — usage notes for `\chatbubble` and `\picbox` including the defined bubble colors (`tao`, `zi`, `qing`, `default`; left bubbles use `default`, right use `zi`).

## Conventions

- Custom macros from main.tex (`\chatbubble`, `\chatbubblet`, `\picbox`, `\emoji`, `categorysection` env) — don't redefine per-chapter.
- Colors `truepurple` (primary), `thuorange` (accents), plus bubble colors are defined globally.
- Layout is twoside/openany: headers, footers and backgrounds differ between odd/even pages.
