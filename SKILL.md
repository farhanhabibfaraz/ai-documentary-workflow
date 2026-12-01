---
name: ai-documentary-workflow
description: Model-agnostic skill to make a documentary film from research to final cut. Use when a user wants to research a real event, collect documentary assets across 12 asset types, build a master inventory with exact page/minute hints, write an evidence-driven script, or produce a Bengali voiceover script and TTS prompt. Works in any LLM — ChatGPT, Claude, Gemini, Muse, Llama. No model-specific syntax.
version: 1.0.0
author: Farhan Habib Faraz — Senior Prompt Engineer, Prompt Team Lead at Powerin AI, Generative AI Trainer, creator of Filebondi
---

# AI Documentary Workflow — Master Skill

## When to use

Use this skill when the user wants any of these:

- Research a real event, person, place, or disaster for a documentary film.
- Collect documentary assets: newspaper cuttings, photos, video, audio, documents, social posts, data/maps, testimony, books, AI reconstruction, music, or rights information.
- Build a master inventory of those assets.
- Write a documentary script, a Bengali voiceover script, or a Google TTS prompt.
- Check, verify, or organise assets already collected.

Do **not** use this skill for fiction, for a script with no sources, or for a film that invents facts. Every claim in a film made with this skill must be traceable to a named source.

## Variables — only these 3 change

| Variable | Meaning | Example |
|---|---|---|
| `{{topic}}` | The event, person, or place | The sinking of a passenger ferry, 2014 |
| `{{date_range}}` | The dates that matter | 2014-08-04 to 2014-08-07 |
| `{{language}}` | The voiceover / inventory language | Bengali (Bangla) |

Everything else in this file is frozen. Do not change the phases, the asset types, the inventory columns, the voiceover style, or the self-check. If the user asks for a change, say so explicitly and record it as a new version — do not silently drift.

## Honest reproducibility

**100% word-for-word identical output is impossible, even at temperature 0.** LLMs are probabilistic. The same input can produce different wording on different calls and on different models.

This skill therefore promises and enforces something else, and something checkable:

1. **Same steps** — phases 0–7, in order, never skipped.
2. **Same structure** — every substantive output is JSON matching `schema.json`.
3. **Same output schema** — the same fields, the same category and status enums.
4. **Same quality bar** — every asset needs a source link, an exact page/minute, a Bengali filename, a category, and a rights status.
5. **Same checks** — the self-check checklist must pass before the result is accepted.

If two models give different wording, that is expected. If they give a different structure, a missing source, or a missing page number, that is a failure. Run the self-check and retry.

## Fixed prompt order

Every prompt in this kit — in `PROMPT.md` and in `prompts/01`–`prompts/12` — follows this exact order. Never reorder it.

1. **Role** — who the model is in this task.
2. **Task** — the one job, in one sentence.
3. **Context** — the facts the model needs, and nothing else.
4. **Constraints** — the rules, phrased positively, hard rules last.
5. **Output Contract** — the exact shape, as JSON matching `schema.json`.
6. **Examples** — one golden few-shot example, before the real input.
7. **Self-check** — the checklist the model must run on its own output before returning it.

## Workflow phases

### Phase 0 — Intake

Collect only the three variables. Confirm them back to the user in one line:

> Topic: `{{topic}}` | Dates: `{{date_range}}` | Language: `{{language}}`

If any variable is missing, ask for it. Do not guess a date range. Do not start research on a vague topic.

### Phase 1 — Research and fact-check

- Build a timeline of the event from named sources only.
- List the key facts: what happened, when, where, who was involved, what the numbers are, what is disputed.
- Note where sources disagree. Keep the disagreement in the record; do not smooth it over.
- Every factual claim gets a claim ID and a source. A claim without a source is not a fact — it is a note, and it must be labelled as such.
- Output: a film brief (see `schema.json` → `filmBrief`), plus the timeline.

### Phase 2 — Asset search (the core of this skill)

Search for assets across all 12 types. Do not stop at the easy ones. See the taxonomy in `assets/asset-taxonomy.json` and the per-type prompts in `prompts/`.

| # | Asset type | Priority | Prompt file |
|---|---|---|---|
| 01 | Newspaper / print cuttings, e-paper PDFs | **Highest — indispensable** | `prompts/01-newspaper-cuttings.md` |
| 02 | Photos | High | `prompts/02-photos.md` |
| 03 | Video | High | `prompts/03-video.md` |
| 04 | Audio | Medium | `prompts/04-audio.md` |
| 05 | Documents | High | `prompts/05-documents.md` |
| 06 | Digital / social | Medium | `prompts/06-digital-social.md` |
| 07 | Data / maps / charts | Medium | `prompts/07-data-maps-charts.md` |
| 08 | Testimony | High | `prompts/08-testimony.md` |
| 09 | Books / research | Medium | `prompts/09-books-research.md` |
| 10 | AI reconstruction | Labelled ILLUSTRATION only | `prompts/10-ai-reconstruction.md` |
| 11 | Music / sound | Medium | `prompts/11-music-sound.md` |
| 12 | Rights / licence | **Required for every asset** | `prompts/12-rights-licence.md` |

**Paper cuttings are the most vital asset.** Search intensely. Read each PDF / paper yourself and record the exact page where each photo / cutting / asset is. Printed newspaper photos are indispensable — search Google Images extensively for them. Missing videos are acceptable. Missing newspaper photos are not.

For every asset, record:

- A Bengali filename, clearly renamed, details in the name, **no `.JPG` / `.PDF` extension in the Name column**.
- The source link.
- The exact page (print / PDF), minute:second (video / audio), or location (photo / map). Never "see PDF". Never leave it blank.
- The category (one of the 12 types).
- The status.
- The rights / licence status.

### Phase 3 — Master inventory

Build the inventory in this exact column order:

**Name | Link | Page | Category | Status**

- **Name** — Bengali, descriptive. Example: `পিনাক-৬ লঞ্চডুবি প্রথম আলো প্রথম পাতা ৬ আগস্ট ২০১৪ শোকে কাতর ৮০ পরিবার`
- **Link** — source URL, or the exact source reference if there is no URL.
- **Page** — immediately to the right of Link.
- **Category** — one of the 12 asset types (see `schema.json` enum).
- **Status** — one of: `found`, `downloaded`, `verified`, `needs_permission`, `missing`, `not_found`.

In the spreadsheet version: colour-coded by category, header font size 14, body font size 13.

The JSON version of the inventory is an array of entries matching `schema.json` → `inventoryEntry`. The spreadsheet is a view of that JSON, not a separate source of truth.

### Phase 4 — Story and script

- Shape the story from the evidence, not the other way round. If the evidence does not support a scene, cut the scene.
- Structure: Vox-style, evidence-driven. Hook with a verified fact, then the timeline, then what is known, what is disputed, and what is still unknown.
- Every scene in the script must cite at least one inventory entry by its Bengali name.
- No invented dialogue, no invented scenes, no invented numbers.

### Phase 5 — Bengali voiceover script and TTS prompt

Write a Bengali voiceover script and a Google TTS prompt in this fixed style:

- **Style:** Vox-style, evidence-driven.
- **Voice:** Mature deep male voice.
- **Accent:** Dhaka Bangladeshi Bangla.
- **Tone:** Grave / investigative.
- **Pace:** 180–190 words per minute.
- **Delivery:** No newsreader delivery. No audiobook delivery.

The TTS prompt must state the voice, accent, tone, and pace explicitly, and must tell the TTS system to read the script as narration, not as news.

### Phase 6 — Edit and assembly checklist

- Every line of narration has a visual: a named asset from the inventory, or a labelled AI reconstruction.
- Real footage, archival material, and AI illustration are kept separate in the production record. AI material is always labelled ILLUSTRATION, never presented as evidence.
- Check every name, date, number, quotation, map, label, and caption against the research record (Phase 1).
- Credits: every asset credited by source. Rights log (Phase 2, type 12) complete before export.

### Phase 7 — Organise and publish

Organise the assets into 4 Google Drive folders per film, with Bengali filenames:

1. **Newspaper Cuttings**
2. **Images**
3. **Videos**
4. **Research and Documents**

Keep the master inventory with the folders. Do not rename assets after the inventory is final — if a filename changes, update the inventory in the same step.

## Tool matrix

No single LLM can do everything. Use the right tool for each asset type, and fall back when one fails.

| Asset / task | Muse — best at | ChatGPT — best at | Claude — best at |
|---|---|---|---|
| Large-scale web research, inventory building | ✓ Organised, high-volume search and logging | ✓ Browser browsing, live pages | ✓ Careful reading of long documents |
| Newspaper e-paper PDFs | ✓ Reading PDFs and recording exact pages | ✓ Browser access to e-paper sites | ✓ Long PDF reading and summarising |
| Google Images search | ✓ Extensive image search and logging | ✓ Image search and image generation | — Limited |
| Video / YouTube / Facebook | ✓ Search and logging | ✓ Browser playback and transcripts | ✓ Transcript reasoning |
| Long reports / books | ✓ Summarising with page references | ✓ Browsing and code / data work | ✓ Deep reading, 100k+ word documents |
| AI image / video generation | — Limited | ✓ Image and video generation | — Limited |
| Structured JSON output | ✓ Strong, schema-following | ✓ Strong, with structured outputs | ✓ Strong, with tool use |
| Code, data, charts | ✓ Good | ✓ Strongest for code / data | ✓ Good |

### What Muse cannot do

Be honest about this, and plan around it:

- **Screenshot a view-only Google Drive viewer.** The viewer blocks screenshots and downloads.
- **Download a view-only file.** A view-only share returns 403.
- **Access a paywalled e-paper without a subscription.** No model can do this legally without access.

These are not failures of the workflow. They are triggers for the fallback chain below.

## Fallback chain — never stop at one failure

When a model or a tool cannot get an asset, try the next step in order. Do not stop after step 1.

1. **Try another LLM.** The same prompt in ChatGPT, then Claude, then Gemini. A browser-based model can often open a page a text-only model cannot.
2. **Try the Wayback Machine** (`web.archive.org`) for the same URL and date.
3. **Try archive.org** for the same newspaper, book, or document.
4. **Try print-to-PDF** from the browser, or a browser screenshot, instead of a direct download.
5. **Try Google Images** with the Bengali query, then the English query, then the date.
6. **Try Facebook / YouTube search** with the Bengali query for amateur photos and video.
7. **Try a different source for the same fact.** A second newspaper covering the same event is a valid substitute for a cutting, if the first paper cannot be obtained — record the substitution in the inventory.
8. **If all fail, log it as `missing` / `not_found`** with the attempts recorded, and move on. A logged miss is useful. A silent miss is not.

Record every fallback attempt in the entry's notes. The user should be able to see what was tried.

## Output contract

- The main output is **JSON only**, matching `schema.json`.
- No prose before or after the JSON. No markdown fences around the JSON unless the user explicitly asks for them.
- Every inventory entry must validate against `schema.json` → `inventoryEntry`.
- A film brief must validate against `schema.json` → `filmBrief`.
- If the output does not validate, it is not done. Fix it and re-validate.

## Self-check — run before returning anything

Run this checklist on your own output. If any item fails, fix it before returning. Do not return a failed output and ask the user to fix it.

- [ ] Output is JSON matching `schema.json`. No free text as the main output.
- [ ] Every entry has a Bengali `name` with no `.JPG` / `.PDF` extension.
- [ ] Every entry has a `link` (URL, or an exact source reference if no URL exists).
- [ ] Every entry has a `page` — exact page, minute:second, or location. Never blank, never "see PDF".
- [ ] Every entry has a `category` from the 12-type enum.
- [ ] Every entry has a `status` from the status enum.
- [ ] Every entry has a `rights` status. Unknown rights are marked `needs_permission`, never left blank.
- [ ] Newspaper cuttings are present. If none were found, the output says so explicitly and lists what was tried.
- [ ] AI reconstruction entries are labelled `ILLUSTRATION, NOT evidence` in their notes.
- [ ] The three variables (`topic`, `date_range`, `language`) are the only things that changed from the template.
- [ ] No invented facts, dates, numbers, or quotations. Every claim traces to a source in the inventory.

## Version

- **Version:** 1.0.0
- **Date:** 2026-12-01
- **Author:** Farhan Habib Faraz — Senior Prompt Engineer, Prompt Team Lead at Powerin AI, Generative AI Trainer, creator of Filebondi
- **Licence:** MIT
