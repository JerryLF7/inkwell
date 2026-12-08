---
name: inkwell
slug: inkwell
version: 1.2.0
description: Generate and push content to Zectrix e-ink displays via Pillow canvas and REST API.
metadata:
  hermes:
    tags: [zectrix, eink, epaper, display, canvas]
    category: creative
---

# Inkwell — Zectrix 墨水屏推送

## When to Use

- Push text, images, or structured content to a Zectrix e-ink device
- Generate 1-bit PNG layouts with Chinese text support
- Query device list, manage todos, or check display pages

## Device

| Property | Value |
|----------|-------|
| Resolution | 400 × 300 |
| MAC | `20:6E:F1:B5:9E:0C` |
| Model | zectrix-s3-epaper-4.2 |

## Quick Start

```python
from dotenv import load_dotenv; load_dotenv()
from inkwell import ZectrixClient
from inkwell.canvas import render_centered_text
import os

client = ZectrixClient(os.environ["ZECTRIX_API_KEY"])
img = render_centered_text("Hello 世界", font_size=28)
client.display.push_image(
    "20:6E:F1:B5:9E:0C",
    images=[("image.png", img)],
    dither=True,
    page_id=1,
)
```

CLI:
```bash
inkwell devices list
inkwell display text 20:6E:F1:B5:9E:0C "Hello" --page 1
```

## Core Rules

1. **Always `dither=True`** — without it screen may stay blank
2. **`.env` auto-load**: CLI calls `load_dotenv()`. In Python scripts, add `from dotenv import load_dotenv; load_dotenv()` first.
3. **Canvas returns `bytes`** (PNG), not PIL Image — pass directly to `push_image`
4. **CJK fonts**: `fonts-noto-cjk` → `fonts-wqy-zenhei` → PIL default
5. **Emoji**: Use `Symbola_hint.ttf`, not `NotoColorEmoji` (PIL rejects it)
6. **Hermes venv**: inkwell is installed in `~/.hermes/hermes-agent/venv/`. If module not found:
   ```bash
   ~/.hermes/hermes-agent/venv/bin/pip3 install -e ~/Coding/inkwell
   ```

## References

| Topic | File |
|-------|------|
| Canvas API (render functions, custom layouts) | `references/canvas.md` |
| Client API (devices, todos, display) | `references/api.md` |
| Setup guide (install, fonts, verify) | `references/setup.md` |
| Token Dashboard (daily + weekly) | `scripts/token_dashboard.py` |
| Token dashboard run history | `references/run-log.md` |

## Built-in Dashboards

### Token Dashboard (`token_dashboard.py`)

Queries Hermes `state.db` (`sessions` table) for daily LLM token usage and renders a bar-chart dashboard on page 1. Also supports weekly aggregation on page 2.

```bash
# Push today's stats (page 1)
./scripts/token_dashboard.py

# Push yesterday's stats (page 1)
./scripts/token_dashboard.py --yesterday

# Push weekly summary (page 2)
./scripts/token_dashboard.py --weekly

# Preview without pushing
./scripts/token_dashboard.py --dry-run
./scripts/token_dashboard.py --weekly --dry-run
```

- **Data source**: `~/.hermes/state.db` → `sessions` table (`input_tokens`, `output_tokens`, `cache_read_tokens`, `started_at`, `model`)
- **History log**: `~/.hermes/token_history.json` — daily aggregated stats written on every run. Weekly mode reads this file (not state.db) to aggregate last 7 days.
- **Cron**: 
  - Daily: hourly via `cronjob` (job_id: `07ec9810f6b1`), pushes to e-ink **page 1**
  - Weekly: hourly via `cronjob` (job_id: `5e5221cc36b1`), pushes to e-ink **page 2**
- **Fonts**: NotoSansCJK (labels) + LiberationMono (numbers), no emoji (1-bit clean)
- **Push time**: header includes the render/push time in 24-hour `HH:MM` format (e.g. `04/28 20:55`). Keep this compact so it fits the 400px width.
- **Testing**: `pytest` may not be on PATH; run tests with Hermes venv: `/home/jerry/.hermes/hermes-agent/venv/bin/python -m pytest -q skill/scripts/tests/` from the inkwell project directory.
- **Pitfall — NULL model**: sessions rows with `model IS NULL` can sneak in despite `COALESCE` on token columns (SQL `GROUP BY` includes NULL as a group). The rendering code guards with `(r["model"] or "(unknown)")` and `(r["input_tok"] or 0)` throughout.
- **Pitfall — weekly data gaps**: `aggregate_weekly()` only sums days present in `token_history.json`. If a day is missing (e.g. cron was down), the weekly total is understated. No interpolation is performed.
- **Pitfall - weekly drift**: weekly mode calls `refresh_week_history()` first, re-deriving every day of the window from live `state.db` so page 2 never lags page 1. It writes history only, never pushes page 1. Pass `--no-refresh` to skip. If live totals are *lower* than recorded history (older session logs rotated away), the recorded value is kept.
- **Refresh window = last Sunday..today** (`_refresh_days()`): the window deliberately starts one day *before* this week's Monday. The daily cron only re-records the current day, so the previous week's final day (Sunday) stops being refreshed the moment the week rolls over and any session that kept accruing tokens after its last flush stays permanently understated. Including that Sunday in the window repairs the closed week automatically on every weekly run - do not hand-patch history for it.
- **Pitfall - aggregate_weekly row schema**: `aggregate_weekly(history, end_date)` returns `(rows, start, end)` where each row is a PER-MODEL dict keyed `input_tok`/`output_tok`/`cache_read`/`sessions` - NOT the `token_history.json` entry schema (`total_tokens`/`input_tokens`/`output_tokens`). Summing a row with `r["total_tokens"]` raises KeyError. Dashboard totals are **in+out only** (`cache_read` is excluded), so verify with `sum(r["input_tok"]+r["output_tok"])`.
- **Pitfall - cron lifecycle guard blocks direct state.db access**: a verification command that calls `sqlite3.connect("/home/jerry/.hermes/state.db")` is BLOCKED in a cron run - "the lifecycle guard could not scan this command or referenced script: /home/jerry/.hermes/state.db is a SQLite database open in this gateway process". Never touch state.db directly from a cron-run command: use the module own helpers instead (`td.query_daily_stats(day)`, `td.query_claude_code_stats(day)`, `td.merge_rows(...)`, `td._refresh_days(now)`), which open it internally from the already-scanned script file. The same guard trips on plain heredocs (`python3 - <<PY`) in cron context - write the script to a file first (`python3 -c "open(path,\"w\").write(code)"`) and then run that file.
- **Pitfall - pixel-template diff needs the TRUE origin and a region-scoped box**: the template-diff ground-truth method only works if the candidate string is drawn at the EXACT layout origin and compared ONLY inside a tight region box around that text. Guessing the origin and diffing the whole 400x300 image produces nonsense - every candidate comes back ~3800-4200 px different because the rest of the dashboard counts as a difference (seen 2026-12-08 01:35, first attempt). Correct recipe: replicate the layout math to derive the origins (MARGIN=12; model-number origin=(354.375,52); TOTAL-number origin=(352.0,90); footer origin=(12,114); detail origin=(301.25,114)), draw the candidate with the SAME font (`td.get_font(11)` / `td.get_mono(14)` / `td.get_mono(15)`), and diff only pixels inside a box around that text. Result is decisive: correct candidate -> diff=0, wrong digit -> diff=13-54, single-space footer variant -> diff=190. Keep the full-image differential as a negative control (perturb a value, confirm the whole-image diff reacts).
- **Pitfall - vision OCR can misread digits even at 12x on tight crops**: the documented 4x whole-frame misread is not the only failure mode. On 2026-12-08 a 12x tight crop of the footer-left region was read as "43 sessions" while an 8x crop of the SAME image read "48 sessions" - two contradictory reads of one image (the render was correct at 48). High zoom on a tight region is NOT automatically safer than a wider band. **When vision disagrees with the pushed numbers, stop trusting vision and use pixel ground truth**: (1) pixel-template diff - re-render the candidate string with the SAME font at the same origin and compare pixel signatures (exact candidate -> diff=0, wrong candidate -> diff>0; note the double space in "48 sessions  |  1 models" is load-bearing, single space -> diff=184); (2) full-image differential - `render_weekly_dashboard(rows, start, end)` must reproduce the pushed PNG byte-identically (diff=0), plus negative controls (perturb a value, confirm the pixel diff reacts). Both are deterministic and need no model.
- **Pitfall - vision OCR misread on low-zoom read-back**: a 4x whole-frame LANCZOS upscale of the 400x300 dashboard can make the vision model misread a leading digit in the small footer text (seen 2026-12-07: 'in 887K' was read as 'in 287K'). The render was correct. When a vision read-back disagrees with the pushed numbers, re-check with a TIGHT 6x crop of just that region before suspecting a rendering bug.
- **Pitfall - transient push 500**: `push_to_device()` can return `{'code': 500, 'msg': '图片转换失败，请稍后重试'}` from the Zectrix cloud for a valid PNG (server-side conversion hiccup, not a rendering bug). The script exits 1. **Retry the push** (a few seconds later) before assuming the image is broken - a sibling push of the same image usually succeeds at the same moment. Observed 2026-12-07 11:57 on the daily (page 1) push; the retry returned code=0.
- **Note - weekly header has NO push timestamp**: `render_weekly_dashboard()` draws only the title + date range in the header; the `HH:MM` stamp is a daily-render feature only. A vision read-back of the weekly top crop reporting "push timestamp: not visible" is EXPECTED, not a rendering bug - do not chase it.
- **Note - fmt_tokens has 3 bands**: `fmt_tokens()` returns `X.YM` at >=1M, `XXXK` at >=1K, else the raw number. The weekly TOTAL label crossed into the `1.0M` band on 2026-12-07 - the 4-char label still fits the number column (x 245..400) without clipping, but re-check the render if the total ever reaches 9.95M+ (rounding edge) or if a 2-digit M label appears.
- **Pitfall - `--dry-run` is NOT read-only**: weekly mode calls `refresh_week_history()` BEFORE the dry-run branch, so `--weekly --dry-run` REWRITES `token_history.json` from live data but never pushes. That silently desyncs disk from the display (seen 2026-12-07 15:05: dry-run advanced 12-07 to 1,231,476 while page 2 still showed 1,224,217 -> forced a re-push). Never use `--weekly --dry-run` as a verification step; render in-process via `render_weekly_dashboard(rows, start, end)` instead, or always finish with a real `--weekly` push. The read-only variant is `--weekly --dry-run --no-refresh`.
- **Tooling - numpy is not installed**: the hermes venv has no `numpy`, so pixel-count checks on the rendered 400x300 image must use pure PIL (`img.convert('L').load()` + a nested loop counting `px[x,y] < 128`). A numpy-based check raises `ModuleNotFoundError`. Do not pip-install numpy for this - the pure-PIL loop over 120K pixels is fast enough.
- **Pitfall - model-row template-diff region must exclude the y=80 divider rule**: the pixel x-split bands (header 0-45, model row 45-82, TOTAL 82-112) are convenient for counting ink, but the y=80 band INCLUDES the second full-width divider rule (377 dark px on that single row). Using the x=245..400 slice of the y=45..82 band as the model-row NUMBER template-diff region gives every candidate a nonzero baseline (seen 2026-12-08 02:38: best candidate '2.3M' diff=144) because 144 rule pixels are counted as text differences. FIX: use region (245,45,400,78) for the model-row number - stop above the rule. With that box '2.3M' diff=0, '2.2M'=13, '2.4M'=29, '2.1M'=29, '1.9M'=40. The TOTAL-number region (245,82,400,112) already starts below the rule and needs no adjustment.
- **Pitfall - verification scripts must NEVER call refresh_week_history()**: any verifier that calls `td.refresh_week_history(now)` (or `record_daily_log()`) REWRITES `token_history.json` from live state.db, which manufactures a phantom drift against the display even though no real race occurred (seen 2026-12-08 03:41: a verify step advanced 12-08 from 364,756 to 377,767 while the device still showed the older push, and the from-disk re-sum reported 2,428,917 vs the pushed 2,415,906 - a 13,011 tok drift caused by the verifier itself). Verification must be strictly READ-ONLY: only `aggregate_weekly(history, end_date)` + `render_weekly_dashboard(rows, start, end)` on already-loaded data, plus `td.query_daily_stats(day)`/`td.query_claude_code_stats(day)` for the per-day live diff. If history was already mutated, the fix is a RE-PUSH (`--weekly` again), never a hand-patch of the history file. Signature of a verifier-induced drift: it appears in the TODAY row only and equals live-minus-pushed.
- **Pitfall - negative-control perturbations must change a rendered GLYPH**: the documented "perturb a value" control (input +100k) can produce ZERO pixel change on a single-model weekly dashboard, producing a false "method does not react" conclusion. Three reasons: (1) `fmt_tokens()` renders the TOTAL in the `X.YM` band, so 2,439,220 and 2,440,220 BOTH render as "2.4M"; (2) the detail line is banded too (in 1.9M / out 538K); (3) the model bar is always 100% filled because with a single model it IS the max_total, so `bar_width() == bar_area_w` regardless of the value. Use a perturbation that changes the RENDERED STRING instead: input +500K ("2.4M" -> "2.9M"), output +5000 ("538K" -> "543K"), or sessions +1 (footer text). Confirm each of those changes the bytes, and always judge the control on the rendered output, not on the underlying number.
- **Pitfall - vision on an EMPTY crop band fabricates a plausible dashboard**: always compute the pushed PNG's ink profile FIRST (row-by-row dark<128 counts) and crop only bands that actually contain ink - never guess band offsets from the daily layout or a previous run. On 2026-12-08 a footer crop at y=215..265 of the 400x300 weekly image (which has NO ink below y=140) made MiniMax answer "16 sessions - 4 models / in: 14.42% / out: 13.79%" - a wholly hallucinated footer. The real footer band is y=110..134 and reads "68 sessions  |  1 models". A vision string that disagrees with pixel ground truth on a mis-cropped band is a crop bug, not an OCR disagreement - re-crop and re-read before concluding.
- **Pitfall - the weekly date-range label is RIGHT-ALIGNED, so its template origin must be computed**: `render_weekly_dashboard()` draws the date at `(W - MARGIN - date_w, MARGIN + 4)` - e.g. (294.359375, 16) for "12-07 ~ 12-08" (w=93.640625). Drawing a candidate at a guessed LEFT origin produces a uniform nonzero diff for EVERY candidate INCLUDING the correct one, which looks like "the date is unreadable" when in fact the origin is simply wrong. Compute the origin with `draw.textlength(label, font=td.get_mono(12))` first; a uniform diff across all candidates = wrong origin, not wrong text.
- **Technique - capture the EXACT pushed PNG bytes without the dry-run trap**: the Zectrix API has NO image read-back (the client exposes only `push_image` / `push_text` / `push_structured_text` / `delete_page`), so pixel ground truth needs a byte-identical copy of what was pushed. Do NOT use `--weekly --dry-run` for that (it mutates history without pushing). Instead run an IN-PROCESS script that mirrors `main()` exactly: `td.refresh_week_history(target)` -> `td.load_history()` -> `td.aggregate_weekly(history, target)` -> `td.render_weekly_dashboard(rows, s, e)` -> write those bytes to `wk_pushed.png` -> `td.push_to_device(png, page_id=td.PAGE_WEEKLY)`. The saved PNG is byte-identical to the pushed image BY CONSTRUCTION, and because the push happens in the same script, disk and display stay in sync - no drift, no desync, no phantom-drift risk. Verified 2026-12-08 04:44.
- **Pitfall - cron phase race**: daily (page 1) and weekly (page 2) both run every 60m on independent timers. If weekly runs first, page 2 would lag until the next daily run; `refresh_week_history()` closes that gap. Verify after pushing by recomputing `aggregate_weekly(history, end_date)` from `~/.hermes/token_history.json` and confirming it matches the pushed totals exactly. The detector is the from-disk `aggregate_weekly()` re-sum, NOT the script's stdout - the stdout looks fine even when page 2 is behind page 1. On 2026-12-07 14:03 the daily cron wrote history at 14:01:05, after the weekly run had read live data at 14:00:06, leaving page 2 22,417 tokens behind; a re-push fixed it. When the daily and weekly crons are dispatched in the same minute, expect to re-push the weekly afterwards.
- **Pitfall - template-diff canvas must be mode "1" and the origin must be computed PER CANDIDATE**: two silent defects that make EVERY candidate (including the correct one) return a nonzero diff. (1) Draw the candidate on `Image.new("1", (W, H), 1)` (NOT mode "L") and compare `im.convert("L")` pixels against the pushed L image with a not-equal test - an 8-bit canvas anti-aliases the glyph edges and thresholds differently from the 1-bit pushed PNG. (2) Compute the origin per candidate as `W - MARGIN - draw.textlength(cand, font)`; a right-aligned string whose digits differ in width shifts its own x, so a hardcoded origin from a previous run is wrong whenever the value changed. A uniform nonzero diff across ALL candidates = wrong canvas mode or wrong origin, never wrong text. With both fixed the correct candidate diffs to 0 in every region (date/model-number/TOTAL-number/footer-left/detail-right) while wrong candidates range 3..184.
- **Pitfall - template-diff LEFT-ALIGNED regions need origin_x = MARGIN (12)**: the documented template-diff recipe only covers the RIGHT-ALIGNED strings (date / model-number / TOTAL-number / detail-right are all drawn at `W - MARGIN - textlength(...)`, so they must compute their own x and IGNORE any origin_x argument). The two LEFT-ALIGNED regions - model-name at x=12 and footer-left at x=12 - need `origin_x = MARGIN` passed EXPLICITLY. A shared `origin_x=0` default shifts both 12px left of the truth and yields a UNIFORM NONZERO diff across every candidate with NO zero among them (measured 2026-12-08 19:39: model-name 317/311/316, footer-left 348/345/347), i.e. the same symptom the diagnostic table blames on wrong origin_x OR wrong canvas mode OR wrong font. **Signature: a uniform NONZERO diff on ONLY the left-aligned regions while the right-aligned ones are green = a shared origin_x default applied to left-aligned text.** Fix: pass origin_x=MARGIN for left-aligned regions and let right-aligned regions compute their own. Also keep (font, origin_x, origin_y, right_aligned) as SEPARATE fields in the per-region CASES table - merging origin_x and origin_y into one slot draws every candidate at the date row y=16 and returns -1 (empty bbox intersection) for all regions; the -1 / empty-intersection guard catches that, but keeping the axes separate makes it impossible to cross them.

- **Pitfall - a template-diff candidate drawn at the WRONG origin_y scores diff=0 for EVERY candidate**: the template-diff method needs BOTH the origin_x (right-aligned strings) and the origin_y (the region's vertical band) to match the render layout. If the candidate is drawn at the right x but the wrong y, its ink bbox falls OUTSIDE the region, the intersection is empty, and a naive counter returns diff=0 for the correct candidate AND for every wrong one - which looks like "the method cannot distinguish these strings" rather than "the candidate is not where I think it is". Seen 2026-12-08 09:58: the model-number (y=52), TOTAL-number (y=90) and detail-right (y=114) regions all returned diff=0 for 3.1M/2.9M/3.0M/2.8M alike. Fix: pass the region-specific origin_y explicitly - date=(right-aligned,16), model-number=52, TOTAL-number=90, footer=114 - and ASSERT the candidate ink bbox actually intersects the region before trusting a diff (raise or return -1 on an empty intersection). Diagnostic table: a uniform NONZERO diff across all candidates = wrong origin_x (or wrong canvas mode); a uniform ZERO diff = candidate drawn outside the region (wrong origin_y); a spread with exactly ONE zero = a real, trustworthy result. With the corrected origins the correct candidate diffs to 0 in every region while wrong candidates range 3..173.
- **Pitfall - mode-"1" images report WHITE as 1, not 255 - compare INK-NESS, not raw pixel values**: a raw `getpixel()` equality test between the pushed PNG (loaded, mode "1" -> white reads back as 255) and an in-memory candidate canvas (`Image.new("1", (W,H), 1)` -> white reads back as 1) reports a mismatch on EVERY background pixel, so even byte-perfect correct candidates come back with a huge diff (seen 2026-12-08 07:53: date=590, model-number=201, TOTAL=242, footer=1148, detail=490 for five CORRECT candidates whose ASCII art was character-identical to the pushed image). Fix: compare ink-ness - `1 if im.getpixel((x,y))==0 else 0` - never the raw value; ink is 0 in BOTH domains, so this is domain-agnostic. Also restrict the diff to the CANDIDATE's own ink bbox (computed from the candidate canvas) so unrelated page content cannot inflate the count. With ink-ness comparison + per-candidate origin + candidate-bbox scoping: correct candidates diff=0 in every region, wrong candidates 7..36. The mode-"1" canvas and per-candidate origin are necessary but NOT sufficient - the value-domain mismatch is a separate defect.
- **Pitfall - the template-diff FONT is per-region, and a wrong font looks exactly like a wrong origin**: a uniform NONZERO diff across all candidates has THREE causes - wrong canvas mode, wrong origin_x, or wrong FONT - and all three are indistinguishable from the diff numbers alone. The weekly render uses SIX different font objects: date=`get_mono(12)`, model-name=`get_font(14)`, model-number=`get_mono(14)`, TOTAL-label=`get_font(15)`, TOTAL-number=`get_mono(15)`, footer+detail=`get_font(11)` (note the detail line uses the SANS font `f_small`, not a mono font). Seen 2026-12-08 16:2x: drawing the TOTAL number with `get_mono(14)` and the detail line with `get_mono(12)` returned diff=43/40/47 for 3.8M/3.7M/3.9M and diff=180/178/180 for the detail candidates - no zero anywhere, which reads as "the text is wrong" when the render was perfectly correct. Fix: copy the font objects straight out of `render_weekly_dashboard()` rather than guessing from the neighbouring region, and read the render source when a region gives no zero. After using the right fonts the same regions returned TOTAL 3.8M diff=0 (3.7M=8, 3.9M=11, 3.6M=10) and detail-right "in 2.9M  out 906K" diff=0 (905K=3, in 2.8M=8, 916K=8). Diagnostic table (all three uniform-diff causes produce a nonzero spread): a uniform NONZERO diff = wrong canvas mode OR wrong origin_x OR wrong font; a uniform ZERO diff = candidate drawn outside the region (wrong origin_y); a spread with exactly ONE zero = a real, trustworthy result.
- **Pitfall - the device pages-API readback needs the header `X-API-Key`, NOT `Authorization: Bearer`**: the auth form follows `src/inkwell/client.py`, which sets `headers={"X-API-Key": self.api_key}`. Using `Authorization: Bearer <key>` returns **HTTP 401** and the response body has no `data` key (iterating it raises `TypeError: NoneType object is not iterable`). Correct call: `httpx.get(f"{base}/devices/{MAC}/display/pages", headers={"X-API-Key": key}, timeout=30)` -> HTTP 200 with `data` = list of pages. Hit 2026-12-08 17:31 on the first readback attempt; the existing readback note in this file documents the base64 DATA-URI decoding but not the auth header.
- **Pitfall - live rows and history rows use DIFFERENT token field names**: the past-day drift check sums LIVE rows from `td.query_daily_stats(day)` / `td.query_claude_code_stats(day)` (via `merge_rows`), whose keys are `input_tok` / `output_tok` / `sessions` / `cache_read`. The HISTORY entries in `token_history.json` use `total_tokens` / `input_tokens` / `output_tokens` at the top level and `input` / `output` / `sessions` inside the per-model dicts. Summing live rows with `r['input']`/`r['output']` silently yields `live_total = 0`, which looks exactly like catastrophic data loss (2026-12-08 18:36: 12-07 reported drift `-2,051,150`, 12-06 `-2,301,526`) and would wrongly trigger a past-day re-flush. Always sum live rows as `sum((r['input_tok'] or 0) + (r['output_tok'] or 0) for r in rows)` - exactly as `refresh_week_history()` does - and compare against `history[date_key]['total_tokens']` / `['sessions']`.
- **Technique - the pages API returns a base64 DATA-URI thumbnail, so the device CAN be read back**: `GET /devices/{MAC}/display/pages` returns each page with a `thumbnail` field that is a `data:image/png;base64,...` URI (NOT a URL - passing it straight to httpx raises `UnsupportedProtocol`). Decode it with `base64.b64decode(thumb.split(",", 1)[1])` and save the PNG. This gives an INDEPENDENT device-side readback of what the e-ink actually shows, complementing the local PNG (which is only what we PUSHED). Verified 2026-12-08 16:2x: page 2 thumbnail read Weekly Token / 12-07 ~ 12-08 / MiniMax-M3 3.8M / TOTAL 3.8M / 78 sessions | 1 models / in 2.9M out 906K - matching the pushed render exactly, while page 1 still showed the daily board, confirming the two pages are isolated. The `updatedAt`/`createdAt` fields are STALE (page1 2026-04-23, page2 2026-05-13 while pushes happen hourly) and do NOT reflect push time - the thumbnail CONTENT is the only reliable signal.
- **Pitfall - the template-diff candidate bbox must use == 0 on the mode-1 canvas, not < 128**: the candidate-bbox scoping (restrict the diff to the ink the CANDIDATE actually drew) depends on computing that bbox from the in-memory `Image.new("1", (W, H), 1)` canvas. In mode "1" the WHITE background reads back as **1, not 255**, so a `< 128` ink test classifies the ENTIRE canvas as ink, the bbox degenerates to the whole 400x300 image, and every candidate gets scored over the full region instead of just its own glyphs. Symptom seen 2026-12-08 22:51: all four date candidates scored 0 (the region-wide background masked every glyph difference) AND all three model-name candidates scored ~1700 (the whole region was compared as candidate ink) - a "MULTIPLE zeros" / "huge uniform nonzero" signature on a region whose render was known good. Fix: compute the candidate ink bbox with `p[x,y] == 0` on the mode-1 canvas (ink is 0 in that domain) and keep `< 128` ONLY for the device thumbnail (a loaded PNG, where white is 255). With that, every region returns exactly one zero and wrong candidates range 7..179. Diagnostic: MULTIPLE zeros in one region, or a uniform nonzero in the thousands, means the ink test is wrong - NOT that the text is wrong.
