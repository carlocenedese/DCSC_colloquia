# DCSC Colloquia — How-To Guide

Everything you need to maintain this site. Each task has two paths:
- **🤖 With Claude Code** — open a terminal in this folder, run `claude`, paste the prompt.
- **✋ Manually in VS Code** — the exact files and steps.

---

## How the site works (30-second version)

```
organizer xlsx (private, never committed)
        │  python3 scripts/extract_talks.py
        ▼
data/talks/*.yaml  (one file per xlsx sheet + all.yaml combined)
        │  hugo (runs automatically on git push, via GitHub Actions)
        ▼
published website
```

- **Source of truth for talk data** = the master xlsx, kept outside this repo: `../../01. Lunch colloquium/01.Organization/Lunch colloquia version_v1_offline.xlsx`. The script reads a working copy of it in `01.Colloquia organization/Lunch colloquia version_v1.xlsx` (private, gitignored). Copy the master over the working copy before every sync; never write to the master from a script (openpyxl drops cached formula values).
- **What the site actually reads** = `data/talks/all.yaml`.
- **Publishing** = `git push` to `main`. GitHub Actions builds and deploys automatically. No manual build step.
- Speaker photos: `static/avatars/<speaker-name-slug>.jpg` (also `.jpeg/.png/.webp`).
- Slides: `static/slides/<talk-id>.pdf` (also `.pptx/.ppt`).
- The pipeline picks both up **by filename convention** — no yaml editing needed.

---

## Add a new talk

### 🤖 With Claude Code

> Add the new talk(s) I just entered in the organizer xlsx to the website:
> run the extraction pipeline, check the output for warnings, and commit.

### ✋ Manually

1. Add the talk as a new row in the master xlsx, then copy it over the working copy:
   ```bash
   cp "../../01. Lunch colloquium/01.Organization/Lunch colloquia version_v1_offline.xlsx" "01.Colloquia organization/Lunch colloquia version_v1.xlsx"
   ```
   The row goes in the sheet for its year (`2026` for in-person, `2026-online` for online). Fill the columns like the existing rows. Only **date + speaker** are strictly required — everything else can stay empty and shows as "coming soon".
2. In a terminal in this folder:
   ```bash
   python3 scripts/extract_talks.py
   ```
3. Read the output. `warn:` lines tell you about unmapped affiliations/roles/tags (see FAQ below).
4. Preview locally (optional): `hugo server -D`, open http://localhost:1313/
5. Publish:
   ```bash
   git add data/ static/ scripts/
   git commit -m "data: add talk <speaker> <date>"
   git push
   ```
   The site updates itself ~1 minute after the push.

---

## Add a new **year** (e.g. the 2027 season)

Nothing to configure. Create a sheet named `2027` (and/or `2027-online`) in the xlsx, add rows, rerun the pipeline. Sheets named `YYYY` or `YYYY-online` are discovered automatically. Rows dated outside the sheet's year (e.g. 2026 rows copied into a new `2027-online` tab) are skipped with a `skip:` line, so copying an old tab as a template is safe.

---

## Add a speaker photo

1. Save the photo as `static/avatars/<speaker-slug>.jpg` — the slug is the speaker's name, lowercase, spaces → dashes. E.g. *Nicolas Lanzetti* → `nicolas-lanzetti.jpg`. Accents are kept (`wendelin-böhmer.jpg`).
2. Rerun `python3 scripts/extract_talks.py` (it links the photo into the yaml).
3. Commit + push.

Talks without a photo show the TU Delft flame logo (`static/images/avatars-generic/`) automatically.

## Add slides to a talk

1. Find the talk's `id` in `data/talks/<year>.yaml` (format: `YYYY-MM-DD-speaker-slug`).
2. Save the file as `static/slides/<talk-id>.pdf`.
3. Rerun the pipeline, commit, push. The "Slides" download chip appears on that card automatically.

## Online talks: the "Join online" link

Paste the full Microsoft Teams invite into the "Teams Link" column of the `YYYY-online` sheet and rerun the pipeline. Only the `https://teams.microsoft.com/...` URL is kept (never the passcode: the URL already admits people). The site shows **Join online (HH:MM CET/CEST)** on the card, in list view and in the detail view, until the end of the day after the talk; it hides itself without a redeploy.

## Add a recording (YouTube link)

Paste the YouTube URL into the "YT Link" column of the talk's row in the xlsx, rerun the pipeline, commit, push. The player embeds automatically in the talk's detail view.

---

## FAQ

### How do I add a new talk?
See [Add a new talk](#add-a-new-talk) above. Short version: row in xlsx → `python3 scripts/extract_talks.py` → commit + push.

### How do I run the data extraction pipeline?
```bash
python3 scripts/extract_talks.py
```
Requires `openpyxl` and `pyyaml` (`pip3 install openpyxl pyyaml` once). Defaults to the xlsx in `01.Colloquia organization/`; another file: `--source path/to/file.xlsx`. Only some sheets: `--sheets 2026,2026-online` (safe — `all.yaml` is always rebuilt from every yaml on disk, so partial runs never lose other years).

### How do I fix missing information (TBD title, abstract, bio…)?
Fill the empty cell in the xlsx, rerun the pipeline, commit, push. **Don't edit the yaml directly for these fields** — the next pipeline run would overwrite your edit. The yaml is generated output; the xlsx is the source.

**Exception:** the `links:` block (scholar / homepage) lives only in the yaml — the pipeline preserves it across runs. Edit it directly in `data/talks/<year>.yaml`:
```yaml
links:
  scholar: https://scholar.google.com/citations?user=...
  homepage: https://their-university-page.example
  verified: true
```
Then rerun the pipeline once (so `all.yaml` picks it up), commit, push.

### How do I update a broken link?
- **Scholar/homepage link in a talk's detail view** → edit the `links:` block in `data/talks/<year>.yaml` (see above), rerun pipeline, commit, push.
- **YouTube link** → fix the URL in the xlsx, rerun pipeline, commit, push.
- **Header/footer/About links** → they're hardcoded in `layouts/index.html`; edit there, commit, push.

### The pipeline printed `warn: no affiliation mapping for '…'`
The xlsx has an affiliation string the script hasn't seen. The site will show the raw string (works, just unpolished). To polish: add an entry to `AFFILIATION_MAP` in `scripts/extract_talks.py`:
```python
"Raw String From Xlsx": ("SHORT", "Full University Name — Department"),
```
Same idea for `warn: no role mapping` → `ROLE_CANON`.

### The pipeline printed `warn: dropping non-canonical tag '…'`
Only 4 research clusters are allowed on the site (Control and Learning / Modeling and System Identification / Optimization / Systems and Signal Analysis). Any other tag in the xlsx is dropped on purpose. If a variant spelling should map to one of the 4, add it to `TAG_CANON` in the script.

### How do I make sure speaker links still work?
Scholar profile IDs and university staff pages aren't permanent — profiles get recreated under new IDs, people change institutions, pages get restructured. There's no automated check for this; it needs a periodic manual pass.

**🤖 With Claude Code:**
> Check every scholar/homepage link in data/talks/*.yaml still resolves and points to the right person, and fix any that are broken.

**✋ Manually:** open each link in `data/talks/<year>.yaml` → `links:` and confirm it 200s and still shows the right name. Fix per [How do I update a broken link?](#how-do-i-update-a-broken-link) above.

### A talk shows the wrong date/speaker or appears twice
The talk `id` is built from date + speaker. If you change either in the xlsx, the id changes — any manually-added `links:` for the old id won't carry over (re-add them), and any slides file named after the old id must be renamed.

### How do I preview the site before publishing?
```bash
hugo server -D
```
Open http://localhost:1313/ — live-reloads as you edit. Ctrl-C to stop.

### How do I publish changes?
```bash
git add data scripts static layouts   # never -A
git commit -m "content: describe the change"   # prefixes: content:, feat:, fix:, refactor:, chore:
git push
```
GitHub Actions builds and deploys automatically (~1 min). Check the Actions tab on GitHub if the site didn't update.

### What must never be committed?
- `01.Colloquia organization/` (the private xlsx) — gitignored.
- `website_asset/` (raw design exports, per-talk staging folders, and speaker contact data such as `past_speakers_emails.txt`) — gitignored, and deliberately kept **outside** `static/` so Hugo can never publish it.
- Teams passcodes and private email addresses. **This repo is public.**

The first two are covered by `.gitignore`; just don't force-add them.

### 🤖 Useful Claude Code prompts
- *"Rerun the talk extraction pipeline and fix any mapping warnings it prints."*
- *"Add scholar and homepage links for speaker X — here they are: …"*
- *"The talk on 2026-05-21 has new slides at ~/Downloads/slides.pdf — attach them."*
- *"Preview the site and check the newest talk renders correctly, then commit and push."*
