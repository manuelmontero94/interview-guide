# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Two self-contained static pages in Spanish (`lang="es"`) to prepare an AI Engineer interview:

- `index.html`: what to **say**. Priority topics from the job description (first section), HR answers, a STAR story, ML, LLMs and RAG, MLOps, data, APIs, cloud, a glossary and a checklist.
- `practica.html`: how to **do** it. One module per priority topic with a technical review and exercises (hint, solution, expected result), an integrator project and a mock interview.

There is no build step, package manager, linter or test suite. To preview, open a file in a browser or serve the folder with `python3 -m http.server`. All CSS and JS are inline; the only external dependency is Google Fonts.

The base CSS and the `<head>` MutationObserver are duplicated in both pages, so apply style changes to both. The six priority topics link between pages by section id (`#prod`, `#datos`, `#mlops`, `#llm`, `#ms`, `#plataforma`).

## Structure of practica.html

- Each exercise is `<details class="ex" data-ex="ID">` with `.sub` details for hint, solution and expected result, plus a `<input data-done="ID">` checkbox. Progress is saved in `localStorage` under `ck-practica`, keyed by ID, so never rename an existing ID.
- "Abrir todo" skips `.sub` details so solutions stay hidden.
- Code blocks are HTML-escaped copies of working programs. If you change one, run it again and update its expected result. `databricks.py` and the Docker files have never been executed, and the page says so.

## Structure of index.html

- **Content sections**: each section is `<section id="..."><div class="wrap">` with an `<h2>` numbered "N. Title". The sticky `<nav>` links to these ids by hand. If you add, rename or reorder a section, update the nav links and renumber the `<h2>` headings.
- **Topics** are `<details><summary>…</summary><div class="body">…</div></details>`. The search box and the "Abrir todo"/"Cerrar todo" buttons act on every `<details>` element. Content outside a `<details>` (for example the tables in Frameworks, Cloud and Perfil) is only filtered at section level.
- **Content-block classes** (these are the house style, so reuse them):
  - `.say`: a model answer to say out loud
  - `.tip`: a tip
  - `.ana`: an analogy
  - `.steps`: an auto-numbered list of steps (each child is a `<div><span>…</span></div>`)
  - `.cols`: comparison cards
  - `.tag.q` / `.tag.a`: "P" (question) and "R" (answer) badges in summaries
- **Tables** use `class="stack"`. On narrow screens they collapse into label/value rows. The inline `MutationObserver` in `<head>` fills each cell's `data-l` from the header row, so headers must stay in the first row.
- **Data-driven parts** live in the script at the bottom of the page:
  - `gl`: the glossary as an array of `[term, definition]` pairs, rendered into `#gl tbody`. Keep it alphabetical.
  - `ck`: the checklist items, rendered into `#ck`. The checked state is saved in `localStorage` under the key `ck-ai`, keyed by array index, so reordering or inserting items shifts saved state.
  - Text goes through the `esc()` helper before it reaches `innerHTML`.
- **Theming**: CSS custom properties use `light-dark()` on `:root`. Accent `--hot` is pink. `data-theme=light|dark` on `<html>` forces a theme.

## Content conventions

- Write in Spanish, in the second person ("tú"), in short plain sentences. Each topic tends to follow this pattern: concept in one line, then an analogy, the likely question, a model answer and a tip.
- The model answers are written for the candidate's profile: full stack, React and Node, with an XSLT → React 19 migration done using an AI agent. Keep new answers consistent with that story.
- The candidate has no work experience with production AI features, Databricks/BI, MLOps, LLM apps, microservices or data platforms. Never write an answer that claims it; use honesty + concept + bridge + plan.
- The `<meta name="claude:search">` description summarizes the page. Update it if the scope changes.
