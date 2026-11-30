# AGENTS.md — web/ (IIIBC website)

Operating contract for any AI agent (or human) that edits the IIIBC website.
Goal: every page says the same thing, in the same voice, with the same look.
Root rules in `../AGENTS.md` still apply. The agentic reference stack does not:
this is a static site with no build step.

## 1. Sources of truth (in precedence order)

When two sources disagree, the higher one wins. Fix the lower one; never "split the difference".

| # | Source | Owns |
|---|---|---|
| 1 | `../planning/iiibc.md` | Business facts: offers, tiers, prices, durations, segments, programs, dates |
| 2 | `../idea/vision-mission.md` + `iiibc.md` §3 | Vision and mission wording |
| 3 | `../design/guides.md` §0 (Brand Reference Card v3) | Brand name forms, tagline, pillars |
| 3a | `../design/language-guide.md` | Tone, structure, grammar, mechanics, vocabulary, forbidden words (all content) |
| 4 | `../design/guides.md` §1–14 | Visual system, components, accessibility, imagery |
| 5 | `styles.css` `:root` | Implemented design tokens. Use these, don't re-declare them |
| 6 | Source markdown (see §5) | Content of training modules, assessments, reports |

`README.md`, `SITE-MAP.md`, `WEBSITE-UPDATES.md`, `SECTIONS-ADDED.md`, and
`CONTENT-UPDATE-JUNE-2026.md` are **historical change logs, not specs**. Several of
them describe anchors and files that no longer exist (`#mission`, `#partnerships`,
`#learning-hub`, `digest-2026-06-04.html`). Don't treat them as current. Check the HTML.

## 2. Vision: what every page must reinforce

- **Vision:** Filter the noise of AI and focus on the real competitiveness and productivity of humanity.
- **Mission:** Provide structured AI strategy components and success kits for different use cases, and promote best practices that optimize human-AI collaboration.
- **Thesis:** Beyond Cognition = the disciplined design of how humans and machines decide together.
- **Stance:** practitioners who have been inside the systems. We deliver operating components, not slide decks. Risk comes first, not after.
- **Audiences (two beachheads):**
  1. Technology-driven businesses, $10M–$100M revenue, Series B–D (CTO / CAIO / CEO).
  2. Washington DC non-profits, trade associations, think tanks, and lobbying firms. The entry angle here is **risk and compliance** (LDA, FARA, donor confidentiality), not innovation.
- **One primary action site-wide:** book the 30-minute AI Strategy Diagnostic (`#diagnostic` → `https://cal.com/iii-bc-zwbptm`). Each page has one primary CTA (guides §7.1).
  - **Don't lead with "free".** Since November 28, 2026, buttons, labels, and headings call it "the diagnostic" or "AI Strategy Diagnostic" ("Book the diagnostic"). Competitors use free calls to win build contracts, and "free" makes ours read like a sales call.
  - State the no-charge terms once, in the booking card's fine print on `index.html`.
  - The free online self-assessments are a separate offer and may say "free".

Before adding a section, ask what it does for one of the two beachheads and how it moves a visitor toward the diagnostic. If it does neither, don't add it.

**Positioning decisions of November 28, 2026** (from `../market-research/ai-consulting.md`; facts in `../planning/iiibc.md` §5.0 and §5.5):

- **Lead with the buyer's outcome, in positive terms.** The homepage hero is "AI that pays off, with the controls to run it." State the concern calmly and pair it with the fix. Don't open with fear or with IIIBC.
- **Don't headline "AI department in a box" or "full AI department."** A competitor (PhosAI Labs) now owns that message.
- **Services are one roadmap, in this order:** Diagnose → Assess → Train → Comply → Adopt → Embed.
  - Step titles are verbs. Offer names go beneath them as "offer name · key fact".
  - Comply stays before Adopt: controls first, then AI put to work (risk first, not after).
  - Don't reorder or rename the steps, or show the tier catalog in their place, without owner approval.
  - Homepage anchors: `#step-assess`, `#step-train`, `#step-comply`, `#step-adopt`, `#step-embed`.
- **Hero background is the perspective route** (chosen November 28, 2026 over a noise-to-signal wave).
  - The scene: a grid floor and a road to the horizon through six gates, one per roadmap step. A pulse lights each gate and the matching roadmap row in turn.
  - It's styled in `styles.css` (HERO BACKGROUND: PERSPECTIVE ROUTE), with the pause button in `script.js` §8.
  - Keep the pause button and the reduced-motion fallback. Keep the road in the gap between the text column and the panel.
- **Embedded advisor has two sides:** management (a fractional CAIO for the CEO and board) and technical (a senior practitioner beside the engineers). Clients choose one or both.
- **Independence statement** (homepage hero and comparison table): "no build revenue, no reseller fees, and no AI-lab partner payments." It still needs owner confirmation. Keep it only while it's true, and disclose any future referral terms.

## 3. Canonical facts (copy these exactly)

| Fact | Canonical value |
|---|---|
| Written brand | **IIIBC** (never "III BC", "IIIbc", "Triple-I") |
| Formal name | **IIIBC — Beyond Cognition** |
| Tagline | None. "Built for Business" was retired on November 28, 2026. Don't add a replacement without owner approval |
| Positioning line | Setting the standard for human-AI business excellence. |
| Pillars (always in this order) | Intelligent · Innovation · Interconnect (multiplicative: I × I × I) |
| Contact email | **hello@iiibc.com** |
| Booking | `https://cal.com/iii-bc-zwbptm` |
| Copyright line | `© 2026 IIIBC — Beyond Cognition. All rights reserved.` |
| T0 Diagnostic | 30 min · 5 questions (`iiibc.md` §5.0, use the question text verbatim) · no charge for qualified leaders, stated once near booking. Don't lead with "free" (§2) |
| T1 Foundation | 6–12 weeks · Starter $18K / Standard $38K / Enterprise $72K+ |
| T2 Pillar Frameworks | 8 pillars (`iiibc.md` §5.2) · self-serve $2.5K–$6K, facilitated $8K–$20K |
| T3 Intelligence Subscription | IIIBC Digest, bi-weekly · $1K / $2K / $3K per month. Lead with the time-value anchor, not the price |
| T4 Embedded Advisory | Fractional CAIO, 2–4 days/month · $15K–$30K/month |
| Digest sections | Signal · Noise · Regulatory Watch · Framework Spotlight · CAIO Decision · Board Sentence |
| Roadmap steps | Diagnose · Assess · Train · Comply · Adopt · Embed (`iiibc.md` §5.5). Heading: "Your AI roadmap" |
| Brand chip (hero, one-pagers) | The pillars line over **Beyond Cognition**, with the three-bar mark spanning both lines. It replaced the "IIIBC · BEYOND COGNITION" eyebrow |

If a business fact changes, change `iiibc.md` first, then propagate it to every page
(`grep -rn` the old value across `web/`).

## 4. Voice and copy rules

`../design/language-guide.md` governs all copy: tone, answer-first structure, numbers, *percent*, dates, dashes, and vocabulary. Run its §13 checklist. The points below are the web-specific summary. Where they differ, the language guide wins.

- **Forbidden words:** the list in `../design/language-guide.md` §8.1: synergy, leverage (verb), paradigm, journey, ecosystem, transform/transformation, unlock, empower, co-pilot (generic), holistic, best-in-class, harness, game-changing, cutting-edge, revolutionary, plus the "also avoid" list.
  *Exceptions:*
  - Proper nouns and quoted source titles, e.g. "Microsoft Copilot", or a cited paper called *Unlocking AI for Nonprofits*.
  - Technical terms: a test/eval *harness*, *data transformation* in a pipeline.
  - "Leverage" used as a noun ("human leverage moves upstream").
  - Words deliberately quoted as buzzwords to mock them, e.g. in a NOISE callout.
- **Opinion density:** every paragraph carries a judgment or a recommendation. No neutral summaries.
- **Specificity:** name the regulation, agency, company, article, or deadline. No "recent developments".
- **No hedging:** write "This matters because…", not "This could potentially impact…".
- **Practitioner tone:** a former operator advising a peer, not a vendor pitching.
- **Signature moves:** Signal vs. Noise, *named gap*, *operating components, not slide decks*, *inside the systems*.
- **No emoji** in headings or copy. Status goes through the indicator system (● ◑ ○) or callout variants.
- **Dates:** any dated claim (a deadline, an "as of", an issue number) must be true on the day you edit. Time-bound offers whose date has passed must be updated or removed (§8).
- **Mechanics** (guide §7): sentence case for headings, with no `&`; *percent* in prose and `%` only in tiles, tables, the ticker, and headlines; dates as *January 1, 2027*; closed em dashes, except in the brand string and `<title>` separators. All-caps is only for labels and eyebrows.

## 5. Page families: who owns what

| Family | Files | Stylesheet | Content source | How to change |
|---|---|---|---|---|
| **Marketing** | `index.html`, `go-to-market-strategy.html`, `report/*/index.html` | `styles.css` | `iiibc.md`; reports from `../content/*.md` | Edit the HTML. Use existing classes |
| **Training hubs** | `tech-driven-training.html`, `non-profit-training.html` | `tech/` or `non-profit/training.css` | `../training/t-plan-*.md` | Edit the HTML. Keep module lists in sync with the module files |
| **Training modules** | `tech/module-*.html`, `non-profit/module-*.html` | sibling `training.css` | `../training/{tech,non-profit}/module-*.md` | **Edit the markdown first**, then regenerate the HTML per `non-profit/_WEBSPEC.md` (same spec for `tech/`, using that folder's names). A faithful conversion: no summarizing |
| **Standalone documents** | `2026-ai-strategy.html`, `IIIBC-Executive-Briefing.html`, `*-assessment.html` | inline `<style>` (self-contained, printable) | `../planning/ai-strategy-definition.md`, `iiibc.md`, `../assessment/*.md` | Edit the source markdown first, then the HTML. Keep inline tokens identical to `styles.css` values. The two `*-assessment.html` pages are generated: never edit them directly; change `../assessment/` and its `tools/` sources, then run `python3 assessment/tools/build_web.py` (see `../assessment/tools/README.md`) |
| **One-pagers** | `onepage-*.html` (now `onepage-non-profit.html`) | inline `<style>` (self-contained, one US Letter sheet, reflows on phones) | Structure: `../design/brochure-guides.md`. Facts: `iiibc.md` and the traced fact sheet in `../content/brochures/2026-11-convening-nonprofits.md` §4 | Edit the HTML. One reader per page. Cut words rather than shrink type, and re-run the one-page print check (§10) after every change |

Rules shared by every family:

- **Shared chrome:** nav, footer, favicon (`assets/favicon.svg`), font link (Sora 700/800, Inter 400/500/600, IBM Plex Mono 400/500), and logos (`assets/logo.svg`, `logo-white.svg`) follow the family template. Don't invent per-page variants.
- **`<title>` pattern:** `<Page name> — IIIBC`. The homepage keeps `IIIBC — Beyond Cognition` Modules use `Module X: <Title> — IIIBC <Tech-Driven|Non-Profit> AI Training`.
- **Don't rename files.** `non-profilt-assessment.html` is misspelled, but inbound links depend on it. Renaming requires updating every link in the same change.
- **New pages** must be linked from somewhere on `index.html` (nav, Training, Assessments, or footer Resources). Orphan pages are not allowed.

## 6. Visual system (summary; details in guides §3–8, §12–13)

- **Colors:** use only the `--color-*` tokens. Navy backgrounds are reserved for hero, digest, CTA, footer, and document covers. Teal is an accent (≤15% of a view). Gold is only for premium or founding markers. Max three colors per layout plus neutrals.
- **Type:** Sora for display, H1, and H2. Inter for body, H3, H4, and UI. IBM Plex Mono only for data, IDs, prices, and digest memo text. Headings are never italic. Body measure ≤70ch, left-aligned.
- **Spacing:** use `--space-*` (8px base). Sections get at least 48px vertical padding.
- **Shape:** radius 4px for components and 6px for cards. Shadow ≤ `--shadow-md`. No decorative gradients; the hero is the only permitted one.
- **Components:** reuse what exists: `.btn--primary|--white|--ghost-white|--gold`, `.label--*`, callouts (`signal|noise|practitioner|safeguard|note` in training, and KEY INSIGHT / RISK FLAG / ACTION REQUIRED / SIGNAL in guides §6.1), navy-header data tables with right-aligned mono numbers, and `.digest-sample`.
- **Imagery:** diagrams, frameworks, and data only. No robots, glowing networks, circuits, handshakes, or stock teams.
- **Inline styles:** don't add new ones. If a pattern repeats, add a class at the **end** of `styles.css` (the responsive override section), using tokens. `index.html` and `go-to-market-strategy.html` carry legacy inline styles; move them into classes when you touch that block.

## 7. Technical guardrails

- Static HTML/CSS/vanilla JS only (`script.js`). No frameworks, build tools, trackers, or third-party scripts beyond Google Fonts.
- Don't change existing `id`s (they are anchor targets and nav links), class names, or `data-label` attributes (used by the mobile table layout).
- Must work at the 1024 / 768 / 480px breakpoints: no horizontal overflow, tables stack as cards at ≤768px, touch targets ≥44px, buttons wrap on mobile.
- Accessibility (guides §12): WCAG AA contrast, skip link, one `<h1>` per page, ordered headings, alt text, descriptive link text (never "click here"), `aria-label` on landmarks.
- Relative links only for internal pages. External links must be real. No `href="#"` except the Privacy/Terms placeholders until those pages exist.

## 8. Time-sensitive content

These go stale. Check them on every edit and refresh them with the `update-iiibc-web` skill:

| Item | Location | Rule |
|---|---|---|
| LIVE SIGNAL ticker | `index.html` `.urgency-ticker__text` | One fact plus one question to a CAIO or CEO, ≤120 chars, current within 2 weeks |
| Digest sample | `index.html` `#digest .digest-sample` | `IIIBC DIGEST — <MONTH YEAR> — ISSUE <NN>`, current month. Content should come from approved Agent-1 digest output where available |
| Founding Client Program | `index.html` `.founding-client` | Must show an open future deadline from `iiibc.md` §6.1.2. If the window closed, replace or remove it (ask first) |
| 1 January 2027 readiness sprint | `index.html` `#services` `.callout--signal` | Retire or rewrite after 1 Jan 2027, and update `iiibc.md` §5.1 at the same time |
| Regulatory references | ticker, digest, Module L, `report/` | Must match current status (EU AI Act phases, US EOs, state laws) |
| Readiness sprint length | `index.html` `#services` `.callout--signal` | The sprint takes six weeks. From late November 2026, don't promise it finishes before January 1, 2027 |
| One-pager footer and figures | `onepage-*.html` | Version and month in the footer; survey figures stay the latest traced ones. Bump the version on any change |

**Publication guardrail:** agents in `agents/implementation/` never write to `web/`.
Their approved output lands on disk, and a human (or this skill, under human review)
moves it here. Proposals for new sections need explicit user approval before you
implement them (skill §5).

## 9. Known drift (fix opportunistically, then delete the row)

Audit date: 2026-11-21.

Fixed on 2026-11-21, in both the HTML and the markdown sources:

- contact email
- "AI Strategy Institute" copyright and eyebrow lines
- T1 duration
- emoji
- banned-word copy

Status markers are now ✓ / ◑ / ✗.

Also fixed on 2026-11-21, when `design/language-guide.md` was applied: `%` in prose became *percent*, day-month dates became month-day, spaced em dashes became closed dashes or colons, and headings went to sentence case. All web pages and their markdown sources were rewritten to the guide.

| Drift | Where | Fix to |
|---|---|---|
| Inline `<style>` duplicates of tokens | standalone documents, `go-to-market-strategy.html`, `report/` | Keep values identical to `styles.css` |
| No dark mode, despite guides §3.5 specifying one | all stylesheets | Leave as is unless asked. Don't add per-page dark CSS |
| Stale change-log docs | `README.md`, `SITE-MAP.md`, etc. | Treat as history; update `SITE-MAP.md` when the structure changes |

## 10. Done checklist (run before declaring a web change finished)

```bash
cd web
# 1. Broken internal links: prints nothing when clean
for f in $(find . -name '*.html'); do d=$(dirname "$f"); grep -oE 'href="[^"#:]+\.html' "$f" | sed 's/href="//' | sort -u | while read -r l; do [ -e "$d/$l" ] || echo "BROKEN $f -> $l"; done; done
# 2. Language guide lint: review every hit (exceptions in design/language-guide.md §7.5 and §8.1)
python3 ../design/tools/langcheck.py $(find . -name '*.html')
# 3. Canonical facts
grep -rn 'contact@iiibc.com\|AI Strategy Institute' --include=*.html .
```

For one-pagers, also print to PDF from Chromium and confirm exactly one page:

```bash
chromium --headless --no-pdf-header-footer --print-to-pdf=/tmp/onepage.pdf onepage-non-profit.html
python3 -c "import re;print(len(re.findall(rb'/Type\s*/Page[^s]',open('/tmp/onepage.pdf','rb').read())))"   # must print 1
```

Then confirm that:

- No `id`, `class`, or `data-label` changed unintentionally.
- Every date on the page is current.
- The page renders at 480px without horizontal scroll.
- `SITE-MAP.md` is updated if pages or anchors were added or removed.
