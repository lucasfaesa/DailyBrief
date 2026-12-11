---
title: Pipeline & Prompt Architecture
type: architecture
updated_at: 2026-10-11
---

# Architecture — Pipeline (`src/pipeline.py`)

## Responsibility

Extract article content, classify items via LLM prompts, assign relevance scores (1–5), and generate structured summaries and comment sentiment breakdowns for top items.

## Entry Point

```python
process_items(items: list[dict], cfg: dict, router: LLMRouter) -> list[dict]
```

Enriches items in-place and returns the list.

## Processing Steps

1. Extracts body text for every item using `extract_text()`, 8 sites in parallel (`ThreadPoolExecutor`).
2. Sends items in batches of `batch_size` (default 10, `batch_text_chars` of text each) to `BATCH_PROMPT`:
   - Returns JSON: `{"items": [{"id", "theme", "relevance", "short_summary", "summary"}]}`; results are matched back by `id`.
   - `THEME_GUIDE` defines each theme strictly (e.g. `national_politics` = Brazilian politics only; celebrities/sports/weather go to `others`).
   - `summary` is stored as `article_summary` for every classified item.
   - Missing/invalid result → fallback to `category_hint`, title snippet, relevance 2.
3. Up to `max_high_relevance` items with `relevance >= relevance_threshold` and comments get `comments_summary` via `COMMENTS_PROMPT`.
4. Items with `relevance < min_relevance` (default 2: trivial/clickbait) are dropped. The prompt forces relevance 1 for gossip (celebrity lives, reality shows, telenovelas), for contests outside ES or with only profession-specific roles (teaching, healthcare, law, drivers…), for institutional news that is not a contest opportunity, and for low-effort Reddit posts (memes, "does your X do this?"-style questions, complaints with no real info).
5. **Same-story dedup** (`_drop_duplicates`, runs last, after the concursos guard and relevance drop): one `DEDUP_PROMPT` call with `id | theme | short_summary` of every kept item returns groups of ids covering the same story (different outlets or EN/PT pairs; `short_summary` is always Portuguese so languages line up). Per group the item with the highest relevance (then full summary, then comments) is kept. Invalid/failed LLM answer → dedup skipped. URL/exact-title dedup still happens earlier in `collect.deduplicate()`.
6. **Theme cap** (`_cap_per_theme`, after dedup): keeps at most `max_items_per_theme` (default/config: 10) per theme, or `theme_caps[theme]` when set, ranked by relevance then newest `published`. Applied after the LLM, so it trims the page, not LLM usage.
7. **Deterministic `concursos` guard** (`_is_eligible_concurso`): after LLM classification, any item in the `concursos` theme that is not an actual application opportunity or has no eligible-role keyword is forced to relevance 1 and dropped. It requires BOTH an opportunity keyword (`concurso`, `edital`, `seletivo`, `inscrições`, `vagas`, `oportunidade`, `contratação`, `cadastro de reserva`, `chamada pública`) AND an eligible role: IT terms (word-boundary regex for short tokens like `\bti\b`, `\binformática\b`; substring for phrases like "tecnologia da informação", "analista de sistemas") or generic-role terms ("nível médio", "nível superior", "bancário", "Banestes", "administrativo"). This keeps institutional news from public-body feeds (e.g. "pesquisa de satisfação de TI", certifications) out even when it mentions an IT role. Hard safety net in case the LLM ignores the drop instruction; the LLM prompt is the primary filter.

## Prompt Schemas

- Prompts are in English; all summaries are written in Brazilian Portuguese.
- **Batch**: theme, relevance 1–5, one-sentence summary (<= 140 chars), 3–5 sentence summary.
- **Comments Summary**: 2–4 sentences characterizing community consensus and debate, explicitly framed as user opinions.

Batching keeps a run at roughly `items / batch_size` + `max_high_relevance` LLM calls, within free-tier quotas.

Self-check: `python src/test_pipeline.py`.

## Supported Themes (`ALLOWED_THEMES`)

`national_politics`, `international_politics`, `technology`, `ai`, `concursos`, `gaming`, `steamdeck`, `game_dev`, `custom_engines`, `crypto`, `science`, `economy`, `others`

- `concursos`: public contests (concursos públicos) and selective processes (PSS/DT) located in Espírito Santo (ES), filtered for IT (TI/TIC) or generic nível médio / nível superior roles (e.g. técnico bancário, administrativo, cadastro de reserva). Only actual application opportunities (edital, open registrations, announced vacancies) qualify; institutional news from public bodies (surveys, certifications, awards, events, appointments) is not a concurso. Out-of-state contests and contests with only profession-specific roles receive relevance 1 (dropped).
- `steamdeck`: Steam Deck hardware, SteamOS, Proton/Linux compatibility, games on the Deck (feeds: Valve Steam Deck news, Boiling Steam, GamingOnLinux).
- `gaming` is the player's side (releases, reviews); `game_dev` is development and the industry as a business (layoffs, closures, funding, engines).
- Themes `anime`, `movies` (films & TV), `judo` and `bjj` were retired: their sources were removed from `config.yaml`; archived items fall into `others` in the site.

See related docs: [[architecture/llm]] and [[architecture/extract]].
