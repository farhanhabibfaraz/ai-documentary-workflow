# Changelog

All notable changes to the AI Documentary Workflow Master Kit will be documented in this file.

## [1.0.0] - 2026-12-01

### Added

- Initial release of the AI Documentary Workflow Master Kit.
- `SKILL.md` — master skill file (model-agnostic, phases 0–7, tool matrix, fallbacks, self-check).
- `PROMPT.md` — one copy-paste universal prompt for any LLM.
- `workflow.json` — the whole workflow as structured data (version 1.0.0).
- `schema.json` — JSON Schema for the film brief and every inventory entry.
- `llms.txt` — plain-text summary for LLM agents.
- `assets/asset-taxonomy.json` — all 12 asset types with search queries, sources, capture methods, filename patterns, and rights requirements.
- `prompts/01-newspaper-cuttings.md` through `prompts/12-rights-licence.md` — one full prompt per asset type, in the fixed order Role → Task → Context → Constraints → Output Contract → Examples → Self-check.
- `examples/pinak-6-example-output.json` — one optional worked example inventory (10 entries, 7 categories), with exact page/minute hints.
- `examples/pinak-6-brief.md` — one optional worked example brief.
- `README.md` — landing page, 60-second quick start, file map, honest reproducibility note.
- `LICENSE` — MIT, copyright Farhan Habib Faraz.
- Honest reproducibility rule: no promise of word-for-word identical output; promise of same steps, same structure, same schema, same quality bar, same checks.
- Fixed variables: only `{{topic}}`, `{{date_range}}`, `{{language}}` change per film.
- Master inventory format: Name | Link | Page | Category | Status, Bengali filenames without extensions, exact page/minute hints.
- Bengali voiceover spec: Vox-style, evidence-driven, mature deep male voice, Dhaka Bangladeshi Bangla, grave/investigative, 180–190 WPM, no newsreader/audiobook delivery.
- Google Drive organisation: 4 folders per film (Newspaper Cuttings, Images, Videos, Research and Documents).
- Tool matrix and fallback chains for Muse, ChatGPT, and Claude, including Wayback Machine, archive.org, print-to-PDF, and browser screenshots.
