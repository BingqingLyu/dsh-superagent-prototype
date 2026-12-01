---
name: neug-release-marketing
description: Plan release-aligned marketing content for NeuG/CodeGraph — extract new features from a release, design one demo case article per feature (hands-on tutorial optional), then produce multi-platform blog versions directly in the neug-wiki repo and open a PR. Use when the user mentions "release 运营", "新版本运营", "新特性 case", "release 配套文章", "vX.Y 教程", or asks to plan content around a version bump.
---

# NeuG Release Marketing

For content that ships alongside a NeuG / CodeGraph release. Goes from raw release notes → curated feature list → designed case articles (tutorials optional) → blog drafts written **directly in neug-wiki** → PR.

## Inputs

User provides one or more of:
- A release tag / version number (e.g. `neug v0.7.0`, `codegraph 1.2`)
- Path to release notes / CHANGELOG / PR list / commit log
- A repo path to inspect directly

## Directory Convention

All article content is authored **directly in the neug-wiki repo** — no local staging copy, no separate sync/conversion step.

### In neug-wiki (authoring + publishing repo — must follow this exactly)

```
raw/blogs/release-{version}-{slug}/
├── banner_en.png           # English banner (REQUIRED, model-generated, 2350×1000, auto-inserted at top)
├── banner_zh.png           # Chinese banner (optional, same generation pipeline)
├── blog-en.md              # English blog (synced to gs-web Jekyll site)
├── blog-zh-zhihu.md        # 知乎版
├── blog-zh-wechat.md       # 公众号版
├── mother.md               # Original / master copy
├── images_en/              # English images (blog-en.md references these)
└── images_zh/              # Chinese images (Chinese versions reference these)
```

**Image references:**
- `blog-en.md`: `![alt](images_en/filename.png)`
- Chinese versions: `![描述](images_zh/filename.png)`
- The first `# Title` in `blog-en.md` becomes the Jekyll post title
- `banner_en.*` is auto-inserted at top — do NOT reference it in blog-en.md

The only local artifact is the internal marketing plan (`plan.md`, a local working doc — never published).

## Workflow

```
Task Progress:
- [ ] Step 1: Confirm release scope, gather material & prepare neug-wiki branch
- [ ] Step 2: Curate the headline-feature list (with the user)
- [ ] Step 3: Design one case article per headline feature (tutorial optional)
- [ ] Step 4: Write mother articles directly in neug-wiki raw/blogs/{slug}/
- [ ] Step 5: Generate multi-platform versions in the same directory
- [ ] Step 6: Confirm with user, then commit & open PR
```

### Step 1 — Confirm release scope & prepare neug-wiki

Ask the user (or infer from inputs):
- Which repo is releasing? (`neug` / `codegraph` / other)
- Version + release date
- Where are the source materials? (CHANGELOG, GH release notes, internal doc, recent commits)

Read the materials end-to-end before proposing anything.

Then prepare the publishing repo:
- Locate the local checkout of **neug-wiki** (`https://github.com/neug-ai/wiki`); clone it if missing, and pull the latest main
- Create a single working branch `add/release-{version}-{YYYY-MM}` — every topic in this batch will be authored and committed on this branch

### Step 2 — Curate headline features

Not every changelog line deserves a blog. Filter aggressively.

Rank candidate features by **marketing weight**:
1. **User-visible capability** — something a developer can demo in 5 minutes (highest weight)
2. **Performance / scale leap** — concrete numbers (token reduction, query latency, repo size handled)
3. **Ecosystem unlock** — new integration, new language support, new platform
4. **DX improvement** — API simplification, new CLI command
5. **Internal refactor** — usually skip unless it unblocks a public capability

Present a short table to the user and **wait for confirmation** before proceeding:

```
| # | Feature | Type | Why it matters | Demo idea |
|---|---------|------|----------------|-----------|
| 1 | ...     | ...  | ...            | ...       |
```

Only headline features (typically 2–4 per release) get full blogs. Others may be merged into a "what else is new" footer.

### Step 3 — Design case article per feature (tutorial optional)

The default deliverable is **one case article per headline feature**. A tutorial is an optional add-on — propose it only when the feature is hands-on-friendly, and let the user opt in.

#### A. Case article (the "wow") — default, one per feature
- One concrete problem the feature solves
- Real numbers / before-after comparison
- Hooks toward a non-trivial finding (calibrate tone against existing case articles in neug-wiki `raw/blogs/`)
- Goal: make people want to try

#### B. Tutorial (the "how") — OPTIONAL, only on user opt-in
- Minimal reproducible setup (paste-runnable commands)
- 3–7 numbered steps, each with code + expected output
- One "common pitfall" callout per tutorial
- Ends with "next step" pointers (other features, related docs)
- Goal: lower the bar from "want to try" to "successfully tried in 10 minutes"

Use this template for the design doc (local working doc `plan.md`, not published):

```markdown
# Release {version} — Marketing Plan

## Headline features
1. ...

## Per-feature content

### Feature 1: {name}
- **Case article**: neug-wiki `raw/blogs/release-{version}-{slug}/mother.md`
  - Hook: ...
  - Key finding: ...
  - Numbers / data points: ...
- **Tutorial (optional)**: neug-wiki `raw/blogs/release-{version}-{slug}-tutorial/mother.md`
  - Prerequisites: ...
  - Steps: ...
  - Pitfalls: ...
```

### Step 4 — Write mother articles directly in neug-wiki

For each piece, draft the Chinese mother article directly at `raw/blogs/release-{version}-{slug}/mother.md` on the neug-wiki working branch. Generate charts / screenshots straight into that directory's `images_zh/` (Chinese versions reference them) — do NOT stage drafts or images in a separate local repo.

**Case article structure**:
```
# {Hook title — question or claim with a number}

> One-sentence reader-promise

## 背景：{为什么这个问题值得解决}
## {feature name}：{一句话定位}
## 实战：{具体 case 演示}
## 数据：{量化结果}
## 结语 + GitHub 链接
```

**Tutorial structure**:
```
# {做什么} — {耗时 estimate}

## 你将学到 / 前置条件
## Step 1: 安装与初始化
## Step 2: ...
## Step 3: ...
## 验证产物
## 常见问题
## 下一步
```

### Step 5 — Generate multi-platform versions in the same directory

Generate all platform variants into the **same** `raw/blogs/release-{version}-{slug}/` directory:
- `blog-zh-zhihu.md` — ≈ 95–100% of mother; add an opening hook; keep ALL technical depth, code, tables; end with a "**关于 NeuG / CodeGraph**" footer linking https://github.com/alibaba/neug
- `blog-en.md` — translate from the zhihu version (NOT the mother); keep all numbers, tables, code identical; localize 中文-only references; references `images_en/`; same GitHub footer + one-line "Follow our blog for more" CTA
- `blog-zh-wechat.md` — general-audience tone; length flexible (no fixed ratio); avoid long code blocks — short snippets are fine; short paragraphs / bullet lists; `---` dividers between sections; bold each section's conclusion; first image a 封面图 placeholder `![封面图建议：xxx]`; closing "## 关于 NeuG" block with GitHub link; calibrate against published `blog-zh-wechat.md` versions in neug-wiki `raw/blogs/`

Directory rules while generating:
- English images (translated charts / screenshots) go to `images_en/`; Chinese versions keep referencing `images_zh/`
- **Generate the banners with the image model** — no placeholders:
  1. Generate a concept-matched illustration via the image-generation tool (ImageGen), leaving empty space for the headline; do NOT let the model render text
  2. Composite the headline programmatically (PIL) into `banner_en.png` / `banner_zh.png` at **2350×1000**, matching the style of existing banners under neug-wiki `raw/blogs/`
  3. Never reference the banner inside `blog-en.md` (it's auto-inserted)
- Sanity check: `wc -l raw/blogs/release-{version}-{slug}/*.md` — zhihu 0.95×–1.05×, en 0.95×–1.10× of mother; wechat length flexible

Tutorials may skip the 公众号 version when the content is too command-heavy for general audiences — confirm with user first.

### Step 6 — Confirm, commit & open PR

All content already lives in neug-wiki — this step is review + publish, no file copying.

Before committing, **always confirm with the user**:

> "Ready to publish release-{version} marketing batch: {N} case articles (+ {M} optional tutorials) under `raw/blogs/`, each with `banner_en.*` and `images_en/` / `images_zh/`, on branch `add/release-{version}-{YYYY-MM}`. Proceed?"

Wait for explicit yes. Then:

1. Show newly generated images / banners to the user for **visual confirmation** before committing them
2. Commit all topics on the single branch `add/release-{version}-{YYYY-MM}` and push
3. **Pause for user review before opening the PR**
4. Create PR with the **`blog`** label — merge triggers automatic sync to gs-web Jekyll site

## Sequencing Tip

Case articles are the core deliverable — ship them first. If a tutorial was opted in, ship it AFTER its case: the case generates curiosity; the tutorial converts that curiosity into trial. Roughly:
- Day 0 (release): case article #1 on 知乎 + 公众号
- Day 2 (only if opted in): tutorial #1, linked from the case
- Day 5–7: case #2 (then tutorial #2 if opted in)
- After all features shipped: a "what else is new" wrap-up post

## Anti-Patterns

- ❌ Don't blog every changelog line — pick 2–4 headline features
- ❌ Don't force a tutorial for every feature — one case article is the default; tutorials are opt-in
- ❌ Don't write the tutorial before someone can actually run the new release
- ❌ Don't draft in a local staging directory and copy over later — author directly in neug-wiki `raw/blogs/release-{version}-{slug}/`
- ❌ Don't commit / push or open the PR without per-batch user confirmation
- ❌ Don't commit generated images / banners before the user has visually confirmed them
- ❌ Don't ship placeholder banners or let the image model render headline text — model generates the illustration, text is composited programmatically (models mangle text, especially Chinese)
- ❌ Don't merge case + tutorial into one mega-article (kills both)
- ❌ Don't skip the user-confirmation gate at Step 2 — feature curation is the highest-leverage decision
- ❌ Don't use `images/` or `imgs/` in neug-wiki — must be `images_en/` or `images_zh/`
- ❌ Don't forget the `blog` label on the PR (required to trigger gs-web sync)
