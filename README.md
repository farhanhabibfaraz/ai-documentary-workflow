![AI Documentary Workflow banner](assets/banner.png)

# AI Documentary Workflow

**A model-agnostic Master Kit to make a documentary film, from research to final cut, in any LLM.**

Paste one prompt into ChatGPT, Claude, Gemini, Muse, or Llama, give it a topic, and get the same workflow, the same output structure, and the same quality bar every time. No model-specific tricks. Plain Markdown + JSON only.

> Created by **Farhan Habib Faraz**, Senior Prompt Engineer, Prompt Team Lead at Powerin AI, Generative AI Trainer, and creator of **Filebondi**, a documentary film project.
> This kit is the system behind Filebondi: evidence first, newspaper cuttings first, every asset verified and logged.

---

## What it is

Most documentary prompts are one-off text pasted into one chatbot. This is different. It is a complete, reusable system:

1. **Research** a real event from named, checkable sources.
2. **Collect assets** across 12 asset types, newspaper cuttings, photos, video, audio, documents, social media, data/maps, testimony, books, AI reconstruction, music, and rights.
3. **Log every asset** in a master inventory with its exact page, minute, or location, so nobody has to hunt for it again.
4. **Write a Vox-style, evidence-driven script** and a Bengali voiceover script.
5. **Check everything** against a fixed schema and a self-check checklist before it counts as done.

Only three things change from film to film:

| Variable | Example |
|---|---|
| `{{topic}}` | The sinking of a passenger ferry, 2014 |
| `{{date_range}}` | 2014-08-04 to 2014-08-07 |
| `{{language}}` | Bengali (Bangla) |

Everything else is frozen. That is what makes the output reproducible across models.

## Use it in any LLM in 60 seconds

1. Open any LLM, ChatGPT, Claude, Gemini, Muse, Llama.
2. Copy the whole of [`PROMPT.md`](PROMPT.md) and paste it in.
3. Fill in the three variables at the top:
   - `topic:` your event
   - `date_range:` the dates that matter
   - `language:` Bengali
4. Send it. The model follows the workflow in [`SKILL.md`](SKILL.md) and returns a JSON inventory that validates against [`schema.json`](schema.json).

No sign-up, no code, no model-specific setup. If the model returns free text instead of JSON, or an entry without a source link or a page/minute hint, it has failed the self-check, ask it to run the self-check in `SKILL.md` and retry.

## An honest note on reproducibility

**100% word-for-word identical output is impossible, even at temperature 0.** LLMs are probabilistic; the same input can produce different wording on different calls and different models. This kit does not promise that.

What it does promise, and enforce, is:

- **Same steps**, phases 0–7, in order, never skipped.
- **Same structure**, every output is JSON matching `schema.json`.
- **Same output schema**, the same fields, the same category and status enums.
- **Same quality bar**, every asset needs a source link, an exact page/minute, a Bengali filename, a category, and a rights status. Missing any one of those is a failed output.
- **Same checks**, the self-check checklist at the end of every prompt must pass before the result is accepted.

If two models give you different wording, that is expected. If they give you a different structure, a missing source, or a missing page number, that is a failure, and the kit tells you exactly how to catch it.

## File map

| File | What it is |
|---|---|
| [`SKILL.md`](SKILL.md) | The master skill file. The whole workflow, in one place. |
| [`PROMPT.md`](PROMPT.md) | One copy-paste universal prompt for any LLM. |
| [`workflow.json`](workflow.json) | The whole workflow as structured data. |
| [`schema.json`](schema.json) | JSON Schema for the film brief and every inventory entry. |
| [`llms.txt`](llms.txt) | Plain-text summary so LLM agents can understand this repo at a glance. |
| [`assets/asset-taxonomy.json`](assets/asset-taxonomy.json) | All 12 asset types, with search queries, sources, capture methods, and filename patterns. |
| [`prompts/`](prompts/) | One full prompt per asset type (01–12), each in the fixed order Role → Task → Context → Constraints → Output Contract → Examples → Self-check. |
| [`examples/pinak-6-example-output.json`](examples/pinak-6-example-output.json) | One optional worked example inventory, see the pattern, then swap in any topic. |
| [`examples/pinak-6-brief.md`](examples/pinak-6-brief.md) | A short optional example brief. |
| [`LICENSE`](LICENSE) | MIT licence. |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history. |

## The 12 asset types

| # | Asset type | Priority |
|---|---|---|
| 01 | Newspaper / print cuttings, e-paper PDFs | **Highest, indispensable** |
| 02 | Photos, archival, press, amateur, satellite, present-day location | High |
| 03 | Video, archival, TV news, amateur mobile, CCTV, drone, YouTube/Facebook | High |
| 04 | Audio, radio, interview recording, phone call, ambient | Medium |
| 05 | Documents, govt report, inquiry commission, court, FIR, RTI, company record | High |
| 06 | Digital / social, Facebook, X, TikTok, blog, forum, comments (with screenshot) | Medium |
| 07 | Data / maps / charts, statistics, maps, timelines, graphs, with source | Medium |
| 08 | Testimony, eyewitness, expert, family interview (transcript) | High |
| 09 | Books / research, books, journals, thesis, academic papers | Medium |
| 10 | AI reconstruction, AI image/video, map animation, 3D | Labelled ILLUSTRATION only |
| 11 | Music / sound, score, ambient, theme | Medium |
| 12 | Rights / licence, licence, permission, credit, fair-use log for EVERY asset | **Required for every asset** |

**Paper cuttings are the most vital asset.** Printed newspaper photos are indispensable, search Google Images extensively for them. Missing videos are acceptable. Missing newspaper photos are not.

## Master inventory format

Every asset is logged in this exact column order:

**Name | Link | Page | Category | Status**

- **Name**, in Bengali, descriptive, details in the name. No `.JPG` / `.PDF` extension in the name column.
- **Link**, the source URL, or the exact source reference if there is no URL.
- **Page**, immediately to the right of Link. The exact page (for print/PDF), minute:second (for video/audio), or location (for a photo/map). Never leave it blank; never write "see PDF".
- **Category**, one of the 12 asset types.
- **Status**, `found`, `downloaded`, `verified`, `needs_permission`, `missing`, or `not_found`.

In the spreadsheet version the inventory is colour-coded by category, header font size 14, body font size 13.

Example names (no extensions):

- `ফেরি দুর্ঘটনা প্রথম আলো প্রথম পাতা ৬ আগস্ট ২০১৪ শোকে কাতর পরিবার`
- `ফেরি দুর্ঘটনা মাওয়া ঘাটে নিখোঁজদের স্বজনদের ভিড়`

## Example, one optional worked example

The core workflow above is fully generic: it works for any topic, with only `{{topic}}`, `{{date_range}}` and `{{language}}` changing. `examples/` contains one optional worked example for a single historical event, so you can see the pattern in practice, it is an example only, not part of the core workflow, and you can swap it for any topic.

See [`examples/pinak-6-example-output.json`](examples/pinak-6-example-output.json) and [`examples/pinak-6-brief.md`](examples/pinak-6-brief.md). Every entry there has a Bengali filename, a source link, an exact page/minute hint, a category, and a rights status.

## Voiceover style

Every film gets a Bengali voiceover script and a Google TTS prompt, in this fixed style:

- **Style:** Vox-style, evidence-driven, grave / investigative.
- **Voice:** Mature deep male voice, Dhaka Bangladeshi Bangla accent.
- **Pace:** 180–190 words per minute.
- **Delivery:** Not a newsreader, not an audiobook.

## Google Drive organisation (reference)

For each film, assets are organised into 4 folders, with Bengali filenames:

1. Newspaper Cuttings
2. Images
3. Videos
4. Research and Documents

## When one tool fails, use another

No single LLM can do everything. This kit includes a tool matrix and a fallback chain for every asset type (see `SKILL.md`):

- **Muse**, good at organised, large-scale web research and inventory building; cannot screenshot a view-only Google Drive viewer or download a view-only file (403).
- **ChatGPT**, good at browser-based browsing, image generation, and code / data work.
- **Claude**, good at long-document reading, careful reasoning, and structured writing.
- **Fallbacks**, Wayback Machine, archive.org, print-to-PDF, browser screenshot, Google Images, Facebook / YouTube search.

**Never stop at one failure.** If one model or one tool cannot get an asset, the workflow says exactly what to try next.

## Licence

MIT, see [`LICENSE`](LICENSE). Free to use, adapt, and share, with attribution to Farhan Habib Faraz / Filebondi.

## Credits

- **Farhan Habib Faraz**, Senior Prompt Engineer, Prompt Team Lead at Powerin AI, Generative AI Trainer, creator of Filebondi.
- Filebondi, the documentary film project this workflow was built for.
